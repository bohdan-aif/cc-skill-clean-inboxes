---
name: clean-inboxes
description: Unified Gmail inbox management — search, label, archive, triage, and create filters across multiple accounts. Use when the user asks to clean inbox, triage emails, label emails, archive emails, create Gmail filters, or manage multiple email accounts.
argument-hint: [action] [query]
disable-model-invocation: true
---

# Gmail Multi-Account Management

Unified Gmail operations across all registered accounts. Search, read, send, reply, label, archive, mark-read, and create filters programmatically.

## Inputs

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `action` | Yes | — | Action to perform: `search`, `read`, `send`, `reply`, `label`, `bulk-label`, `archive`, `mark-read`, `create-filters`, `list-accounts` |
| `query` | Conditional | — | Gmail search query (required for search/label/archive/mark-read) |
| `account` | No | all | Target account(s) — comma-separated or single account name |
| `email` | No | — | Filter by email address (e.g., `nick@{{partner}}.ai`) |
| `label` | Conditional | — | Label name to apply (required for label actions) |
| `archive` | No | false | Remove from inbox after labeling |
| `mark-read` | No | false | Mark emails as read |
| `to` | Conditional | — | Recipient email (required for send) |
| `subject` | Conditional | — | Email subject (required for send) |
| `body` | Conditional | — | Email body text (required for send/reply) |
| `message-id` | Conditional | — | Specific message ID (required for read/reply) |
| `limit` | No | 50 | Max results to display per account |
| `dry-run` | No | false | Show what would be done without making changes |
| `batch-size` | No | 100 | Emails per batch for bulk operations |

## Prerequisites

### 1. Google OAuth Credentials

Store OAuth credentials in:
```
config/credentials.json
```

### 2. Multi-Account Setup

Register accounts using `gmail_multi_auth.py`:

```bash
python3 execution/gmail_multi_auth.py --account {{partner}}
python3 execution/gmail_multi_auth.py --account {{team_member}}
python3 execution/gmail_multi_auth.py --account agency
```

This creates:
- `config/gmail_accounts.json` — account registry
- `config/token_{account}.json` — per-account OAuth tokens

Account registry format:
```json
{
  "{{partner}}": {
    "email": "nick@{{partner}}.ai",
    "token_file": "config/token_{{partner}}.json"
  },
  "{{team_member}}": {
    "email": "nick@{{team_member}}.com",
    "token_file": "config/token_{{team_member}}.json"
  }
}
```

### 3. Required OAuth Scopes

```python
SCOPES = [
    "https://www.googleapis.com/auth/gmail.modify",
    "https://www.googleapis.com/auth/gmail.labels",
    "https://www.googleapis.com/auth/gmail.send",
    "https://www.googleapis.com/auth/gmail.settings.basic",
]
```

## Available Actions

### 1. Search

Search for emails matching query across all accounts (or specific accounts).

**Usage:**
```bash
# All accounts
python3 execution/gmail_unified.py --query "is:unread"

# Specific account
python3 execution/gmail_unified.py --query "subject:invoice" --account {{partner}}

# Limit results
python3 execution/gmail_unified.py --query "from:hello@cal.com" --limit 20
```

**Output:**
```
[nick@{{partner}}.ai]
  Searching: is:unread
  Found: 15 emails

[nick@{{team_member}}.com]
  Searching: is:unread
  Found: 23 emails

============================================================
Total emails found: 38

Showing up to 50 most recent:

  [nick@{{partner}}.ai]
    From: sender@example.com
    Subject: Example subject

  [nick@{{team_member}}.com]
    From: another@example.com
    Subject: Another subject
```

**Implementation:**

