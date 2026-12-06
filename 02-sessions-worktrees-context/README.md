![Chapter 02: Sessions, Worktrees, and Context](assets/chapter-header.svg)

> **What if every task had its own workspace, branch, context, and history?**

In Chapter 01 you saw the "shared working copy" problem: two agent tasks can blur together in one folder and branch. Sessions are where the GitHub Copilot app stops feeling like ordinary chat. A session can have its own branch, working folder, plan, diff, terminal output, browser preview, and GitHub context. In this chapter, you'll learn how worktrees keep work separated. Then you'll start a session from a practice branch, attach an issue as context, and use slash commands to review the session.

## Learning Objectives

By the end of this chapter, you'll be able to:

- Start a worktree-backed session from a branch and attach an issue as context
- Explain what a git worktree is and how it keeps each session's changes out of your `main` checkout
- Add relevant context to a session so Copilot can understand the task and its supporting information
- Use multiple ways to attach context: type `@` for files, `#` for issues, or drag and drop files from your computer
- Decide between working in your current checkout, an isolated worktree, or a cloud sandbox
- Use `/chronicle standup` and `/context` to review a session

> ⏱️ **Estimated Time**: ~30 minutes

## Prerequisites

Complete Chapters [00](../00-setup/README.md) and [01](../01-tour-the-app/README.md). At this point, you've connected the course repository and understand the difference between chats and project sessions.

## From the Studio: One Studio, Many Recording Booths

Imagine one song that three musicians (vocalist, guitar, drums) need to record at the same time. To get the best results, you wouldn't crowd them around a single microphone and hope it works out. You'd put each one in their own soundproof booth to lay down a different part individually or possibly in parallel (to get more of that "live" feel), then mix the takes together later. This approach allows each recorded track to be edited and modified separately.

![Recording studio booths analogy for worktrees and focused context](assets/recording-booths-worktrees.webp)

A worktree is like a separate recording booth. It's connected to the same repository (the same song), but it has its own folder and branch so parallel work doesn't collide.

## Core Concepts

### What Is a Git Worktree?

A **Git worktree** lets you create additional working directories for the same repository. Each worktree is usually checked out to a different branch (or commit).

This allows you to work on multiple tasks or branches simultaneously without stashing changes or constantly switching branches in a single folder.

### Why the GitHub Copilot app Uses Worktrees

| Without isolation | With a worktree-backed session |
|---|---|
| Multiple tasks can edit the same folder | Each task gets a separate folder |
| Easy to lose track of branch state | Session branch is visible in the app |
| Tests and diffs can mix together | Diffs stay tied to the session |
| Harder to compare work | Easier to inspect and approve |

![One repository with many safe worktrees](assets/one-repo-many-worktrees.webp)

Because each session has its own worktree, you can run several sessions in parallel without mixing their file changes: one session fixes a bug while another explores a different branch. For this chapter, work through one session at a time.

### Where a Session Runs

When you start a session with **+**, the environment selector below the prompt box controls *where* the work happens. **Computer** runs the session on your machine. To choose a worktree and branch, select the workspace control next to the repository name (callout 1) to open **Where to work**. The control shows the branch name and, when enabled, **Worktree**. Turn **New worktree** on (callout 2) for a separate folder, or off to use your current checkout. Use **Branch** to choose a branch. For a new worktree, it is the starting branch.

For the course exercises, make sure **New worktree** is on: point to the `copilot-app-for-beginners` project, select **+**, open **Where to work**, and turn on **New worktree** if it is off. A session that you start with **Create from** (more on that in a moment) always gets a new worktree.

![Where to work menu with callouts for the workspace control and the New worktree switch, which is on](assets/app-where-sessions-run.webp)

The choices trade off speed against isolation:

| Setting | What it means | Choose it when... |
|---|---|---|
| **New worktree** on | The session gets its own folder and branch | You want changes, branches, and diffs kept separate from your main checkout (the safe default this course uses) |
| **New worktree** off | The session works directly in your existing clone, with no separate folder | You want a quick, low-stakes look and don't mind the session touching your working folder |
| **Cloud** environment | The session runs in a cloud sandbox on GitHub's hosted infrastructure instead of your machine. | You want to offload the work or keep your local environment untouched |

