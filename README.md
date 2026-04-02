# GitHub Daily Digest

A Claude Code-powered daily and weekly digest of merged PRs across your GitHub repos, delivered as a Slack DM.

## What It Does

- **Daily (Mon–Fri 9am)**: Fetches all merged PRs from the past 24h (or since Friday on Mondays), analyzes each with a 2-3 sentence summary of what changed and why it matters, and DMs you on Slack.
- **Weekly (Monday 9am)**: Same as daily but covers the full week, with a highlights narrative that connects the dots across all PRs.

## Prerequisites

- [Claude Code](https://claude.ai/code) installed
- A GitHub personal access token with `repo` scope
- Slack MCP connected in Claude Code (for DM delivery)

## Setup

### 1. Clone this repo

```bash
git clone <repo-url>
cd github-daily-digest
```

### 2. Add the GitHub MCP server

```bash
claude mcp add github -- npx -y @modelcontextprotocol/server-github
```

Set your GitHub token as an environment variable (add to your shell profile):

```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_your_token_here"
```

### 3. Configure

Copy the example config and edit with your values:

```bash
cp config.example.yaml config.yaml
```

Edit `config.yaml` with your repos, engineers, and preferences:

```yaml
repos:
  - your-org/your-repo
  - another-org/another-repo

engineers:
  - githubuser1
  - githubuser2

slack:
  channel: "DM"

schedule:
  daily: "0 9 * * 1-5"
  weekly: "0 9 * * 1"
  timezone: "America/New_York"
```

### 4. Create the scheduled triggers

From this project directory in Claude Code, run:

```
/schedule create daily-digest --cron "0 9 * * 1-5" --prompt-file prompts/daily.md
/schedule create weekly-rollup --cron "0 9 * * 1" --prompt-file prompts/weekly.md
```

### 5. Test it

Run a one-off test to make sure everything works:

```
/schedule run daily-digest
```

## Configuration

| Field | Description |
|-------|-------------|
| `repos` | List of GitHub repos to track (`owner/repo` format) |
| `engineers` | GitHub usernames to filter by. Omit or leave empty to include all authors. |
| `slack.channel` | `"DM"` for direct message, or a channel name like `"#engineering-digest"` |
| `schedule.daily` | Cron expression for daily digest |
| `schedule.weekly` | Cron expression for weekly rollup |
| `schedule.timezone` | Your timezone |

## Customizing

The digest format and analysis depth are controlled by the prompt files in `prompts/`. Edit them to change how PRs are summarized, grouped, or formatted.
