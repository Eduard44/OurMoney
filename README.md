# Our Money

A budget tracker for a couple of freelancers: joint and personal expenses, monthly category budgets, credit cards and installments, multi-currency freelance income (Upwork, Fiverr, direct clients via Wise/PayPal), a joint pot, and savings goals. Amounts are in Philippine pesos.

It is a single page (`index.html`) with no build step, hosted on GitHub Pages.

## Where the data lives

This repository is **public** and contains only the website's code — never any budget data.

Your entries are saved as `data.json` in a **separate private repository** that you own. Each device connects once with a GitHub token, which stays in that browser only. Every change is a commit, so the private repo's history is also a full backup.

## Setup

1. **Turn on GitHub Pages** for this repo: Settings → Pages → Build and deployment → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save. After a minute the site is at `https://eduard44.github.io/OurMoney/`.
2. **Create a private data repository**, e.g. `OurMoney-data`. Leave it empty.
3. **Create a fine-grained token** at <https://github.com/settings/personal-access-tokens/new>:
   - Repository access: *Only select repositories* → `OurMoney-data`
   - Permissions → Repository permissions → **Contents: Read and write**
   - Pick an expiration and note the date — when it expires, make a new one and reconnect.
4. **Open the site on each phone/laptop**, enter `Eduard44/OurMoney-data` and the token, and press Connect. Share the token with your partner privately (never post it anywhere public).

## Moving data from the Claude version

In the Claude version, open **Setup → Copy all data (JSON)**. On this site, open **Setup → Import data**, paste, and confirm.

## Notes

- Changes save to GitHub about a second after you make them; other devices pick them up within a minute or when you switch back to the tab.
- Works offline: changes are kept in the browser and sent when you're back online.
- Exchange rates and platform fees in Setup are only for estimates; enter the pesos that actually landed for real figures.
