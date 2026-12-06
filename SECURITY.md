# Security policy

## Do not commit

- Telegram bot tokens or credentials
- Gemini API keys
- HTTP authorization headers, bearer tokens, or passwords
- Patient names, phone numbers, medical details, appointment records, or chat IDs
- Production backend domains or private endpoint URLs
- n8n credential IDs, webhook IDs, workspace/project IDs, or instance metadata
- `.env` files, database dumps, execution logs, or raw production exports

## Reporting a security issue

Do not open a public issue containing secrets or personal data. Contact the repository maintainer privately.

## Before publishing workflow changes

1. Export workflows without credentials.
2. Replace private endpoints and workspace-specific IDs with placeholders.
3. Search the complete repository for tokens, phone numbers, patient data, and private hostnames.
4. Test the sanitized JSON imports into a clean n8n workspace.
5. Rotate any secret that was accidentally committed; deleting it from the latest commit is not sufficient.
