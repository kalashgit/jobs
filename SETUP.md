# Jobbot setup

This repository remains **public**. It contains the static iPhone PWA and deployment workflow only. Do not upload personal CV data, application records, databases, Gmail credentials, app passwords, or access tokens here.

## 1. Enable GitHub Pages

1. Open this repository: https://github.com/kalashgit/jobs
2. Open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Save.

The workflow at `.github/workflows/pages.yml` extracts the eight static files from `jobbot-pwa.zip` and deploys them. It runs on the next push affecting that archive or when manually started from **Actions → Deploy Jobbot PWA → Run workflow**.

After a successful deployment, the app URL should be:

https://kalashgit.github.io/jobs/

## 2. Add the app to iPhone

1. Open the deployed URL in Safari.
2. Tap **Share → Add to Home Screen**.
3. Launch Jobbot from the Home Screen.

## 3. Backend status

The automated worker is currently paused. Its Python source and personal data are not present in the current public branch, so the scheduled worker cannot safely run here yet.

The original `jobbot-private.zip` archive was removed from the current public branch. It had contained personal application data. Removing the latest copy does **not** remove it from earlier Git commits; the repository history still needs to be cleaned to eliminate that historical copy.

Do not run the old root-level `unpack.yml` workflow against this public repository. Do not restore or upload `jobbot-private.zip`.

## 4. Credentials

Never commit credentials. When a separate worker is configured, put Gmail app passwords and any API keys in that worker repository's **Settings → Secrets and variables → Actions**. Enter GitHub fine-grained tokens only into the app's own connection screen; never paste them into chat or commit them.

## 5. Current limitations

- PWA deployment requires the one-time GitHub Pages setting in step 1.
- The worker, email sending, reply detection, and form automation are not active.
- Applications must remain user-approved; do not enable unattended submission.
