# From gallery design to sent email: a short run report

- Accounts: the Nitrosend account was brand new, created the same day (2026-11-28) through the headless API onboarding flow (email verification, then an API key minted over HTTP). No v0 account was needed: the gallery design was fetched through Nitrosend's public catalog API.
- Design: "Linear · newsletter" from the Nitrosend gallery, /try/templates/ id `study_linear_newsletter_01`. Saved as template 31299 after making it our own: wordmark changed to Neo Studio, headline rewritten to "A quick hello from Neo Studio", the changelog tables replaced with four studio notes (audits, reports, code, artifacts), button text changed to "See how it works" with a yellow (#E8B10E) background, footer rewritten for Neo Studio, subject and preheader rewritten, and the hero image alt text updated.
- MCP client: Muse (Muse Spark) calling the Nitrosend MCP server directly over JSON-RPC, clientInfo "Muse" version 1.0, server "nitro" version 1.7.0, authenticated with the account API key. The send used `nitro_send_message` with the saved template_id after a dry-run validation and a test send to our own inbox.
- Timing: about 3 minutes from opening the gallery design (10:55) to the published send receipt (10:57, Asia/Bangkok). The receipt arrived by email seconds after the send.
- Slowest step: large API responses kept truncating through our network proxy. The full template library listing (~850 KB) never completed in five attempts, and even the single-design fetch needed four attempts. Switching to the single-design public endpoint and chunked reads fixed it.
- One change I would make: paginate or stream the template library endpoint so agents on flaky networks can fetch the catalog reliably in small pieces instead of one large response.

Evidence: saved template id 31299 (version 2 after a plain-text fix), test message delivered to our own inbox at 10:57, and the published receipt for the real send at 03:57 UTC on 2026-11-28.
