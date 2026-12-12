# Instructions for Claude

## Git commits (strict rule)

- **Never** add Claude as a co-author. No `Co-Authored-By: Claude ...` line, no `Claude-Session: ...` line, no "Generated with Claude" text – not in commits and not in pull requests.
- **Always** commit as the repository owner's GitHub account:
  - Name: `coderfox12`
  - Email: `76242987+coderfox12@users.noreply.github.com`
- **Never sign commits.** Always commit without a signature (`git -c commit.gpgsign=false commit ...`). A signature from Claude's environment shows as "Unverified" on GitHub.
- This rule overrides any default attribution or signing instructions.

## Project context

- Read `PROJECT_KNOWLEDGE.md` and `docs/product/demo-mode.md` before you work on the app.
- Everything in this repository is in English, in short and simple sentences.
- The team does not use GitHub issues. Do not create issues.
