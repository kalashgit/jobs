# Jobbot setup (iPhone, Safari, about 25 minutes)

## A. Private repo (the worker)
1. github.com > New repository > `jobbot` > **Private** > Create.
2. Add file > Upload files > `jobbot-private.zip` (one file) > Commit.
3. Add file > Create new file > name `.github/workflows/unpack.yml` > paste `unpack.yml` > Commit.
4. Actions tab > "unpack" > Run workflow. Wait for the green tick.
5. Add file > Create new file > name `.github/workflows/jobbot.yml` > paste `jobbot.yml` > Commit.
   (A workflow cannot create workflow files, so steps 3 and 5 are manual.)

## B. Gmail secrets (needed only for sending and reply detection)
1. Use a dedicated job-search Gmail. Google Account > Security > turn on 2-Step Verification > App passwords > create one named jobbot.
2. Repo > Settings > Secrets and variables > Actions > New repository secret:
   - `GMAIL_ADDRESS` = the Gmail address (this is also the address on your CV)
   - `GMAIL_APP_PASSWORD` = the 16-character app password
3. Optional free AI polish: secrets `LLM_BASE_URL`, `LLM_MODEL`, `LLM_API_KEY` (any OpenAI-compatible service), then set `"use_llm": true` in More > Profile > Preferences. Letters work without it.
Without these secrets the system still finds, scores and prepares everything; it just never sends or reads mail.

## C. First run
Actions > "jobbot" > Run workflow > force = `true`. Open the run: the self-test must be green. Failed job sources show up in the app under Auto > Errors.

## D. Public repo (the phone app)
1. New repository > `jobbot-pwa` > **Public**.
2. In Files, tap `jobbot-pwa.zip` to unzip. Add file > Upload files > select all 8 files > Commit.
3. Settings > Pages > Deploy from a branch > `main` / root > Save.
4. Open `https://YOUR-USERNAME.github.io/jobbot-pwa/` in Safari > Share > Add to Home Screen.

## E. Token (lets the app read and write your private repo)
GitHub > Settings > Developer settings > Fine-grained tokens > Generate. Repository access: only `jobbot`. Permissions: Contents = Read and write, Actions = Read and write. Paste into the app with your username, `jobbot`, `main`.

## Daily use
- Today > Review queue: Open posting, then Ready (to prepare CV and letter), I applied, or Skip.
- Today > Ready to send: read the letter, then Approve and send. Nothing is ever sent without this tap. Sending happens on the next run (within 3 hours), or tap Auto > Run now.
- Jobs with no email in the posting give you a package: Copy letter, Open posting, then I applied myself.
- Auto: Pause/Start, Run now, errors.

## Check before first real send
- More > Profile > CV facts: confirm the Polish lines (they are drafted translations) and the dates.
- Send your first application to a friend's address to see exactly what arrives.

## New: companies and forms
- **Companies:** the system collects Greenhouse/Lever/Ashby boards from links in job posts. To add one by hand: Auto > Add a company > paste a link like `https://jobs.lever.co/company`.
- **Prefill a form:** open a draft in Today > Ready to send. If the posting has no email, tap "Prefill the form for me". It fills only what is true (name, email, phone, location, your CV, the letter) and shows exactly what it would enter. Nothing is submitted until you tap "Approve and submit" and confirm.
- **It stops and tells you** when a form has a CAPTCHA, needs a login, asks a question it cannot answer truthfully, or is on LinkedIn, Indeed, Workday and similar portals. Then use Copy letter and apply by hand.
- **Saved answers:** More > Profile > Saved answers. Fill in only what is true for you (work authorisation, notice period, and so on). `auto_consent: true` lets it tick privacy boxes for you; the default is off.
- The browser install only runs when you ask for a form, so it uses little of your free minutes.
