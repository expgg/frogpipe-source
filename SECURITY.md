# Security Policy

## Reporting a vulnerability

If you find a security issue in FrogPipe — for example a way for crawl data to
escape the audit vault, leak `config.json` secrets (webhook URL, auth token,
Moz keys), or execute unintended code — please report it privately instead of
opening a public issue.

Contact the author through [r1fat.pages.dev](https://r1fat.pages.dev) with:

- A description of the issue and its impact
- Steps to reproduce (target URL type, flags used, FrogPipe version)
- Any relevant console output, with secrets redacted

## Handling secrets

- `config.json` is git-ignored and must never be committed — it holds your
  Google Apps Script webhook URL, optional auth token, and Moz API keys.
- Treat the webhook `/exec` URL as a credential: anyone holding it can write
  to the Sheets engine. Set an `auth_token` if the URL is ever shared.
- Audit outputs in `audited_sites/` can contain full site inventories; share
  the generated Sheet/Excel deliberately, not by default.
