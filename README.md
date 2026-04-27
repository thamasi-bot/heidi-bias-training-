# Heidi Unconscious-Bias Interviewer Training

A self-contained HTML training module with a quiz and a completion declaration. Completions are recorded to a Google Sheet via a Vercel serverless function.

**Live flow:** Read the chapters → Pass the quiz (4 of 5) → Sign the declaration with name + work email + date → Row appended to the completions sheet → Printable certificate.

---

## What's in this repo

```
/
├── Interviewing Without Bias.html   — the training module (static HTML)
├── api/
│   └── submit.js                    — serverless function: writes one row per completion
├── assets/                          — Heidi logo mark
├── fonts/                           — Exposure brand font
├── package.json                     — declares the googleapis dependency
├── vercel.json                      — routes `/` to the training HTML
└── README.md                        — this file
```

---

## Deploy to Vercel

### 1. Push to GitHub (one-time)
Create a new private repo on GitHub, then from this project folder:
```bash
git init
git add .
git commit -m "Initial deploy"
git remote add origin git@github.com:<your-org>/heidi-bias-training.git
git push -u origin main
```

Or: zip the project and drag it onto https://vercel.com/new for a one-off deploy.

### 2. Import into Vercel
1. Go to https://vercel.com/new
2. **Import Git Repository** → pick the repo
3. Framework preset: **Other**
4. Build command: leave blank
5. Output directory: leave blank (root)
6. Click **Deploy**

You'll get a URL like `heidi-bias-training.vercel.app`.

### 3. Custom domain (optional)
Project → **Settings → Domains** → add `training.heidihealth.com`, follow the DNS instructions.

---

## Set up the Google Sheet

### 1. Create the sheet
1. New Google Sheet → name it e.g. **"Bias Training — Completions"**
2. Paste these headers into row 1 of a tab called **`Submissions`** (this tab name is the default the API writes to):

| Timestamp | Name | Email | Date | Quiz Score | Record ID | User Agent |
|---|---|---|---|---|---|---|

3. Freeze row 1 (**View → Freeze → 1 row**) so it doesn't scroll.
4. From the sheet URL, copy the ID — the long string between `/d/` and `/edit`.

### 2. Create a Google Cloud service account
1. Go to https://console.cloud.google.com
2. Create a new project (or reuse one) — e.g. "Heidi Bias Training"
3. **APIs & Services → Library** → search **Google Sheets API** → **Enable**
4. **APIs & Services → Credentials → Create Credentials → Service account**
5. Name it (e.g. `bias-training-writer`), give it no roles, click **Done**
6. Click the new service account → **Keys → Add Key → Create new key → JSON** → download

Open the downloaded JSON — you need two values:
- `client_email`  (e.g. `bias-training-writer@your-project.iam.gserviceaccount.com`)
- `private_key`   (a multi-line string that starts with `-----BEGIN PRIVATE KEY-----`)

### 3. Share the sheet with the service account
1. Open the Google Sheet
2. Click **Share**
3. Paste the `client_email` from the JSON → give it **Editor** access → **Send**

Without this step, the API will get 403s.

---

## Wire the env vars in Vercel

Vercel → Project → **Settings → Environment Variables**. Add these (set the scope to **Production, Preview, Development**):

| Name | Value | Notes |
|---|---|---|
| `GOOGLE_SHEET_ID` | the sheet ID from step 1.4 above | |
| `GOOGLE_SERVICE_ACCOUNT_EMAIL` | the `client_email` from the JSON | |
| `GOOGLE_PRIVATE_KEY` | the `private_key` from the JSON, pasted whole | Keep the `\n` sequences — the function normalises them. Or paste with real newlines; both work. |
| `GOOGLE_SHEET_TAB` *(optional)* | tab name to append to | Defaults to `Submissions`. |

After adding the vars, redeploy (Deployments → latest → **Redeploy**) so the function picks them up.

---

## Test it

1. Open the deployed URL.
2. Step through the module, pass the quiz.
3. On the declaration slide, fill in name + `you@heidihealth.com` + today's date → **Sign and complete**.
4. Check the Google Sheet — a new row should appear within ~2 seconds.
5. If the submission fails, the module keeps the certificate visible and shows a **Retry submission** button. The same Record ID is reused on retry so duplicates are easy to spot.

### Watching for failures
- **Vercel logs:** Project → **Deployments → [current] → Functions → /api/submit → Logs**. Errors print with a stack.
- **Sheet auto-notify (recommended):** In the Google Sheet, **Tools → Notification settings → Edit notifications → Any changes are made → Email — right away**. People Ops will get an email every time someone completes the module.

---

## Updating the module

Edit `Interviewing Without Bias.html`, commit, push to GitHub. Vercel auto-redeploys. (Or re-run the drag-and-drop deploy if you're not using Git.)

Do **not** rename the HTML file without also updating the rewrite in `vercel.json`.

---

## Security notes

- The service-account private key only lives in Vercel env vars. It is never sent to the browser.
- The `/api/submit` endpoint accepts any POST body but validates name, email format, date and Record ID before writing. Consider adding a shared-secret header or Vercel's [IP allowlisting](https://vercel.com/docs/projects/project-configuration#firewall) if you need to prevent drive-by submissions.
- Certificate Record IDs are generated client-side. They are a human-readable audit handle, not a cryptographic proof — the authoritative record is the sheet row.

---

Maintained by Heidi Health Talent Acquisition. Questions: #people-talent on Slack.
