# How we work together

Short rules so seven people can work in one repository without problems.

**Our goal:** a demo of the app for the presentation – see [docs/product/demo-mode.md](docs/product/demo-mode.md).

## 1. Language

- **Everything in English:** code, comments, commit messages, pull requests, documents.
- Write short, simple sentences. It is fine if your English is not perfect.

## 2. Tasks

- We plan and share tasks outside GitHub (in our own team tool). We do not use GitHub issues.
- Before you start, tell the team what you work on, so two people don’t build the same thing.

## 3. Branches

- Never push directly to `main`.
- Create one branch per task:
  - `feature/short-name`, e.g. `feature/daily-diary`
  - `fix/short-name`, e.g. `fix/time-jump`
  - `docs/short-name` for documents

## 4. Commits

- Small commits with a clear message in the present tense:
  - `Add daily diary screen`
  - `Fix reminder time zone`

## 5. Pull requests

- Open a pull request into `main` and describe what you changed.
- At least **one other team member** reviews and approves it.
- Delete the branch after the merge.

## 6. Secrets

- This repository is **public**. **Never commit passwords, API keys or `.env` files.**
- Put local secrets in `.env` (it is ignored by Git). Share them only in a private channel.
- If you committed a secret by mistake: tell the team immediately. The key must be replaced.

## 7. Decisions

- Important technical decisions get a short file in `docs/decisions/` (number + title), for example `0002-barcode-database.md`.
- Business knowledge goes into `PROJECT_KNOWLEDGE.md`.
