# Productivity dashboard

My personal dashboard: projects, calendar, task list, focus timer, habits and a brain dump.

The published page is password locked. On every push to `main`, a GitHub Action encrypts `src/index.html` with [StaticCrypt](https://github.com/robinmoisson/staticrypt) using the `STATICRYPT_PASSWORD` repository secret (a 4-digit code works), then deploys only the encrypted copy to GitHub Pages. If the secret is missing, nothing is published.

Tasks, notes and timer logs are saved in the browser, not in this repo.
