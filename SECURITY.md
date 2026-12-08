# Security Policy

## Reporting a vulnerability

Do not report security issues by publishing credentials, private workflow exports,
customer data, or access tokens in a public issue. Contact the repository owner
privately if a private reporting channel is available.

## Secret handling

- Keep API keys and OAuth tokens in n8n Credentials or a secret manager.
- Never commit real `.env` files, private keys, n8n encryption keys, credential
  exports, customer submissions, or execution logs.
- Review every n8n workflow export before committing it. Exports can contain
  sensitive configuration values even when credential secrets are not exported.
- Rotate any secret that is accidentally exposed.
