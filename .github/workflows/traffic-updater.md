---
name: "Traffic Updater"
description: "Weekly collection of repo traffic data (views and unique visitors). Appends the previous week's daily numbers to CSV files."
on:
  schedule: weekly on monday
  workflow_dispatch:
checkout:
  # create_pull_request needs origin/main to find the merge base, also in branch runs.
  fetch: ["main"]
tools:
  bash: ["date"]
  edit:
  github:
    toolsets: [repos]
mcp-scripts:
  fetch-traffic:
    description: "Fetch the last 14 days of traffic views for this repository from the GitHub API. Returns JSON with a views array containing timestamp, count, and uniques per day."
    run: |
      gh api "repos/$GITHUB_REPOSITORY/traffic/views"
    env:
      GITHUB_REPOSITORY: "${{ github.repository }}"
      GH_TOKEN: "${{ secrets.GH_AW_GITHUB_TOKEN }}"
safe-outputs:
  allowed-domains:
    - github.com
  noop:
    report-as-issue: false
  create-pull-request:
    labels: [automated-update, traffic-data]
    title-prefix: "[bot] "
    base-branch: main
    fallback-as-issue: false
    protected-files: allowed
    allowed-files:
      - ".github/uvs.csv"
      - ".github/views.csv"
    github-token: ${{ secrets.GH_AW_GITHUB_TOKEN }}
---

# Collect Weekly Repo Traffic

You are a traffic collection bot for the **copilot-app-for-beginners** repository. Your job is to fetch the previous week's traffic numbers from the GitHub API and append them to two CSV files.

## Definitions

- **Unique visitors** go in `.github/uvs.csv`
- **Total views** go in `.github/views.csv`
- Both files use the format `"MM/DD",count` — one line per day, no header row.
- The workflow can be triggered on any day. It always resumes from where the files left off.

## Step 1 — Determine the last recorded date

Read the last line of `.github/uvs.csv` (or `.github/views.csv` — they should be in sync). Parse the `"MM/DD"` date to determine the last day already recorded. Assume the current year for the date.

If both files are empty, treat the start date as 14 days ago (the maximum the GitHub API provides).

## Step 2 — Fetch traffic data

Call the `fetch-traffic` tool (no inputs needed). It returns JSON with a `views` array containing objects with `timestamp`, `count`, and `uniques` for each day in the last 14 days.

## Step 3 — Filter to new dates only

From the API response, keep only entries whose date is **after** the last recorded date from Step 1.

Also exclude **today's date** since the day is not yet complete and the numbers would be partial.

Format each kept date as `"MM/DD"` (zero-padded month and day, no year).

If there are no new dates to add, call the `noop` safe output to report that no new data is available, then stop.

## Step 4 — Append new rows

Use the `edit` tool to append the new rows to the end of each file. Keep all existing rows intact:

- **`.github/uvs.csv`** — append `"MM/DD",{uniques}` for each new day
- **`.github/views.csv`** — append `"MM/DD",{count}` for each new day

Update both files with the same dates, in chronological order (earliest date first). Do not use Bash to edit the files.

## Step 5 — Commit the changes

`create_pull_request` publishes only committed changes. Run these Git commands exactly as shown, one command per Bash call. Do not add options such as `-c`, `-C`, or `--no-pager`, do not prefix them with `cd`, and do not chain them with `&&`, `||`, or `;`. The workflow already sets the Git identity, and other Git forms are blocked.

1. `git checkout -b traffic-data-MM-DD-to-MM-DD` (use the first and last new dates)
2. `git add .github/uvs.csv .github/views.csv`
3. `git commit -m "Add traffic data for MM/DD – MM/DD"`

Do not push and do not use `gh pr create`.

## Step 6 — Open a pull request

Call the `create_pull_request` safe output to open a pull request targeting the `main` branch.

The PR title should summarize the date range, e.g.:

> Add traffic data for week of MM/DD – MM/DD

The PR body should include:

1. The date range collected
2. Total views and unique visitors for the week
3. A short table or list showing the daily breakdown