```python
def search_messages(service, query: str, max_results: int = None) -> list[dict]:
    """Search for messages matching query, with metadata via batch API."""
    from googleapiclient.http import BatchHttpRequest

    message_ids = []
    page_token = None

    # Get all message IDs (fast)
    while True:
        try:
            if max_results:
                remaining = max_results - len(message_ids)
                if remaining <= 0:
                    break
                fetch_count = min(500, remaining)
            else:
                fetch_count = 500

            results = service.users().messages().list(
                userId="me",
                q=query,
                pageToken=page_token,
                maxResults=fetch_count
            ).execute()

            batch = results.get("messages", [])
            if batch:
                message_ids.extend([msg["id"] for msg in batch])

            if max_results and len(message_ids) >= max_results:
                message_ids = message_ids[:max_results]
                break

            page_token = results.get("nextPageToken")
            if not page_token:
                break
        except HttpError as e:
            print(f"  Error searching: {e}", file=sys.stderr)
            break

    if not message_ids:
        return []

    # Batch fetch metadata (up to 100 per batch request)
    messages = {}

    def callback(request_id, response, exception):
        if exception:
            messages[request_id] = {"id": request_id, "subject": "(error)", "from": "", "date": ""}
        else:
            headers = {h["name"]: h["value"] for h in response.get("payload", {}).get("headers", [])}
            messages[request_id] = {
                "id": response["id"],
                "subject": headers.get("Subject", "(no subject)"),
                "from": headers.get("From", "(unknown)"),
                "date": headers.get("Date", ""),
                "snippet": response.get("snippet", "")[:80]
            }

    # Process in batches of 100 (Gmail API limit)
    for i in range(0, len(message_ids), 100):
        batch = service.new_batch_http_request(callback=callback)
        for msg_id in message_ids[i:i+100]:
            batch.add(
                service.users().messages().get(
                    userId="me",
                    id=msg_id,
                    format="metadata",
                    metadataHeaders=["Subject", "From", "Date"]
                ),
                request_id=msg_id
            )
        batch.execute()

    # Return in original order
    return [messages[mid] for mid in message_ids if mid in messages]
```

### 2. Read

Read a specific email by message ID.

**Usage:**
```bash
python3 execution/gmail_unified.py --read MESSAGE_ID --account {{partner}}
```

**Output:**
```
From: sender@example.com
To: nick@{{partner}}.ai
Date: Mon, 24 Feb 2026 14:30:00 +0000
Subject: Example email

Email body content here...
```

**Implementation:**

```python
def get_message_detail(service, message_id: str) -> dict:
    """Get full message details including body."""
    try:
        msg = service.users().messages().get(userId="me", id=message_id, format="full").execute()
        headers = {h["name"]: h["value"] for h in msg.get("payload", {}).get("headers", [])}

        # Extract body
        body = ""
        payload = msg.get("payload", {})

        def extract_body(part):
            if part.get("mimeType") == "text/plain" and part.get("body", {}).get("data"):
                return base64.urlsafe_b64decode(part["body"]["data"]).decode("utf-8", errors="replace")
            for sub in part.get("parts", []):
                result = extract_body(sub)
                if result:
                    return result
            return ""

        body = extract_body(payload)
        if not body and payload.get("body", {}).get("data"):
            body = base64.urlsafe_b64decode(payload["body"]["data"]).decode("utf-8", errors="replace")

        return {
            "id": message_id,
            "threadId": msg.get("threadId"),
            "subject": headers.get("Subject", "(no subject)"),
            "from": headers.get("From", ""),
            "to": headers.get("To", ""),
            "date": headers.get("Date", ""),
            "body": body,
            "snippet": msg.get("snippet", "")
        }
    except HttpError as e:
        return {"error": str(e)}
```

### 3. Send

Send a new email from a specific account.

**Usage:**
```bash
python3 execution/gmail_unified.py \
  --send \
  --to "user@example.com" \
  --subject "Test Subject" \
  --body "Email body here" \
  --account {{partner}}
```

**Output:**
```
Email sent successfully!
  Message ID: 18d1234567890abc
  Thread ID: 18d1234567890xyz
```

**Implementation:**

