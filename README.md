# Mauchi-Aesthetics
Mauchi Aesthetics
# Mauchi Aesthetics — Online Agreement

Buyers complete the **International Shipping and Customs Acknowledgment** online, sign on screen and download a formal PDF that carries both their signature and Mauchi's authorized signature. Mauchi staff can find and download the same file later.

- **Website and server functions:** Netlify
- **Database, private file storage and staff sign-in:** Supabase
- **Buyer page:** `/` · **Staff dashboard:** `/staff/` · **Signature Settings (admins):** `/staff/settings.html`

---

## 1. How it works

1. The buyer enters their name, complete international address and destination country, reads the terms, and ticks the acknowledgment. Ticking reveals the signature pad.
2. **Sign and Download PDF** sends the details and the drawn signature to the server, which:
   1. validates everything again and checks that the buyer accepted the terms version shown on their screen;
   2. records the acceptance with a unique reference (for example `MA-20261214-K7Q4XZ`) and the server's signing time. The active Mauchi signature version is fixed for that agreement at this point;
   3. generates the PDF and stores it in a **private** bucket;
   4. marks the agreement **completed** only after the PDF is saved, then returns a 5-minute download link.
3. The buyer's browser starts the download. The confirmation screen has **Download PDF again**, which always serves the original stored file.

Retries are safe. Each submission carries a one-time key, so double-clicks, refreshes, lost connections and **Try again** after a failure all resume the same agreement and never create a duplicate.

## 2. What's in the project

| Path | Purpose |
|---|---|
| `public/` | Buyer page, staff dashboard, Signature Settings, styles, self-hosted fonts |
| `netlify/functions/` | API endpoints (config, submit, buyer download, staff, signature settings) |
| `server/lib/` | Validation, PDF generator, submission workflow, staff permissions, Supabase adapter |
| `server/terms/terms-v2.json` | **The agreement wording in use**, for both the web page and the PDF. It is `terms-v1.json` (extracted word for word from `Mauchi Aesthetics.docx`) with one approved change, the last sentence of Section 3 removed (`scripts/make-terms-v2.py`). |
| `server/fonts/` | Noto Serif and Noto Sans CJK fonts embedded in PDFs (Latin, Vietnamese, Greek, Cyrillic, Chinese, Japanese and Korean) |
| `supabase/migrations/…sql` | Tables, integrity rules, server-only functions, row level security, private buckets |
| `supabase/add-staff.example.sql` | Grants staff or admin access |
| `netlify.toml` | Build, function bundling and security headers |
| `.env.example` | Environment variable template |
| `tests/` | Database security tests and browser end-to-end tests |

## 3. Deploy step by step

Do this in three parts: **Supabase** (the database), then **Netlify** (the website), then **go live**. Netlify's drag-and-drop upload doesn't work for this app because it has server functions, so deploy through GitHub (option A, recommended) or the Netlify command-line tool (option B).

### Part 1 — Supabase (about 10 minutes)