> [!TIP]
> When in doubt, choose a new worktree. It keeps your `main` checkout clean while still running on your machine, which is why the rest of this course leans on worktree-backed sessions.

Worktrees separate **files and branches**. They do not separate everything on your machine. Dev servers, databases, and ports can still collide if two sessions use the same ones. When you run more than one app preview later, use different ports.

### Context Syntax

The GitHub Copilot app lets you add context and commands in the prompt box with a few special characters:

| Syntax | Use it for | Example |
|---|---|---|
| `@` | Files or folders | `@samples/book-app-web/src` |
| `#` | Issues or pull requests | `#12` |
| `/` | Slash commands | `/chronicle standup` |
| `&` | Other sessions, when the prompt box offers it | Type `&` and pick a session from the list |

> [!TIP]
> Provide the smallest amount of useful context. Less is often more.

### Attaching Files

In addition to typing `@` to reference files and folders, you can drag files from your computer and drop them directly onto a session or agent in the sidebar. This is useful when you have files ready to attach that aren't part of the repository. The dropped files are added to the session's context, and you can continue with your prompt.

You can also drop files onto the **New** item in the sidebar to start a new session with those files already attached.

### Slash Commands

Slash commands are shortcuts you type in the prompt box. They can open app utilities, invoke agent behaviors, inspect usage, or trigger installed skills. The safest way to discover what your app supports is to type `/` in the prompt box and read the palette. Commands can vary by app version, enabled plugins, installed skills, and organization policy.

For this chapter, you only need two commands:

| Command | What it's for | Use it when... |
|---|---|---|
| `/chronicle` | Opens session history features. `/chronicle standup` summarizes your work from the last day | You want a recap of your recent work |
| `/context` | Opens the usage popup showing token usage, context details, and AI credit spend | You want to see how much conversation and file text the session is holding |

<details>
<summary>Optional: Other slash commands you may see</summary>

| Command | Description |
|---|---|
| `/agent` | Select or switch the active agent for a session. It appears after you add a custom agent (Chapter 04). |
| `/collect-debug-logs` | Create a debug log archive for troubleshooting, or upload one as a secret gist. |
| `/create-canvas` | Create or change a canvas with the built-in canvas-authoring skill. Chapter 06 covers canvases. |
| `/new` | Start a fresh conversation, like `/clear`. |
| `/orchestrate` | Coordinate multi-session or multi-repo work by delegating to child sessions. |
| `/research` | Research a topic and produce a cited report. |
| `/review` | Review the changes in the current session. |
| `/rubber-duck` | Ask a critic agent to review your approach or implementation. The critic uses a different model from your session. |
| `/skills` | Manage skills. `/skills reload` reloads skills during a session. |
| `/usage` | Open usage and rate-limit details for your plan. |
| `/[skill-name]` | Invoke an installed skill directly, such as `/book-app-reviewer` in Chapter 04. The available commands depend on your installed skills. |

When in doubt, type `/` and use the in-app palette to discover what's available.

</details>

## Exercise: Start a Session from a Branch and Attach an Issue

An **empty state** is the message shown when no books match your filters. You'll start a session from a practice branch where that message has intentionally been made less helpful, then attach the corresponding GitHub issue as context. Your forked repository already has the branch and issue if you ran the setup script in [00 - Setup](../00-setup/README.md).

Perform these steps:

1. In the sidebar, point to the `copilot-app-for-beginners` project, then select the **Create from** icon that appears next to it.

   <img src="assets/app-create-from-icon.webp" alt="Create session from branch" width="800" />

1. Select the **Branches** tab, then select `practice-empty-state-copy`. The app starts a new session from that branch in a new worktree.

1. In the session prompt box, set the **Mode** to **Plan**.

1. Type `#3`, then select **Improve the empty state copy** from the issue picker to attach it to the prompt. If your seeded issue has a different number, type `#` and select it by title.