```python
def create_message(to: str, subject: str, body: str, from_email: str = None,
                   reply_to_message_id: str = None, thread_id: str = None) -> dict:
    """Create a message for sending."""
    message = MIMEText(body)
    message["to"] = to
    message["subject"] = subject
    if from_email:
        message["from"] = from_email
    if reply_to_message_id:
        message["In-Reply-To"] = reply_to_message_id
        message["References"] = reply_to_message_id

    raw = base64.urlsafe_b64encode(message.as_bytes()).decode()
    msg_body = {"raw": raw}
    if thread_id:
        msg_body["threadId"] = thread_id
    return msg_body


def send_message(service, to: str, subject: str, body: str, from_email: str = None) -> dict:
    """Send a new email."""
    try:
        message = create_message(to, subject, body, from_email)
        result = service.users().messages().send(userId="me", body=message).execute()
        return {"success": True, "id": result.get("id"), "threadId": result.get("threadId")}
    except HttpError as e:
        return {"success": False, "error": str(e)}
```

### 4. Reply

Reply to an existing email thread.

**Usage:**
```bash
python3 execution/gmail_unified.py \
  --reply MESSAGE_ID \
  --body "Reply text here" \
  --account {{partner}}
```

**Output:**
```
Reply sent successfully!
  To: original-sender@example.com
  Message ID: 18d1234567890def
```

**Implementation:**

```python
def reply_to_message(service, message_id: str, body: str) -> dict:
    """Reply to an existing email, preserving thread."""
    try:
        # Get original message details
        original = service.users().messages().get(
            userId="me", id=message_id, format="metadata",
            metadataHeaders=["Subject", "From", "To", "Message-ID"]
        ).execute()

        headers = {h["name"]: h["value"] for h in original.get("payload", {}).get("headers", [])}
        thread_id = original.get("threadId")
        original_message_id = headers.get("Message-ID", "")
        original_subject = headers.get("Subject", "")
        original_from = headers.get("From", "")

        # Reply subject
        if not original_subject.lower().startswith("re:"):
            subject = f"Re: {original_subject}"
        else:
            subject = original_subject

        # Reply to the sender
        to = original_from

        message = create_message(
            to=to,
            subject=subject,
            body=body,
            reply_to_message_id=original_message_id,
            thread_id=thread_id
        )

        result = service.users().messages().send(userId="me", body=message).execute()

        # Mark original message as read after successful reply
        service.users().messages().modify(
            userId="me",
            id=message_id,
            body={"removeLabelIds": ["UNREAD"]}
        ).execute()

        return {"success": True, "id": result.get("id"), "threadId": result.get("threadId"), "to": to}
    except HttpError as e:
        return {"success": False, "error": str(e)}
```

### 5. Label

Apply a label to messages matching a query. Creates label if it doesn't exist.

**Usage:**
```bash
# Label invoices across all accounts
python3 execution/gmail_unified.py --query "subject:invoice" --label "Accounting"

# Label and archive
python3 execution/gmail_unified.py --query "from:newsletter@" --label "Newsletters" --archive

# Label, archive, and mark as read
python3 execution/gmail_unified.py --query "from:noreply@" --label "Automated" --archive --mark-read
```

**Output:**
```
[nick@{{partner}}.ai]
  Searching: subject:invoice
  Found: 12 emails
  Modified: 12

[nick@{{team_member}}.com]
  Searching: subject:invoice
  Found: 8 emails
  Modified: 8

============================================================
Total emails found: 20
Successfully modified: 20
```

**Implementation:**

