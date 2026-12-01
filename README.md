# NEXORA AI — Prototype V1.0

A responsive bilingual (English/Romanian) front-end prototype for the NEXORA AI controlled-agent concept.

## Current status
- Static front-end demo only.
- No real AI model/API is connected.
- No real authentication, database, or server-side authorization is connected.
- Approval buttons only update sample data in the browser. They do not execute external actions.
- Do not use this prototype to store personal, confidential, or production data.

## Preview locally
Open `index.html` in a modern browser.

## Deploy with GitHub + Cloudflare Pages
1. Create a GitHub repository named `nexora-ai`.
2. Upload the contents of this folder to the repository root.
3. In Cloudflare, open **Workers & Pages** and create a Pages project connected to that GitHub repository.
4. For this static prototype, leave the build command empty and set the output directory to `/` (repository root), if the setup flow asks for it.
5. Deploy. Cloudflare will provide a preview URL.

## Planned next stages
1. Connect Supabase Auth and Postgres using server-side policies (RLS).
2. Add secure role management for owner/admin and standard users.
3. Add a server-side AI gateway; keep API keys in server environment variables, never in browser code.
4. Implement durable approval records, audit logs, and permission checks on the server.
5. Add privacy controls, account recovery, rate limits, and production security review before public launch.

## Brand
NEXORA AI — Beyond Intelligence. Into Action.
