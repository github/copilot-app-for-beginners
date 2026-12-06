# Glossary

Quick reference for beginner terms used in this course.

## Agent Merge

An advanced finishing workflow. Select the merge-readiness button at the top of a pull request, such as **Ready to merge**, to open the **Merge pull request** panel with its **Agent merge** toggle. It can read the pull request, work on blockers, and merge when GitHub allows. Use it only after you understand the diff, tests, required reviews, and branch protection rules.

## Automation

A saved agent task that can run on demand, on a schedule, or in advanced cases from repository events. Automations should have a clear prompt, limited tools, and a review path.

## Autopilot

A session mode where the agent works with high autonomy. Use it for a well-defined, low-risk task after you understand the scope.

## Branch

A named line of work in git. A branch lets you make changes without changing the main line until you are ready to merge.

## Canvas

A shared, interactive board that opens in the right side panel of a session. You and the agent can both update it. You can install a canvas, for example from a plugin, or create one with `/create-canvas` and a description of what you want. In this course, you try a community canvas, then create a session board and a Feature Workbench.

## Chat

A lightweight GitHub Copilot app conversation for questions, brainstorming, or repository exploration. The sidebar lists your chats under **Chats**. A chat does not create a branch or worktree, which makes it safe for exploring before you change code.

## CI check

An automated check that runs on a pull request or branch. It may run tests, builds, linting, or security scans. CI stands for continuous integration.

## Cloud sandbox

A GitHub-hosted environment where an agent can work away from your local machine. Availability depends on plan, policy, repository settings, and permissions.

## Copilot Fusion

A model-control option that selects models and an execution workflow for each request, then returns one response. It is not a single model or a session mode. Its effort levels are **Standard**, **High**, and **Max**. See [Copilot Fusion in Chapter 01](./01-tour-the-app/README.md#copilot-fusion).

## Create from

The sidebar control next to a project name that starts a session from a branch, issue, or pull request. It appears when you point to the project in the sidebar.

## Custom agent

A specialized agent configuration for a role or workflow, such as review, documentation, or testing. Its profile defines instructions and available tools. In the GitHub Copilot app, choose one with `/agent`. The selected agent appears below the prompt box. [Chapter 04](./04-skills-custom-agents/README.md#custom-agents-define-a-role-and-its-tools) includes a small read-only example.

## Diff

A view of what changed between two versions of files. In this course, the diff is one of the main places where you inspect agent work before accepting it.

## Inner loop

The local development cycle on your machine: review, debug, test, and preview a change before it goes to GitHub.

## Interactive

A session mode where you and the agent work step by step. The agent waits for your input more often than in Autopilot.

## Issues

The sidebar view that lists the GitHub issues that involve you. Tabs such as **Assigned to me** and **Created by me** filter the list. Add a `repo:OWNER/REPOSITORY` term in **Query filter mode** to limit the list to one repository. Start a session from an issue, or select **New issue** to create one.

## Model

The AI system used for a response or session. Different models may vary in speed, cost, reasoning ability, and output style. Choose an individual model, or use [Copilot Fusion](#copilot-fusion) to select models and a workflow for the task.

## Model Context Protocol (MCP) server

A tool server that uses Model Context Protocol to connect Copilot to external tools and data. MCP servers are useful, but they can add permissions, credentials, and complexity. In the GitHub Copilot app, manage them from the **Customize** view in the sidebar.

## New

The app's landing view in the sidebar. Start a chat without a project, select a connected project for a project session, choose a mode and model, or start from a suggested prompt.

## Outer loop

The GitHub side of the same workflow: find work in the **Issues** and **Pull requests** views, start sessions from issues, open pull requests, and ask Copilot to address review comments and failing checks.

## Pick & Polish

A browser-preview feature in the GitHub Copilot app. Select **Pick & Polish**, choose a rendered page element, and the app attaches that element to the prompt as context for a focused UI change.

## Plan mode

A session mode where the agent proposes a plan first. You review and approve before it implements.

## Plugin

A packaged extension that can add capabilities to the GitHub Copilot app. Plugins may include custom agents, skills, hooks, MCP server configurations, or LSP server configurations. In the app, plugins can also package canvas extensions. Enable only what a workflow needs. Browse and install plugins from the **Customize** view in the sidebar.

## PR

Pull request. A GitHub request to review and merge changes from one branch into another.

## Project session

A session connected to a repository. Use it when the agent needs repository context, needs to change code, or must create an artifact such as a pull request. Project sessions use a new worktree by default.

## Prompt injection

A risk where untrusted text, such as an issue title or body, tries to steer the agent into unintended actions. Read-only tasks and least-privilege tool choices reduce the risk.

## Pull requests

The sidebar view that lists the GitHub pull requests that involve you. Tabs such as **Authored by me** and **Review requests** filter the list. Add a `repo:OWNER/REPOSITORY` term in **Query filter mode** to limit the list to one repository. Open a pull request to read its checks and comments, or start a session to work on it.

## Reasoning effort

A setting that controls how much thinking the model spends on a task. Higher effort can help complex work, but may be slower or more expensive.

## Review panel

The session side panel for diffs (**Changes**), **Terminal**, **Browser** preview, and other work surfaces. Open it in a session with **View** > **Toggle Panel**.

## Rubber duck

A built-in critic agent, invoked with `/rubber-duck`, that reviews a plan, diff, tests, or design and points out weaknesses before you accept the work.

## Session

A GitHub Copilot app workspace where an agent can plan, edit, run commands, inspect diffs, and report progress. Sessions may run in a new worktree, your current checkout, or a cloud sandbox.

## Skill

Reusable guidance that helps the agent handle a specific kind of task. In this course, repo-local skills are the beginner-friendly way to add focused expertise. In the GitHub Copilot app, find them under **Customize → Skills**.

## Worktree

A second working folder attached to the same git repository. In the GitHub Copilot app, a session worktree usually has its own branch so parallel work does not collide with your main checkout.