```python
def get_or_create_label(service, label_name: str) -> str:
    """Get label ID by name, creating it if it doesn't exist."""
    try:
        results = service.users().labels().list(userId="me").execute()
        labels = results.get("labels", [])

        for label in labels:
            if label["name"].lower() == label_name.lower():
                return label["id"]

        # Label doesn't exist, create it
        label_body = {
            "name": label_name,
            "labelListVisibility": "labelShow",
            "messageListVisibility": "show"
        }
        created = service.users().labels().create(userId="me", body=label_body).execute()
        return created["id"]

    except HttpError as e:
        print(f"  Error getting/creating label: {e}", file=sys.stderr)
        return None


def batch_modify(service, message_ids: list[str], add_labels: list[str] = None,
                 remove_labels: list[str] = None, batch_size: int = 100) -> tuple[int, int]:
    """Batch modify messages. Returns (success, failed) counts."""
    if not message_ids:
        return 0, 0

    add_labels = add_labels or []
    remove_labels = remove_labels or []
    success = 0
    failed = 0

    for i in range(0, len(message_ids), batch_size):
        batch = message_ids[i:i + batch_size]
        try:
            service.users().messages().batchModify(
                userId="me",
                body={
                    "ids": batch,
                    "addLabelIds": add_labels,
                    "removeLabelIds": remove_labels
                }
            ).execute()
            success += len(batch)
        except HttpError as e:
            failed += len(batch)
            print(f"    Batch failed: {e}", file=sys.stderr)

    return success, failed
```

### 6. Bulk Label

Efficiently label large numbers of emails with pagination. Processes ALL matching emails, not just the first 100.

**Usage:**
```bash
# Basic labeling
python3 execution/gmail_bulk_label.py --query "subject:invoice" --label "Accounting"

# Label, archive, and mark as read
python3 execution/gmail_bulk_label.py \
  --query "from:noreply@example.com" \
  --label "Automated" \
  --archive \
  --mark-read

# Specific account
python3 execution/gmail_bulk_label.py \
  --query "is:unread from:newsletters@" \
  --label "Newsletters" \
  --account {{team_member}}

# Dry run
python3 execution/gmail_bulk_label.py \
  --query "older_than:1y" \
  --label "Archive 2025" \
  --dry-run
```

**Output:**
```
Connecting to Gmail API [{{team_member}}]...
Found existing label: Newsletters (ID: Label_8)
Searching for: is:unread from:newsletters@
  Page 1: Found 500 emails (total: 500)
  Page 2: Found 423 emails (total: 923)
Total emails found: 923

Applying labels...
  Add: Newsletters + archive + mark read
  Batch 1/10: Modified 100 emails ✓
  Batch 2/10: Modified 100 emails ✓
  ...
  Batch 10/10: Modified 23 emails ✓

Summary:
  Successfully modified: 923
```

**Implementation:**

```python
def search_all_messages(service, query: str) -> list[str]:
    """Search for all messages matching query, handling pagination."""
    message_ids = []
    page_token = None
    page_num = 0

    print(f"Searching for: {query}")

    while True:
        try:
            results = service.users().messages().list(
                userId="me",
                q=query,
                pageToken=page_token,
                maxResults=500  # Max allowed per request
            ).execute()

            messages = results.get("messages", [])
            if messages:
                message_ids.extend([msg["id"] for msg in messages])
                page_num += 1
                print(f"  Page {page_num}: Found {len(messages)} emails (total: {len(message_ids)})")

            page_token = results.get("nextPageToken")
            if not page_token:
                break

        except HttpError as e:
            print(f"Error searching messages: {e}", file=sys.stderr)
            break

    print(f"Total emails found: {len(message_ids)}")
    return message_ids


def batch_modify_messages(
    service,
    message_ids: list[str],
    add_label_ids: list[str] = None,
    remove_label_ids: list[str] = None,
    batch_size: int = 100,
    dry_run: bool = False
) -> tuple[int, int]:
    """Apply label modifications in batches. Returns (success_count, fail_count)."""
    if not message_ids:
        return 0, 0

    add_label_ids = add_label_ids or []
    remove_label_ids = remove_label_ids or []

    success_count = 0
    fail_count = 0

    # Process in batches
    for i in range(0, len(message_ids), batch_size):
        batch = message_ids[i:i + batch_size]
        batch_num = (i // batch_size) + 1
        total_batches = (len(message_ids) + batch_size - 1) // batch_size

        if dry_run:
            print(f"  [DRY RUN] Batch {batch_num}/{total_batches}: Would modify {len(batch)} emails")
            success_count += len(batch)
            continue

        try:
            body = {
                "ids": batch,
                "addLabelIds": add_label_ids,
                "removeLabelIds": remove_label_ids
            }

            service.users().messages().batchModify(userId="me", body=body).execute()
            success_count += len(batch)
            print(f"  Batch {batch_num}/{total_batches}: Modified {len(batch)} emails ✓")

        except HttpError as e:
            fail_count += len(batch)
            print(f"  Batch {batch_num}/{total_batches}: Failed - {e}", file=sys.stderr)

    return success_count, fail_count
```

