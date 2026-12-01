# Code checks and CI

| When                      | Where        | What runs                                       | Blocks?                 |
| ------------------------- | ------------ | ----------------------------------------------- | ----------------------- |
| `git commit`              | Your machine | ESLint auto-fix, then a Claude security review  | Yes, the commit         |
| `git push`                | Your machine | Nothing                                         | –                       |
| PR opened or updated      | GitHub       | E2E tests and a Claude code review, in parallel | No, but fails the check |
| PR opened or merged       | GitHub       | Moves the PR's `KAN` tickets in Jira            | No, but fails the check |
| "Run workflow" in Actions | GitHub       | E2E tests on the branch you pick                | –                       |
| `@claude` in an issue/PR  | GitHub       | Claude does what the comment asks               | –                       |

No checks are required to merge, so a red check doesn't stop a merge on its own. `master` is not tested after a merge.

## On commit (`.husky/pre-commit`)

Husky installs the hook when you run `npm install`.

1. **lint-staged** runs `eslint --fix` on staged `*.js`, `*.ts` and `*.tsx` files. Errors it can't fix block the commit.
2. **Security review** (`.husky/security-review.mjs`) sends the staged diff to the `security-reviewer` agent. The commit is blocked unless it returns PASS. It reports only exploitable vulnerabilities, not style or bugs.

You need the [Claude Code CLI](https://code.claude.com) installed and signed in, or every commit is blocked. `--no-verify` skips both steps. Don't use it to get past a security finding.

After you write the message, `.husky/commit-msg` adds the Jira key from the branch name to it. It never blocks a commit. See [jira.md](jira.md).

## On pull requests

**E2E tests (pull request)**: builds the app, runs the Playwright tests in Chromium, and publishes the HTML report to GitHub Pages. A PR comment links to the report and is updated on each push. Reports are kept for 14 days, and fork PRs get no report.

**Claude code review**: reviews the PR with the repo's own agents and posts inline comments plus a summary comment per agent:

| Agent                 | Reviews                                      | Rules in                                |
| --------------------- | -------------------------------------------- | --------------------------------------- |
| `playwright-reviewer` | `tests/`, `playwright.config.ts`             | `.claude/agents/playwright-reviewer.md` |
| `code-reviewer`       | Everything else (except `package-lock.json`) | `.claude/agents/code-reviewer.md`       |

An agent with nothing to review is skipped. Draft PRs are reviewed when marked ready, and fork PRs are skipped. Findings are labelled Blocker, Major, Minor or Nit. An agent's check fails when it reports a Blocker. The agents get ESLint results for the changed files and `tsc` results with the diff. To change what gets flagged, edit the agent's `.md` file.

A new push to a PR cancels its runs still in progress.

**Jira ticket status**: moves the `KAN` tickets named in the PR's branch name or title to In Progress when the PR is opened or reopened, and to Done when it is merged. See [jira.md](jira.md).

## Files

| File                                            | Purpose                                                       |
| ----------------------------------------------- | ------------------------------------------------------------- |
| `.github/workflows/e2e-tests-pr.yml`            | E2E tests on pull requests                                    |
| `.github/workflows/e2e-tests-manual.yml`        | E2E tests from the Actions tab                                |
| `.github/workflows/reusable-e2e-tests.yml`      | Shared test job used by both of the above                     |
| `.github/workflows/reusable-publish-report.yml` | Shared job that publishes the report to the `gh-pages` branch |
| `.github/workflows/claude-code-review.yml`      | Claude code review on pull requests                           |
| `.github/workflows/claude-mentions.yml`         | Responds to `@claude`                                         |
| `.github/workflows/jira-transition.yml`         | Moves `KAN` tickets in Jira when a PR is opened or merged     |

The Claude workflows use the `CLAUDE_CODE_OAUTH_TOKEN` repository secret. The Jira workflow uses the `JIRA_*` secrets in [jira.md](jira.md).