**Step 1. Create the project**
- Go to [supabase.com](https://supabase.com) → **New project**.
- Pick a name (e.g. `mauchi-agreements`), set a strong database password and keep it somewhere safe, and choose the **Singapore** region (closest to the Philippines).
- Wait until the project finishes setting up.

**Step 2. Create the tables and private storage**
- In Supabase, open **SQL Editor → New query**.
- Open `supabase/migrations/20261214000000_mauchi_agreements.sql` in a text editor (Notepad or TextEdit), copy everything, paste it into the SQL Editor and press **Run**. It should finish with "Success".
- Check **Storage**: you should see two buckets, `agreement-files` and `signature-assets`, both marked private.
- If you use the Supabase CLI instead: `supabase link`, then `supabase db push`.

**Step 3. Block public sign-ups**
- **Authentication → Sign In / Providers** → turn off **Allow new users to sign up** → Save.
- Only people you add can sign in. Accounts that aren't listed as staff are refused by the server anyway.

**Step 4. Create your admin account**
- **Authentication → Users → Add user → Create new user**. Enter your email and a password, and tick **Auto Confirm User**.
- Back in **SQL Editor**, run this with your own email:
  ```sql
  insert into public.staff_members (user_id, email, display_name, role)
  select id, email, 'Your Name', 'admin'
  from auth.users where email = 'you@example.com';
  ```
- Add other staff the same way. Use `'admin'` for people who may manage Signature Settings, or `'staff'` for people who only see agreements. `supabase/add-staff.example.sql` also shows how to remove someone's access.

**Step 5. Copy three values**

From **Project Settings → API Keys** (and the Project URL from **Project Settings → Data API**):
- **Project URL**, like `https://abcd1234.supabase.co`
- **Publishable key**, starting with `sb_publishable_`
- **Secret key**, starting with `sb_secret_` (press Reveal). **Keep this private: never paste it into any file in this project or share it.**

If your project only shows the older keys, use the **anon** key as the publishable key and the **service_role** key as the secret key.

### Part 2 — Netlify

#### Option A: through GitHub (recommended, so updates deploy automatically)

**Step 6A. Put the project on GitHub**
- Create a free account at [github.com](https://github.com) → **New repository** → name it `mauchi-agreement` → choose **Private** → Create.
- Click **uploading an existing file**, drag in everything *inside* the unzipped `mauchi-agreement` folder (not the folder itself), then **Commit changes**.
- If GitHub won't take everything in one go, upload in smaller batches. Each file is under GitHub's 25 MB browser upload limit.

**Step 7A. Connect it to Netlify**
- Go to [app.netlify.com](https://app.netlify.com) → **Add new site → Import an existing project → GitHub**, authorise, and pick `mauchi-agreement`.
- Leave the build settings as they are; they're read from `netlify.toml`.
- If Netlify deploys straight away, that's fine: the site just won't work until Step 8 is done.

#### Option B: from your computer (no GitHub)

- Install **Node.js 22** from [nodejs.org](https://nodejs.org).
- Open a terminal in the unzipped folder and run:
  ```bash
  npm install
  npx netlify-cli login
  npx netlify-cli init        # choose "Create & configure a new site"
  ```
- Do Step 8, then deploy with:
  ```bash
  npx netlify-cli deploy --build --prod
  ```

**Step 8. Add the environment variables** (both options)

In Netlify: **Site configuration → Environment variables → Add a variable**, and add these four:

| Key | Value | Settings |
|---|---|---|
| `SUPABASE_URL` | your Project URL | default |
| `SUPABASE_PUBLISHABLE_KEY` | `sb_publishable_…` | default |
| `SUPABASE_SECRET_KEY` | `sb_secret_…` | tick **Contains secret values**; scope **Functions** only |
| `DOWNLOAD_TOKEN_SECRET` | a long random value (see below) | tick **Contains secret values**; scope **Functions** only |

For `DOWNLOAD_TOKEN_SECRET`, use any random string of 40 or more letters and numbers. A password manager's generator works well, or run `node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"`. Keep it fixed: if you change it later, buyers' existing "Download PDF again" links stop working (staff access is unaffected).

Optional: `BUYER_DOWNLOAD_DAYS` (default `30`) and `SIGNED_URL_SECONDS` (default `300`). See `.env.example`.

**Step 9. Deploy**
- **Deploys → Trigger deploy → Deploy site**, or for option B, run the deploy command.
- Wait for **Published**, which takes about 1–3 minutes.

**Step 10. Check that it's connected**
- Open `https://YOUR-SITE.netlify.app/api/config`. You should see text that includes `"configured":true`.
- In Supabase, go to **Authentication → URL Configuration** and set **Site URL** to your Netlify address.

### Part 3 — Go live

**Step 11. Activate Mauchi's signature** (buyers can't sign until you do this)
- Open `https://YOUR-SITE.netlify.app/staff/` and sign in with the admin account from Step 4.
- Go to **Signature Settings**.
- Choose **Upload image** (a transparent PNG is best; for a scan on white paper, leave "Make a white or light background transparent" ticked), or choose **Draw signature**.
- Enter the signatory's **printed name** and **title**, then press **Save and preview**. A full sample agreement watermarked PREVIEW appears.
- If it looks right, press **Activate this signature**.

Until a signature is active, the buyer page says online signing is unavailable, the server refuses to finalize agreements, and staff see a setup message.

To replace the signature later, repeat these steps. The new version applies to **new** agreements only. Completed agreements keep the signature they were signed with, and their PDFs never change. Every version is kept in **Signature history**.

**Step 12. Test it yourself**
- On your phone, open `https://YOUR-SITE.netlify.app`, fill it in, sign, and download the PDF.
- In `/staff/`, check that the agreement appears and that the PDF downloads.
- Optional automated check (from the project folder, with the same Supabase values):
  ```bash
  npm install
  SUPABASE_URL=... SUPABASE_PUBLISHABLE_KEY=... SUPABASE_SECRET_KEY=... npm run smoke:supabase
  ```
  This is read-only. It confirms the tables exist, both buckets are private, anonymous visitors can't read records or files, and an admin is set up.

**Step 13. Optional: your own domain**
- **Domain management → Add a domain** (for example `agreement.mauchiaesthetics.com`), then follow Netlify's DNS instructions.
- Then update the **Site URL** in Supabase (Step 10) to the new domain.

### Troubleshooting

| What you see | What to do |
|---|---|
| `/api/config` shows `"configured":false` | An environment variable is missing or misspelled. Fix it in Netlify, then **redeploy**: variables only take effect on a new deploy. |
| Staff sign-in says the account isn't authorised | Step 4's SQL wasn't run, or the email doesn't exactly match the user in Supabase. |
| Staff sign-in says "not configured" | `SUPABASE_PUBLISHABLE_KEY` is missing. Add it and redeploy. |
| Buyers see "Online signing is not available" | Step 11 isn't done yet. Activate a signature. |
| The Netlify deploy fails | Open the failed deploy in Netlify and look at the last lines of the log. Most often it's a typo in a variable name or a missing file from the upload. |
| The SQL in Step 2 fails with "already exists" | It was run twice. That's harmless if the first run succeeded; check that the tables and buckets exist. |

> **Never** put the secret key in any file under `public/`, and never commit `.env` to Git. The browser only ever receives the publishable key.

## 4. Security summary

- Service credentials stay in Netlify Functions. Every staff endpoint checks the signed-in user's role **on the server**.
- Buyers never query the database. The buyer's **Download PDF again** link carries a secret token derived from the agreement, so knowing or guessing a reference is not enough. Wrong references and wrong tokens get the same "not found" response.
- PDFs and signature images live in **private** buckets and are only reachable through signed links that expire within minutes.
- Row level security allows signed-in active staff to read agreements and admins to read signature versions. Nobody can write through the API.
- Database rules make accepted agreements, terms versions and signature versions **immutable**. A completed PDF reference can't be changed and agreements can't be deleted.
- The site sends a strict Content-Security-Policy with no third-party scripts or fonts, plus `noindex` on staff pages.
- Only the drawn signature image is collected. No fingerprints or biometric identifiers are requested or stored.
- For an audit trail, each agreement also records the buyer's IP address and browser user agent. Mention this in your privacy notice, or remove it in `api-submit.mjs` if you prefer not to keep it.

## 5. Changing the agreement wording later

1. Update the DOCX and run `python3 scripts/extract-terms.py "server/terms/source-….docx" server/terms/terms-v3.json ISCA-v3`.
2. Point `CURRENT_TERMS_FILE` in `server/lib/terms.js` at `terms/terms-v3.json` and deploy.

Each version's exact text is stored permanently in `terms_versions`, and every agreement records which version the buyer accepted. A buyer who still has the old page open is asked to reload before signing. Don't edit a published terms file in place: the server checks its fingerprint and refuses edited wording.

## 6. Local development and tests

```bash
npm install
npm run dev               # http://localhost:8888 with a local TEST backend and the marked SAMPLE signature
npm run dev:no-signature  # same, but no active signature (to see the setup messages)
npm run test:sql          # applies the migration to a throwaway PostgreSQL and tests access rules (needs PostgreSQL 15+)
npm run test:e2e          # browser tests on desktop and phone (needs Chrome; set CHROME_PATH) and poppler-utils
npm run sample-pdf        # writes a sample PDF through the real submission workflow
```

Local test accounts (local mode only): `admin@mauchi.test` / `local-admin-only`, `staff@mauchi.test` / `local-staff-only`.

The local backend stores everything in `.local-data/` and refuses to run on Netlify.

## 7. Known limits

- **Scripts in the PDF.** Names and addresses can use Latin (including accented letters and Vietnamese), Greek, Cyrillic, Chinese, Japanese and Korean. Arabic, Hebrew, Thai and Indic scripts need text-shaping support that the PDF engine lacks. The form asks for those fields in Latin letters instead, as couriers usually require, rather than printing broken text.
- **Buyer re-download window.** The buyer's link works for `BUYER_DOWNLOAD_DAYS` (30 by default). After that, staff can download the PDF from the dashboard.
- **Rate limits.** `netlify.toml` and each function's `config.rateLimit` apply Netlify's per-IP rate limits. Check that your Netlify plan supports them.