### 7. Archive

Remove emails from inbox without deleting them.

**Usage:**
```bash
# Archive matching query
python3 execution/gmail_unified.py --query "older_than:30d" --archive

# Archive specific category
python3 execution/gmail_unified.py --query "from:noreply@" --archive --mark-read
```

### 8. Mark Read

Mark emails as read without archiving.

**Usage:**
```bash
# Mark calendar notifications as read
python3 execution/gmail_unified.py --query "from:hello@cal.com" --mark-read

# Mark old unread as read
python3 execution/gmail_unified.py --query "is:unread older_than:7d" --mark-read
```

### 9. Create Filters

Programmatically create Gmail filters for automation.

**Usage:**
```bash
# Set up all standard filters for an account
python3 execution/gmail_create_filters.py --account {{team_member}} --setup-all

# List existing filters
python3 execution/gmail_create_filters.py --account {{partner}} --list

# Dry run
python3 execution/gmail_create_filters.py --account agency --setup-all --dry-run
```

**Output:**
```
Connecting to Gmail API [{{team_member}}]...

Setting up Accounting filters...
  Created label: Accounting
  ✓ from:stripe.com → Accounting + archive
  ✓ from:anthropic.com → Accounting + archive
  ✓ from:aws.amazon.com → Accounting + archive
  ✓ from:mercury.com → Accounting + archive

Setting up Meta/Facebook filters (auto-archive + read)...
  ✓ from:facebookmail.com → archive + mark read
  ✓ from:noreply@business.fb.com → archive + mark read

Setting up Calendar filters (auto-read)...
  ✓ from:hello@cal.com → mark read
  ✓ from:calendar-notification@google.com → mark read
  ✓ subject:Accepted: → mark read
  ✓ subject:Invitation: → mark read

Done!
```

**Implementation:**