1. Add the following instruction after the attached issue, then send the prompt:

   ```text
   Investigate the issue and create a plan to address it.
   ```

   Copilot should analyze the issue and generate a plan that you can review before making any changes. Copilot may first ask a short question about the scope. If it does, select the recommended answer.

   When the plan is ready, it opens in the **Plan** tab and a **Review plan** box replaces the prompt box. You can approve and implement the plan in **Autopilot**, exit plan mode and write your own prompts, or suggest changes to the plan.

   ![Review plan box with the options Approve and implement this plan, Exit plan mode and I will prompt myself, and Suggest changes to the plan, next to the plan in the Plan tab](assets/app-plan-from-issue.webp)

1. Select **Exit plan mode and I will prompt myself**. If the **Review plan** box stays open, select **Continue**. Confirm that the session returns to **Interactive** before you send another prompt.

   Before making changes, run the Book App and observe its current behavior so you have a baseline for comparison.

1. Submit this prompt:

   ```text
   Run the Book App in samples/book-app-web and open the preview.
   ```

1. The preview opens in the built-in browser panel. In the search bar on the book app, search for `hobbit` and confirm that **The Hobbit** appears.

1. Replace the search with `zzzz-no-match` to display the empty state. Note its current heading and message so you can compare them with the updated version later.

   ![Book App preview in the browser tab with the search zzzz-no-match, 0 books shown, and the empty state No results, Try again](assets/app-book-app-empty-state-before.webp)

1. Ask the agent to implement the plan: `Implement the plan`

   As Copilot works, you'll see real-time updates in the plan checklist. The **Changes** tab shows the diff of the files being modified.

1. Select the **Changes** tab in the review panel or the **Changes** pill above the prompt box to inspect the diff.

1. Reload the browser tab and try the same search again. Confirm that the empty-state message suggests changing the search term, genre, or reading status.

## Exercise: Check the Session with Slash Commands

