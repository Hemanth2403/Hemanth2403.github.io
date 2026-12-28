# Admin dashboard setup

The custom dashboard UI is published at /admin/. The OAuth backend must be deployed separately because GitHub Pages cannot keep OAuth secrets private.

## 1. Create a Cloudflare Worker and KV namespace
1. Sign in to Cloudflare and open Workers & Pages.
2. Create a KV namespace named (for example) HN_ADMIN_SESSIONS.
3. Create a Worker named hemanth-admin-auth.
4. Paste the contents of worker.js into the Worker editor.
5. Add a KV binding named SESSIONS and select the namespace you created.
6. Add Worker secrets/variables:
   - GITHUB_CLIENT_ID = your OAuth App client ID
   - GITHUB_CLIENT_SECRET = your OAuth App client secret (mark as secret)
7. Deploy. Copy the Worker URL.

## 2. Create the GitHub OAuth App
1. In GitHub, open Settings → Developer settings → OAuth Apps → New OAuth App.
2. Application name: Hemanth Website Admin
3. Homepage URL: https://hemanth2403.github.io/
4. Authorization callback URL: https://YOUR-WORKER.workers.dev/auth/callback
5. Register the app and copy its Client ID and Client Secret into the Worker secrets.
6. Keep the client secret private. Never put it in admin/index.html or any public repository file.

## 3. Restrict access
The Worker currently allows only the GitHub username Hemanth2403. It stores OAuth tokens in Cloudflare KV and uses an HttpOnly secure session cookie. The OAuth app requests repo scope because it needs to commit site content to this repository. Do not share the Worker secrets or dashboard access.

## 4. Connect the dashboard to the Worker
In admin/index.html, change the API constant to your Worker origin, for example:
const API = "https://hemanth-admin-auth.YOUR-SUBDOMAIN.workers.dev/api";
Also change the login button target from /auth/login to:
https://hemanth-admin-auth.YOUR-SUBDOMAIN.workers.dev/auth/login
Then commit admin/index.html to GitHub.

## 5. Content model / publishing
The dashboard saves structured content to content/site.json on the main branch. The current public pages are still hand-authored HTML; they need a follow-up integration to render this JSON before dashboard edits appear on the public site. Do not consider the CMS fully live until that rendering integration is deployed and tested.

## Security notes
- Never commit OAuth client secrets or personal access tokens.
- Use HTTPS only.
- If you suspect a token leak, revoke the OAuth app grant in GitHub Settings → Applications.
- The admin page is public to visit, but its API is protected by GitHub OAuth and the Worker allowlist.