```python
# Standard filter configurations
ACCOUNTING_SENDERS = [
    "stripe.com",
    "anthropic.com",
    "aws.amazon.com",
    "mercury.com",
    "klaviyo.com",
]

META_SENDERS = [
    "facebookmail.com",
    "noreply@business-updates.facebook.com",
    "noreply@business.fb.com",
]

CALENDAR_SENDERS = [
    "hello@cal.com",
    "calendar-notification@google.com",
    "notifications@calendly.com",
]

CALENDAR_SUBJECTS = [
    "Accepted:",
    "Invitation:",
]


def create_filter(service, criteria: dict, action: dict) -> bool:
    """Create a single filter."""
    try:
        service.users().settings().filters().create(
            userId="me",
            body={"criteria": criteria, "action": action}
        ).execute()
        return True
    except HttpError as e:
        if "Filter already exists" in str(e):
            return True  # Already exists is fine
        print(f"    Error: {e}", file=sys.stderr)
        return False


def setup_all_filters(service, dry_run: bool = False):
    """Set up all standard filters."""

    # Accounting filters
    print("Setting up Accounting filters...")
    accounting_label_id = get_or_create_label(service, "Accounting")

    if accounting_label_id:
        for sender in ACCOUNTING_SENDERS:
            desc = f"  from:{sender} → Accounting + archive"
            if dry_run:
                print(f"  [DRY RUN] {desc}")
            else:
                success = create_filter(
                    service,
                    {"from": sender},
                    {"addLabelIds": [accounting_label_id], "removeLabelIds": ["INBOX"]}
                )
                print(f"  {'✓' if success else '✗'} {desc}")

    # Meta/Facebook filters
    print("\nSetting up Meta/Facebook filters (auto-archive + read)...")
    for sender in META_SENDERS:
        desc = f"  from:{sender} → archive + mark read"
        if dry_run:
            print(f"  [DRY RUN] {desc}")
        else:
            success = create_filter(
                service,
                {"from": sender},
                {"removeLabelIds": ["INBOX", "UNREAD"]}
            )
            print(f"  {'✓' if success else '✗'} {desc}")

    # Calendar filters
    print("\nSetting up Calendar filters (auto-read)...")
    for sender in CALENDAR_SENDERS:
        desc = f"  from:{sender} → mark read"
        if dry_run:
            print(f"  [DRY RUN] {desc}")
        else:
            success = create_filter(
                service,
                {"from": sender},
                {"removeLabelIds": ["UNREAD"]}
            )
            print(f"  {'✓' if success else '✗'} {desc}")

    for subject in CALENDAR_SUBJECTS:
        desc = f"  subject:{subject} → mark read"
        if dry_run:
            print(f"  [DRY RUN] {desc}")
        else:
            success = create_filter(
                service,
                {"subject": subject},
                {"removeLabelIds": ["UNREAD"]}
            )
            print(f"  {'✓' if success else '✗'} {desc}")

    print("\nDone!")
```

### 10. List Accounts

Show all registered Gmail accounts and their authentication status.

**Usage:**
```bash
python3 execution/gmail_unified.py --accounts
```

**Output:**
```
Registered Gmail accounts:

  {{partner}}: nick@{{partner}}.ai [OK]
  {{team_member}}: nick@{{team_member}}.com [OK]
  agency: {{your_name}}@{{YOUR_DOMAIN}} [OK]
  partnerships: partnerships@{{YOUR_DOMAIN}} [TOKEN MISSING]
```

## Multi-Account Support

### Account Registration

Accounts are stored in `config/gmail_accounts.json`:

```json
{
  "{{partner}}": {
    "email": "nick@{{partner}}.ai",
    "token_file": "config/token_{{partner}}.json"
  },
  "{{team_member}}": {
    "email": "nick@{{team_member}}.com",
    "token_file": "config/token_{{team_member}}.json"
  }
}
```

### Sequential Processing

All account-level operations process accounts sequentially:

```python
accounts = load_accounts()

# Filter to specific accounts if requested
if args.account:
    filter_names = [n.strip() for n in args.account.split(",")]
    accounts = {k: v for k, v in accounts.items() if k in filter_names}

# Process each account
for account_name, account_info in accounts.items():
    email = account_info.get("email", account_name)
    print(f"\n[{email}]")

    service = get_service(account_name, account_info)
    if not service:
        continue

    # Perform operations...
```

### Per-Account Tokens

Each account has its own OAuth token:

```python
def get_service(account_name: str, account_info: dict):
    """Get Gmail API service for an account."""
    token_file = account_info.get("token_file")

    if not token_file or not os.path.exists(token_file):
        print(f"  Warning: Token file not found for {account_name}", file=sys.stderr)
        return None

    try:
        creds = Credentials.from_authorized_user_file(token_file, SCOPES)

        if not creds or not creds.valid:
            if creds and creds.expired and creds.refresh_token:
                creds.refresh(Request())
                with open(token_file, "w") as f:
                    f.write(creds.to_json())
            else:
                print(f"  Warning: Invalid credentials for {account_name}. Re-run gmail_multi_auth.py", file=sys.stderr)
                return None

        return build("gmail", "v1", credentials=creds)
    except Exception as e:
        print(f"  Warning: Failed to authenticate {account_name}: {e}", file=sys.stderr)
        return None
```

