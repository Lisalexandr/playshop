# Jira

Work is tracked in the Jira project `KAN`. A Jira key (for example `KAN-12`) is optional, but put it in your work so Jira can show the branches, commits and PRs on the ticket.

## Linking work to a ticket

Jira finds the key in these places:

| Where          | Example                                    | How                                         |
| -------------- | ------------------------------------------ | ------------------------------------------- |
| Branch name    | `feature/KAN-12-promo-field`               | You name it                                 |
| Commit message | `Refs: KAN-12`                             | Added for you from the branch name (below)  |
| PR title       | `feat(cart): add promo field [KAN-12]`     | You write it. The PR description isn't read |

On commit, `.husky/commit-msg` takes the first `KAN-<number>` from the branch name and adds a `Refs: KAN-<number>` trailer to the message. It skips the commit if the message already has a `KAN-` key, the branch has none, or a merge is in progress. It never blocks a commit.

## One-time setup: GitHub for Jira

A Jira admin does this once:

1. In Jira, open **Apps → Explore more apps**, and install **GitHub for Jira**.
2. Open the app's configuration page, connect the GitHub account that owns this repository, and give it access to the repository.
3. Optionally, turn on backfill to import older branches, commits and PRs that already have a key.

After that, the **Development** panel on each `KAN` ticket shows its branches, commits and PRs.

## Tickets move with their PRs

The **Jira ticket status** workflow (`.github/workflows/jira-transition.yml`) moves the `KAN` tickets named in a PR's branch name or title:

| PR event           | Ticket moves to |
| ------------------ | --------------- |
| Opened or reopened | In Progress     |
| Merged             | Done            |

A PR closed without merging leaves its tickets alone, and a ticket already in that status is skipped. A PR with several keys moves all of them. Commit messages aren't read. Fork PRs are skipped, because they get no secrets.

The workflow calls the Jira REST API itself, so it doesn't depend on GitHub for Jira. If a key doesn't exist or Jira rejects the call, the workflow's check fails and the run log says why. If one key fails, the others still move. Like the other checks, it doesn't block a merge.

### One-time setup: Jira secrets

The workflow signs in to Jira as one user, and the moves show in the ticket history as that user's.

1. Signed in as a user who can move `KAN` tickets, open [API tokens](https://id.atlassian.com/manage-profile/security/api-tokens) and click **Create API token** (not the one with scopes).
2. Add three repository secrets, in **Settings → Secrets and variables → Actions**, or with `gh secret set <name>`:

| Secret            | Value                            |
| ----------------- | -------------------------------- |
| `JIRA_BASE_URL`   | `https://playshop.atlassian.net` |
| `JIRA_USER_EMAIL` | That user's Atlassian email      |
| `JIRA_API_TOKEN`  | The token from step 1            |

API tokens expire. When the workflow starts failing with `401`, create a new token and update `JIRA_API_TOKEN`.

## Jira in Claude Code

`.mcp.json` adds the Atlassian MCP server, so Claude Code can read and update `KAN` tickets in this repo. The first time you open Claude Code here, approve the `atlassian` server. Then run `/mcp` and sign in to Atlassian. Claude gets the same access to Jira that your Atlassian account has.
