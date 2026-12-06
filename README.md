# Verification site (free hosting)

Three static pages that satisfy Google OAuth / YouTube API verification requirements:

- `index.html` — app home page (must be the URL used as "Application home page")
- `privacy.html` — privacy policy (must be the URL used as "Privacy policy")
- `terms.html` — terms of service (optional, but reviewers like seeing it linked)

## 1. Fill in the placeholders

Replace every `{{...}}` token in the three HTML files:

| Placeholder | Example |
|---|---|
| `{{APP_NAME}}` | Quran Kareem Shorts |
| `{{DEVELOPER_NAME}}` | Your name or studio name |
| `{{CONTACT_EMAIL}}` | you@example.com (must be a real, monitored inbox) |
| `{{LAST_UPDATED}}` | 18 November 2026 |

Edit the scope/data tables in `privacy.html` so they match the scopes you actually request. Reviewers
cross-check the policy against your requested scopes.

## 2. Publish for free

Pick one — all free, all HTTPS by default:

**Cloudflare Pages**
1. Create a free Cloudflare account.
2. Workers & Pages → Create → Pages → Upload assets.
3. Drag this folder in. You get `https://<project>.pages.dev`.

**GitHub Pages**
1. Create a public repo, push these files to the root (or `/docs`).
2. Settings → Pages → Deploy from branch → `main` / root.
3. You get `https://<user>.github.io/<repo>/`.

**Netlify** — drag the folder onto https://app.netlify.com/drop.

## 3. Prove ownership (required)

1. Open https://search.google.com/search-console with **the same Google account that owns the Cloud project**.
2. Add property → **URL prefix** → paste your exact site URL (e.g. `https://myapp.pages.dev/`).
3. Verify with the **HTML tag** method: paste the meta tag into `<head>` of `index.html`, redeploy, click Verify.
   (Domain/DNS verification is not possible on a free subdomain.)

## 4. Update the OAuth consent screen

- Application home page: `https://<project>.pages.dev/`
- Privacy policy: `https://<project>.pages.dev/privacy.html`
- Terms of service: `https://<project>.pages.dev/terms.html`
- Authorized domains: `<project>.pages.dev` (no protocol, no trailing slash)

All three URLs must be on the same verified host.

## 5. Wait, then resubmit

Wait **24–48 hours** after verifying ownership so Google's systems pick up the change, then retry
verification. Retrying immediately reproduces the same failure.

## Common rejection causes

- Home page or policy URL on `youtube.com`, `sites.google.com`, Google Docs, Notion, or a PDF.
- Policy page requires login, or is only a few sentences.
- Domain verified under a different Google account than the one submitting.
- Policy does not mention YouTube API Services, the YouTube ToS, the Google Privacy Policy, or how to revoke access.
- Policy describes data you do not collect, or omits scopes you request.