## Gmail API Reference

### Key Endpoints

| Endpoint | Purpose |
|----------|---------|
| `users().messages().list()` | Search messages (returns IDs only) |
| `users().messages().get()` | Get message content (metadata or full) |
| `users().messages().send()` | Send email |
| `users().messages().modify()` | Modify single message (add/remove labels) |
| `users().messages().batchModify()` | Modify up to 1000 messages at once |
| `users().labels().list()` | List all labels |
| `users().labels().create()` | Create new label |
| `users().settings().filters().create()` | Create filter |
| `users().settings().filters().list()` | List filters |

### Gmail Search Operators

| Query | Result |
|-------|--------|
| `is:unread` | Unread messages |
| `in:inbox` | Messages in inbox |
| `from:sender@example.com` | From specific sender |
| `to:recipient@example.com` | To specific recipient |
| `subject:invoice` | Subject contains "invoice" |
| `has:attachment` | Has attachments |
| `newer_than:7d` | Newer than 7 days |
| `older_than:30d` | Older than 30 days |
| `label:Important` | Has specific label |
| `{query1} OR {query2}` | Either query matches |
| `{query1} {query2}` | Both queries match (AND) |

### Batch Operations

Gmail API supports batch requests to reduce API calls:

```python
from googleapiclient.http import BatchHttpRequest

def callback(request_id, response, exception):
    if exception:
        print(f"Error for {request_id}: {exception}")
    else:
        # Process response
        pass

batch = service.new_batch_http_request(callback=callback)

for msg_id in message_ids[:100]:  # Max 100 per batch
    batch.add(
        service.users().messages().get(
            userId="me",
            id=msg_id,
            format="metadata",
            metadataHeaders=["Subject", "From", "Date"]
        ),
        request_id=msg_id
    )

batch.execute()
```

### Rate Limits

- **Search/modify**: 250 quota units per second per user
- **Batch modify**: Up to 1000 messages per request
- **Batch requests**: Up to 100 individual requests per batch

## Filter Presets

### Accounting

Auto-label and archive financial emails:

```python
ACCOUNTING_SENDERS = [
    "stripe.com",
    "anthropic.com",
    "aws.amazon.com",
    "mercury.com",
    "klaviyo.com",
    "infocusllp.ca",      # Accountant
    "jamesbakercpa.com",  # Accountant
    "interac.ca",         # Bank
]

# Action: Add "Accounting" label + remove from inbox
```

### Meta/Social

Auto-archive and mark-read social media notifications:

```python
META_SENDERS = [
    "facebookmail.com",
    "noreply@business-updates.facebook.com",
    "noreply@business.fb.com",
]

# Action: Archive + mark read
```

### Calendar

Auto-mark-read calendar notifications:

```python
CALENDAR_SENDERS = [
    "hello@cal.com",
    "calendar-notification@google.com",
    "notifications@calendly.com",
]

CALENDAR_SUBJECTS = [
    "Accepted:",
    "Invitation:",
]

# Action: Mark read only (stay in inbox)
```

## Triage Workflow

Use this for inbox zero:

### 1. Search Unread

```bash
python3 execution/gmail_unified.py --query "is:unread" --limit 100
```

### 2. Categorize by Pattern

**Noise** (automated, low-value):
```bash
python3 execution/gmail_unified.py \
  --query "from:noreply@ OR from:no-reply@" \
  --label "Noise" \
  --archive \
  --mark-read
```

**Newsletters**:
```bash
python3 execution/gmail_unified.py \
  --query "unsubscribe OR newsletter" \
  --label "Newsletters" \
  --archive \
  --mark-read
```

**Accounting**:
```bash
python3 execution/gmail_unified.py \
  --query "from:stripe.com OR from:mercury.com OR subject:invoice" \
  --label "Accounting" \
  --archive
```

**Partnerships**:
```bash
python3 execution/gmail_unified.py \
  --query "partnership OR collaboration OR sponsor" \
  --label "Partnership" \
  --mark-read
```

