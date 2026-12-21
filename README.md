# Breath of Life website

Live at **https://breathoflife.live** (and www.breathoflife.live).

## How it works

- The website files live in the `public/` folder: `index.html` (the whole page) and `img/` (photos).
- This repo is connected to Cloudflare (Worker **solitary-sea-41f2**). Every change saved to the `main` branch is published to the live site automatically, usually within a minute or two. No uploading needed.
- `wrangler.jsonc` tells Cloudflare where the files are. Keep `"name": "solitary-sea-41f2"`. If it doesn't match the Worker's name, publishing fails.

## How to make a change

**Easiest:** ask Claude in the Breath of Life project to make the change. Claude edits this repo, and the site updates on its own.

**By hand on GitHub:** open `public/index.html`, tap the pencil (Edit), make the change, and choose **Commit changes** to `main`. To swap a photo, upload a new one into `public/img/` with the same file name.

**To check it went live:** Cloudflare dashboard → Workers & Pages → solitary-sea-41f2 → Deployments. A failed build shows in red there, and the old version stays live.

## Where the other pieces live

| Piece | Where |
|---|---|
| Domain (breathoflife.live) | Registered at GoDaddy. Nameservers point to Cloudflare. |
| DNS + hosting | Cloudflare (free plan). Keep the email (MX/TXT) records when changing DNS. |
| Email (info@, tanner@) | Google Workspace |
| Giving | "Give" buttons link to the National Christian Foundation (NCF) giving page |
| Mailing list | The sign-up pop-up sends to a Google Apps Script web app, which writes to a Google Sheet in the info@ Google account. The script's URL is `SIGNUP_URL` in `index.html`. |

## Handing off

1. GitHub: this repo is owned by the **Breathoflife-Church** account. Add the new person under Settings → Collaborators, or give them the church account login.
2. Cloudflare: Manage Account → Members → invite them.
3. GoDaddy and Google Workspace: add them as delegates/admins in each.
