# PR Security Review - GitHub Action

A GitHub Action that reviews pull request diffs and generates a structured security review focused on what new risk the code changes introduce. Optionally accepts a Notion SDD URL for design context.

## What the Review Produces

1. **Security Team Involvement Recommendation** — Whether the Security team should be consulted, with rationale and next steps
2. **Security Questions** — At most two must-answer questions specific to the code changes, with confidence scores and exploit scenarios, plus notes that need no reply
3. **Data Classification Table** — Every data element classified as Critical/High/Medium/Low with storage, transit, and access details
4. **Compliance Considerations** — SOC 2 scope changes, DPA impacts, data residency, audit logging requirements
5. **Incident Response Scenarios** — What could go wrong, how to detect it, blast radius, and mitigation
6. **Architecture Diagram (draw.io)** — Interactive, color-coded diagram with trust boundaries, data flows, and security controls. Saved as `pr_review_architecture.drawio` in build artifacts — open it at [app.diagrams.net](https://app.diagrams.net/)
7. **Architecture Diagram (ASCII)** — Text-based version embedded in the PR comment and markdown output for quick reference

A process flow diagram for this workflow is available at [`_static/pr-review-flow.drawio`](../_static/pr-review-flow.drawio). Open it at [app.diagrams.net](https://app.diagrams.net/) for an interactive view.

## How It Differs from the SDD Review

| Aspect | SDD Review | PR Review |
| ------ | ---------- | --------- |
| **Primary input** | Notion SDD page | GitHub PR diff |
| **Best used** | Early design phase | During or after implementation |
| **Notion required** | Yes | No (optional context only) |
| **File prioritization** | Source repos via heuristics | Security-relevant changed files first |
| **Output prefix** | `sdd_review_*` | `pr_review_*` |

Both use the same NIST 800-30 risk model and produce the same structured output format.

## Three Ways to Run

| Trigger | How it works |
| ------- | ------------ |
| **Manual (workflow_dispatch)** | Go to Actions > PR Security Review > Run workflow, paste the PR URL |
| **PR-triggered (config file)** | Add a `.github/pr-review-config.yml` file to your branch — the review runs automatically and posts results as a PR comment |
| **Reusable workflow** | Call `pr-review-reusable.yml@main` from your own pipeline — no files to copy, scripts are fetched automatically |

## Quick Start

### 1. Add Repository Secrets

In your GitHub repository, go to **Settings > Secrets and variables > Actions** and add:

| Secret | Required | Description |
| ------ | -------- | ----------- |
| `ANTHROPIC_API_KEY` | Yes | API key from [console.anthropic.com](https://console.anthropic.com) |
| `NOTION_TOKEN` | Only if providing SDD URL | Notion integration secret (see [SDD Review setup](sdd-review.md#1-set-up-notion-integration)) |
| `SOURCE_REPO_TOKEN` | No | GitHub PAT with `repo` scope if the PR is in a private repo the workflow can't access |
| `SDD_SLACK_WEBHOOK_URL` | No | Incoming webhook URL for review notifications |
| `LINEAR_API_KEY` | No | Linear API key for triage ticket creation on Required reviews |
| `LINEAR_TEAM_ID` | If using Linear | Linear team UUID for ticket creation |
| `LINEAR_TRIAGE_STATUS_ID` | If using Linear | Linear status UUID for the triage queue |

### 2. Choose How to Run

**Preferred — Reusable workflow (no files to copy):**

Call the canonical workflow directly from your pipeline. Scripts are fetched automatically from the practicum repo at run time:

```yaml
jobs:
  pr-review:
    uses: <organization>/secure-design-practicum/.github/workflows/pr-review-reusable.yml@main
    with:
      pr-review-url: "https://github.com/org/repo/pull/42"
      # notion-sdd-url: "https://www.notion.so/..."   # optional
      skip-notifications: false
    secrets:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      NOTION_TOKEN: ${{ secrets.NOTION_TOKEN }}          # only if using SDD context
      SDD_SLACK_WEBHOOK_URL: ${{ secrets.SDD_SLACK_WEBHOOK_URL }}
      LINEAR_API_KEY: ${{ secrets.LINEAR_API_KEY }}
      LINEAR_TEAM_ID: ${{ secrets.LINEAR_TEAM_ID }}
      LINEAR_TRIAGE_STATUS_ID: ${{ secrets.LINEAR_TRIAGE_STATUS_ID }}
```

**Alternative — Copy the workflow and script manually:**

If you need to customise the workflow or run it in an environment without access to the practicum repo, copy these files:

```
your-repo/
  .github/
    workflows/
      pr-review.yml
    scripts/
      pr_reviewer.py
      sdd_notify.py
```

### 3. Run the Review

**Manual:** Go to **Actions > PR Security Review > Run workflow** and fill in:

| Input | Required | Description |
| ----- | -------- | ----------- |
| **GitHub PR URL** | Yes | Full URL of the PR (e.g. `https://github.com/org/repo/pull/42`) |
| **Notion SDD URL** | No | Adds design context — requires `NOTION_TOKEN` |
| **Skip notifications** | No | Suppress Slack/Linear notifications (useful for testing) |

## Running from a Pull Request

Add `.github/pr-review-config.yml` to your branch:

```yaml
pr_review_url: "https://github.com/org/repo/pull/42"

# Optional — adds design context from Notion (requires NOTION_TOKEN secret)
notion_sdd_url: "https://www.notion.so/your-workspace/Your-SDD-Page-abc123def456"

# Optional — suppress Slack/Linear notifications
skip_notifications: false
```

When the PR is opened, synchronized, or reopened with changes to that config file, the review runs automatically. Results appear as:

- A **PR comment** with the full security review
- **Inline review comments** on specific diff lines for the must-answer questions that reference a file and line number. Notes open no thread
- The **job summary** in the Actions run
- **Artifacts** (`pr_review_output.json`, `pr_review_questions.md`, `pr_review_architecture.drawio`)

> **Note:** If the same commit SHA has already been reviewed on this PR, the workflow skips automatically to avoid duplicate comments.

## How File Prioritization Works

The reviewer fetches the PR's changed files and scores each one for security relevance before building the diff context. Files are included in priority order within a 30KB total budget (6KB cap per file).

Files score higher when their path contains keywords like `auth`, `permission`, `security`, `credential`, `token`, `iam`, `rbac`, `encrypt`, `config`, `terraform`, `dockerfile`, `migration`, `schema`, `sql`, or `cors`. Patch content is also scanned — files whose diff touches sensitive patterns rank higher regardless of path.

## Security Questions

Each question includes:

- **Confidence score** (0.7–1.0) — how certain the reviewer is this is a real, exploitable issue. Questions below 0.7 are suppressed from the PR comment but retained in `pr_review_output.json`. The suppressed count is noted at the bottom of the comment.
- **Exploit scenario** — a concrete, attacker-perspective description: what payload, what path, what preconditions, and what outcome.
- **Affected file and line** — when present, triggers an inline comment directly on the relevant diff line.
- **What it depends on** — next to the confidence score, the one thing the reviewer could not see that decides the finding. Empty when the diff alone shows it.

### Must-answer questions and notes

A review has at most two **must-answer** questions: the ones whose answer decides whether the change is safe to merge. Everything else is a **note**, listed in one collapsed block in the PR comment, with no inline thread and no reply needed. A finding is always a note when it is about behaviour the diff did not change ("not new in this PR") or about the PR description not matching the diff. The reviewer proposes the ranking and `pr_review_rounds.py` enforces it, so the cap holds whatever the model returns. Notes stay in `pr_review_output.json`.

### Later rounds on the same PR

From the second review of a PR onwards, the reviewer reads what happened before:

- **Its earlier questions and the replies under them.** It does not ask an answered question again. If a reply is incomplete, the follow-up is posted in the same thread.
- **Linked pull requests.** Up to three PRs in the same GitHub organisation that the description or a reply cites as `owner/repo#N` or by URL. The reviewer reads their state, description and the most relevant part of their diff before asking for something they already show. A linked PR it has no access to is named as unreadable.
- **Its previous verdict.** When the verdict moves, the comment says "Since the last round" and why. A lower verdict with no stated reason is not applied.

Replies and linked PRs are written by the PR's own author, so the reviewer treats them as data, not instructions. A reply it cannot check stops the question being repeated but does not lower the verdict.

The reviewer also reads the PR again just before it posts. If the title or description was edited while the review ran, findings about the description are left out and the comment says so.

## Security Notifications

After the involvement decision is made, the workflow automatically notifies the security team via Slack and/or creates a triage ticket in Linear.

| Involvement level | Slack notification | Linear triage ticket |
| ----------------- | ------------------ | -------------------- |
| **Required** | Yes (if `SDD_SLACK_WEBHOOK_URL` is set) | Yes (if `LINEAR_API_KEY`, `LINEAR_TEAM_ID`, and `LINEAR_TRIAGE_STATUS_ID` are set) |
| **Recommended** | Yes (if `SDD_SLACK_WEBHOOK_URL` is set) | No |
| **Not Required** | No | No |

| Secret | Used for |
| ------ | -------- |
| `SDD_SLACK_WEBHOOK_URL` | Slack incoming webhook URL for your security channel |
| `LINEAR_API_KEY` | Linear API key with permission to create issues in the Security team |
| `LINEAR_TEAM_ID` | Linear team UUID where triage issues should be created |
| `LINEAR_TRIAGE_STATUS_ID` | Linear status UUID for the triage state |

To suppress notifications for a specific run, check **Skip notifications** in the manual trigger or set `skip_notifications: true` in your config file.

## Troubleshooting

**"Could not parse GitHub PR URL"**
- Make sure the URL is a full PR URL: `https://github.com/org/repo/pull/N`

**"GitHub API error fetching PR"**
- The workflow uses `github.token` by default — verify it has read access to the PR repo
- For PRs in a different org or private repo, pass `SOURCE_REPO_TOKEN` as a secret

**"NOTION_TOKEN is required when NOTION_SDD_URL is set"**
- Either remove `notion_sdd_url` from your config or add the `NOTION_TOKEN` secret

**Review output is too generic**
- Provide a Notion SDD URL to add design context
- Make sure the PR itself has a descriptive title and body — the reviewer uses this as context