### 3. Process "Require Attention"

Leave unread, manually review, reply as needed.

### 4. Set Up Filters for Future

```bash
python3 execution/gmail_create_filters.py --account {{team_member}} --setup-all
```

## Error Handling

### Authentication Failures

```
Warning: Token file not found for {{partner}}
```

**Fix:** Re-run multi-account auth:
```bash
python3 execution/gmail_multi_auth.py --account {{partner}}
```

### Expired Credentials

```
Warning: Invalid credentials for {{team_member}}. Re-run gmail_multi_auth.py
```

**Fix:** Tokens auto-refresh if they have a valid refresh token. If not, re-authenticate:
```bash
python3 execution/gmail_multi_auth.py --account {{team_member}}
```

### Rate Limits

```
Error searching messages: <HttpError 429 when requesting...>
```

**Fix:** Reduce batch size or add delays between requests:
```python
import time

for i in range(0, len(message_ids), batch_size):
    batch_modify_messages(service, message_ids[i:i+batch_size], ...)
    time.sleep(1)  # Delay between batches
```

### Label ID Mapping

Labels are account-specific. The same label name has different IDs per account:

```
{{YOUR_PERSONAL_EMAIL}}:  Partnership = Label_10
{{your_name}}@{{YOUR_DOMAIN}}:           Partnership = Label_4
{{your_name}}@{{YOUR_DOMAIN}}:          Partnership = Label_1
```

Always use `get_or_create_label()` to get the correct ID per account.

## Output

### Search Output

```
[nick@{{partner}}.ai]
  Searching: is:unread
  Found: 15 emails

[nick@{{team_member}}.com]
  Searching: is:unread
  Found: 23 emails

============================================================
Total emails found: 38

Showing up to 50 most recent:

  [nick@{{partner}}.ai]
    From: sender@example.com
    Subject: Example subject

  [nick@{{team_member}}.com]
    From: another@example.com
    Subject: Another subject
```

### Label Output

```
[nick@{{partner}}.ai]
  Searching: subject:invoice
  Found: 12 emails
  Modified: 12

[nick@{{team_member}}.com]
  Searching: subject:invoice
  Found: 8 emails
  Modified: 8

============================================================
Total emails found: 20
Successfully modified: 20
```

### Bulk Label Output

```
Connecting to Gmail API [{{team_member}}]...
Found existing label: Newsletters (ID: Label_8)
Searching for: is:unread from:newsletters@
  Page 1: Found 500 emails (total: 500)
  Page 2: Found 423 emails (total: 923)
Total emails found: 923

Applying labels...
  Add: Newsletters + archive + mark read
  Batch 1/10: Modified 100 emails ✓
  Batch 2/10: Modified 100 emails ✓
  Batch 10/10: Modified 23 emails ✓

Summary:
  Successfully modified: 923
```

### Filter Creation Output

```
Connecting to Gmail API [{{team_member}}]...

Setting up Accounting filters...
  Created label: Accounting
  ✓ from:stripe.com → Accounting + archive
  ✓ from:anthropic.com → Accounting + archive

Setting up Meta/Facebook filters (auto-archive + read)...
  ✓ from:facebookmail.com → archive + mark read

Setting up Calendar filters (auto-read)...
  ✓ from:hello@cal.com → mark read
  ✓ subject:Accepted: → mark read

Done!
```

### JSON Output

All commands support `--json` flag for machine-readable output:

```bash
python3 execution/gmail_unified.py --read MESSAGE_ID --account {{partner}} --json
```

```json
{
  "id": "18d1234567890abc",
  "threadId": "18d1234567890xyz",
  "subject": "Example email",
  "from": "sender@example.com",
  "to": "nick@{{partner}}.ai",
  "date": "Mon, 24 Feb 2026 14:30:00 +0000",
  "body": "Email body content...",
  "snippet": "Email body content..."
}
```
