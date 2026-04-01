# GitHub Achievements Automation Kit

This workspace implements a quick-win-first workflow to unlock as many GitHub achievements as possible in sandbox repos.

It is designed for two accounts:
- main account (your primary profile)
- alt account (collaboration/testing account)

## 1) Prerequisites

- `python3` and `git`
- Two GitHub personal access tokens (classic is fine for sandbox):
  - `GH_MAIN_TOKEN` for your main account
  - `GH_ALT_TOKEN` for your alt account
- Token scopes (minimum practical):
  - `repo`
  - `read:user`
  - `user:email`

Export tokens before running:

```bash
export GH_MAIN_TOKEN="..."
export GH_ALT_TOKEN="..."
```

## 2) Initialize tracker

```bash
python3 scripts/github_achievements_toolkit.py tracker-init --output-dir tracker
```

This creates:
- `tracker/achievements_status.md`
- `tracker/batch_log.csv`

## 3) Setup sandbox repositories + collaborators

```bash
python3 scripts/github_achievements_toolkit.py setup \
  --main-repo gh-achievements-main \
  --alt-repo gh-achievements-alt
```

What this does:
- creates repos on both accounts (if missing)
- invites each account as collaborator to the other's repo

After invites are sent, accept pending invites from both accounts.

## 4) Unlock Quickdraw

Run this after setup using your main repo owner and name:

```bash
python3 scripts/github_achievements_toolkit.py quickdraw \
  --owner YOUR_MAIN_USERNAME \
  --repo gh-achievements-main \
  --token-env GH_MAIN_TOKEN
```

This creates and closes an issue immediately.

## 5) Pull Shark + Pair Extraordinaire tier farming

Create and merge tiny co-authored PRs in batches:

```bash
python3 scripts/github_achievements_toolkit.py batch-prs \
  --owner YOUR_MAIN_USERNAME \
  --repo gh-achievements-main \
  --count 5 \
  --main-username YOUR_MAIN_USERNAME \
  --main-name "Your Main Name" \
  --main-email "your_main_noreply_email@users.noreply.github.com" \
  --alt-name "Your Alt Name" \
  --alt-email "your_alt_noreply_email@users.noreply.github.com" \
  --request-review
```

Notes:
- Co-author metadata is included in commit messages.
- This supports progression for Pull Shark and Pair Extraordinaire tiers.

## 6) YOLO pattern in sandbox only

```bash
python3 scripts/github_achievements_toolkit.py yolo \
  --owner YOUR_MAIN_USERNAME \
  --repo gh-achievements-main \
  --main-username YOUR_MAIN_USERNAME \
  --main-name "Your Main Name" \
  --main-email "your_main_noreply_email@users.noreply.github.com" \
  --alt-name "Your Alt Name" \
  --alt-email "your_alt_noreply_email@users.noreply.github.com"
```

This requests review and merges immediately (sandbox use only).

## 7) Galaxy Brain + Starstruck

### Galaxy Brain (manual, discussion-based)
1. Enable Discussions in sandbox repo settings.
2. Main account opens a question in Discussions.
3. Alt account posts answer.
4. Main account marks answer as accepted.
5. Repeat until the achievement appears.

### Starstruck (organic)
- Needs stars from distinct users over time.
- Improve repo title/README/topics and share publicly.

## 8) Achievement categories

- Obtainable now: Quickdraw, Pull Shark, Pair Extraordinaire, YOLO, Galaxy Brain, Starstruck
- Paid-only (skipped): Public Sponsor
- Not reliably obtainable now: Heart On Your Sleeve, Open Sourcerer, legacy event badges

## 9) Safety

- Use only sandbox repositories.
- Avoid spam behavior and unnatural bursts.
- Keep meaningful commit messages and small, clean changes.
# Dev