Use the two slash commands from [Slash Commands](#slash-commands) to review the session you just worked in.

1. In the prompt box for the session you have been using, submit the following slash command:

   ```text
   /chronicle standup
   ```

   **Expected Output:** Copilot should report your work from the last day. The report should include this session and the changes you made in it.

   ![Chronicle standup report that lists this session's empty-state copy work under Done](assets/app-chronicle-standup-output.webp)

1. Next, submit the following slash command to check the session's token, context, and AI credit details:

   ```text
   /context
   ```

   This opens the usage popup below the prompt box. You can also open it directly by selecting the AI credits icon below the prompt box. Select the **Context** bar to expand its breakdown.

   Context is the content the GitHub Copilot app is using for the current session. Checking it helps you know when a session is getting overloaded before you add more files, issues, or instructions.

   **Expected Output:** The GitHub Copilot app opens the usage popup and displays plan, session, token, and context information.

   ![Usage popup with Usage hidden, session AI credits, token totals, and the expanded Context breakdown](assets/app-context-information.webp)

   The image shows example usage totals. Your totals will differ.

   - **Plan** shows the percentage of your plan you have used. If **Streamer Mode** is on, this shows **Usage hidden** instead.
   - **Session** shows the AI credits used by the session.
   - **Tokens** shows how many tokens the session sent to the model (up arrow) and received from the model (down arrow).
   - Expanding **Context** shows how much of the context window is used by the system prompt, tools, and messages. The categories shown can differ with the model and the tools available in the session.
   - Select **View usage and plan...** to open your account's usage and billing details.

   > [!NOTE]
   > The session's working branch, base branch, **Remote control**, **Path**, **Project**, **Session name**, and **Session ID** are available by selecting the session name at the top of the Copilot app window.

> [!NOTE]
> This practice branch contains an intentional regression. You don't need to create a pull request or merge the fix into `main`, because `main` already contains the correct behavior. Ask Copilot to stop this session's development server before continuing.

---

## Troubleshooting

If a session folder, branch, or preview looks wrong, start with [appendices/git-worktrees.md](../appendices/git-worktrees.md) and the [Troubleshooting Reference](../appendices/troubleshooting-reference.md).

<details>
<summary>Session, worktree, and context problems</summary>

### I don't see the practice branches

Run the Chapter 00 setup script again, or follow [appendices/training-github-scenarios.md](../appendices/training-github-scenarios.md). Confirm you connected your fork, not the upstream course repo.

### The session edited the wrong folder

Open the session details and check the worktree path and branch name. Prefer a **new worktree** for course exercises.

### `/context` or `/chronicle` is missing

`/context` works only after the session has at least one sent prompt. In a new session, submit a prompt first, then try again.

Type `/` and use the in-app palette. The official list is in [Slash commands for the GitHub Copilot app](https://docs.github.com/en/copilot/reference/github-copilot-app-reference/slash-commands).

### Two previews collided

Worktrees isolate files and branches, not ports. Stop one Vite server or start the second on port `5174`.

</details>

---

## Key Takeaways

1. Sessions are focused agent workspaces with their own branch, diff, and history.
2. Worktrees keep session changes separate from your main checkout. A new worktree is the safe default.
3. Worktrees isolate files and branches, but not ports, databases, or background processes. Use different ports for parallel previews.
4. `@` attaches files and folders, `#` attaches issues and pull requests, and `/` runs commands such as `/chronicle` and `/context`.

---

## Assignment

![Assignment](../assets/assignment.webp)

Use the workflow from this chapter to add a light and dark theme to the Book App in an isolated worktree. The earlier exercise used `#` to attach an issue; this time, use `@` to attach the code the agent needs. Keep the work local. Chapter 03 covers the issue and pull request workflow.

1. In the sidebar, point to the `copilot-app-for-beginners` project and select **Create from**. On the **Branches** tab, select `main` to start a new worktree session.

1. Ask Copilot to run `samples/book-app-web` and open the preview.

1. Select the session name at the top of the window to open the session menu, and inspect the session details. Confirm that the working branch is separate from `main` and note the worktree path.

1. Inspect the app and confirm that it only supports a light theme.

1. Set the session to **Plan** mode. Type `@samples/book-app-web/src`, select the folder from the picker, and include the following request:

   ```text
   Plan a light and dark theme toggle for the Book App using the attached source folder.

   - The user can switch between light and dark themes.
   - The toggle has a clear, accessible label.
   - Text, controls, cards, and backgrounds remain readable in both themes.
   - Search, filters, and reading statistics keep their current behavior.

   Name the files you expect to change and the checks that will show the feature works. Keep the plan small. Do not change any files yet.
   ```

1. Review the plan and select **Exit plan mode and I will prompt myself**. If the **Review plan** box stays open, select **Continue**. Confirm that the mode is **Interactive**, then ask Copilot to implement the plan.

1. Inspect the diff and confirm that it only contains changes needed for the theme toggle. Reload the browser preview and verify that the toggle switches between readable light and dark themes. Try `hobbit` and `zzzz-no-match` in both themes to check the book cards and empty state.

1. Ask Copilot to run the relevant tests and build. Inspect the command output before treating the change as complete. Chapter 03 explains these validation steps in more detail.

1. Submit `/chronicle standup`. Compare the recap with the diff and checks you observed. It should distinguish completed work from anything still needing attention.

1. Ask Copilot to stop this session's development server. The theme feature remains in its worktree and isn't added to `main`. You don't need to create an issue or pull request for this assignment.

**Success Criteria:** You can identify the session's branch and worktree, explain which context you attached, and show the theme change and its validation evidence without changing `main`.

## What's Next

In the next chapter, you'll use isolated sessions for real development work. The inner loop covers review, debug, test, and browser preview. The outer loop covers issues, pull requests, review comments, and checks.

**[← Back to Chapter 01](../01-tour-the-app/README.md)** | **[Continue to Chapter 03 →](../03-development-workflows/README.md)**

---

## Source References

- [About the GitHub Copilot app][about-app]
- [Working with agent sessions][agent-sessions]
- [Slash commands for the GitHub Copilot app][slash-commands]
- [GitHub Copilot app repository][app-readme]
- [GitHub Copilot app generally available][changelog]
- [GitHub Copilot app product blog][app-blog]

[agent-sessions]: https://docs.github.com/en/copilot/how-tos/github-copilot-app/agent-sessions
[slash-commands]: https://docs.github.com/en/copilot/reference/github-copilot-app-reference/slash-commands
[about-app]: https://docs.github.com/en/copilot/concepts/agents/github-copilot-app
[app-readme]: https://github.com/github/app
[changelog]: https://github.blog/changelog/2026-06-17-github-copilot-app-generally-available/
[app-blog]: https://github.blog/news-insights/product-news/github-copilot-app-the-agent-native-desktop-experience/
