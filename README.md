# Clean Inboxes

> A Claude Code skill for unified Gmail inbox management across multiple accounts

## What This Does

Provides unified Gmail operations across all registered accounts: search, read, send, reply, label, bulk-label, archive, mark-read, and create filters programmatically. Supports multi-account OAuth with per-account tokens, batch operations (up to 1000 messages at once), and includes filter presets for common categories like accounting, social media notifications, and calendar events. Designed for inbox-zero workflows.

## Installation

```bash
git clone https://github.com/{{your_name}}-aif/cc-skill-clean-inboxes.git ~/.claude/skills/clean-inboxes
```

Then invoke with `/clean-inboxes` in Claude Code.

## Prerequisites

- Python 3
- `pip install google-api-python-client google-auth-oauthlib`
- Google OAuth credentials (`config/credentials.json`)
- Multi-account setup via `gmail_multi_auth.py`

## Required API Keys

| Variable | Purpose |
|----------|---------|
| None | Uses Google OAuth credentials (not API keys) |

## Usage Examples

```bash
# Search unread across all accounts
/clean-inboxes search --query "is:unread"

# Label and archive newsletters
/clean-inboxes label --query "unsubscribe OR newsletter" --label "Newsletters" --archive --mark-read

# Set up standard filters for an account
/clean-inboxes create-filters --account myaccount --setup-all

# Bulk label with dry run
/clean-inboxes bulk-label --query "older_than:1y" --label "Archive 2025" --dry-run
```

## License

MIT
