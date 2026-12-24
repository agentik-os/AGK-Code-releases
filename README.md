<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/readme/hero-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.webp">
  <img src="assets/readme/hero-light.webp" width="1620" alt="AGK Code: your coding agents, side by side in one app">
</picture>

# AGK Code

Ask your coding agent for a change, add a detail while it works and review the result beside the conversation. Your project stays on the machine you choose. AGK Code is for people who build software with coding agents on a Mac or a Windows PC.

**[Mac · Apple silicon](https://github.com/agentik-os/AGK-Code-releases/releases/download/v0.1.17/AGK-Code-0.1.17-mac-arm64.pkg)**　 **[Windows · x64](https://github.com/agentik-os/AGK-Code-releases/releases/download/v0.1.17/AGK-Code-0.1.17-win-x64.exe)**　 [What changed in 0.1.17](https://github.com/agentik-os/AGK-Code-releases/releases/tag/v0.1.17)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agk-code-dark.gif">
  <img src="assets/agk-code-light.gif" width="1088" alt="An example AGK Code conversation adds a keyboard shortcut, keeps the tab position and checks both platforms">
</picture>

_Sample project with simulated replies in the AGK Code interface._

## What you can do

- **[Direct sessions](#sessions-and-sidebar)**: give each task its own conversation, sort the list and see what needs you.
- **[Use the agent you prefer](#providers-and-models)**: run Codex, Claude Code, Cursor, Grok Build, OpenCode and others, with [several accounts](#accounts-pools-and-usage).
- **[Stay in control](#permissions-questions-and-private-values)**: choose what an agent may do and answer its questions in the conversation.
- **[Review and ship](#git-worktrees-and-diffs)**: read diffs, work in separate worktrees and handle [pull requests](#pull-requests) and [issues](#issues).
- **[Check the result](#built-in-browser)**: open the page, a [terminal](#terminal), a [file](#files-and-previews) or a [simulator](#simulators-and-devices) beside the chat.
- **[Repeat work](#automations-workflows-and-bots)**: run prompts on a schedule, from a webhook or as a workflow.
- **[Work from elsewhere](#remote-access-and-instances)**: reach your own computers from another device.
- **[Automate the app](#command-line)**: use the command line and the [tools for agents](#tools-for-agents-mcp).

## Install from a terminal

Choose one command. It downloads version **0.1.17**, checks its SHA-256 digest and starts the installer. Close any running copy of AGK Code first.

The Mac app is locally signed. The package lacks a Developer ID signature and Apple notarization. The Windows installer is unsigned. Your device may block installation. Follow your organization’s software policy.

### Mac · Terminal

```sh
p="$(mktemp -d)/AGK-Code.pkg" && curl -fsSL https://github.com/agentik-os/AGK-Code-releases/releases/download/v0.1.17/AGK-Code-0.1.17-mac-arm64.pkg -o "$p" && echo "a8fd517fbdefd77aaf6f0da4d85f8f2ef92914e65dbcec8270e59798e72d6380  $p" | shasum -a 256 -c - && /usr/sbin/installer -pkg "$p" -target CurrentUserHomeDirectory
```

Open **AGK Code** in your home Applications folder. When upgrading, keep the same profile and replace any older Dock shortcut.

### Windows · PowerShell

```powershell
$p = Join-Path $env:TEMP "AGK-Code-$([guid]::NewGuid()).exe"; Invoke-WebRequest -UseBasicParsing -ErrorAction Stop 'https://github.com/agentik-os/AGK-Code-releases/releases/download/v0.1.17/AGK-Code-0.1.17-win-x64.exe' -OutFile $p; if ((Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash -ne '4588f3130dbfa3e77d5ad932de70118db53b73e6c0c1780448f2b567692b302b') { throw 'Installer checksum mismatch' }; Start-Process -FilePath $p
```

Open **AGK Code** from the Start menu.

### Mac beta

The [Mac beta 0.1.19-beta.20261223.7](https://github.com/agentik-os/AGK-Code-releases/releases/tag/v0.1.19-beta.20261223.7.universal.1) runs on Apple silicon and Intel Macs. It is a preview. Its [disk image](https://github.com/agentik-os/AGK-Code-releases/releases/tag/v0.1.19-beta.20261223.7.dmg.1) is a separate download. Read the release notes before you install it.

## Start a session

Sign in with **Agentik OS**. If you already use AGK Code, choose the account with the same verified email address. You can also use Google. To join a team, use the address on your invitation.

1. Open a project folder you control.
2. Open **Settings → Providers** and connect a supported agent, such as Codex or Claude Code. Your provider’s terms and usage limits apply.
3. Ask a question about the project. When you request a change, review its diff and test results before you ship it.

## Every feature

842 features in 28 areas.

Lines without a `Mac beta` tag are in version 0.1.17. `Mac beta` marks what is only in the [Mac beta 0.1.19-beta.20261223.7](https://github.com/agentik-os/AGK-Code-releases/releases/tag/v0.1.19-beta.20261223.7.universal.1). `Behind a setting` means that it is off until you turn it on.

### Sessions and sidebar

<details>
<summary>Sessions and sidebar, 66 features</summary>

- **New session**: Start a separate conversation with an agent for each task, from the sidebar, the palette or a shortcut.
- **Pick a project first**: Choose the project when several are open, or start directly in the current one.
- **Session without a project**: Start in a scratch folder when the work belongs to no repository yet.
- **Turn into project**: Promote a scratch session's folder into a real project without moving the work.
- **Start in the background**: Send a new session and get a fresh draft at once, so you can line up the next task.
- **Send and open a new session**: Send a message and jump straight to a new draft.
- **Send and go to the next session**: Send a message and move to the next session in the list.
- **Same prompt on several models**: Select more than one model in a new session and get one session and worktree for each.
- **Default model**: Set the model new sessions start with, for everything or for one project.
- **New session defaults**: Choose where new sessions start and which permission mode they use.
- **Fresh start**: Close all sessions or projects at once, browse what was closed and bring the earlier layout back.
- **Open a new session on launch**: Begin with an empty draft each time the app opens.
- **Pinned section**: Pin sessions so they stay at the top of the sidebar.
- **Drag to reorder**: Move sessions by hand between Pinned, Active and Settled.
- **Settle a session**: Put finished work away while it stays searchable, and any new message brings it back.
- **Auto-settle inactive sessions**: Let sessions settle by themselves after a time without activity.
- **Days before auto-settle**: Choose how many quiet days pass before a session settles.
- **Auto-settle merged sessions**: Settle a session when its linked pull request is merged or closed.
- **Keep sessions with a pull request**: Leave sessions open while their pull request is still open.
- **Auto-settle rule per session**: Exempt a single session from automatic settling.
- **Close offer after work reaches main**: A session whose work is on the main branch offers to settle, archive, delete or stay open. `Mac beta`
- **Snooze**: Hide a session until a time you choose, and let it wake early when it needs you.
- **Custom snooze**: Pick an exact date and time or a duration.
- **Snooze options**: Edit the list of snooze choices in the menu.
- **Wake a session**: Bring a snoozed session back before its time.
- **Archive**: Take a session out of the sidebar and search without deleting it.
- **Archived sessions page**: Find, restore or delete what you archived.
- **Delete a session**: Remove a session with a confirmation that shows what goes with it.
- **Undo sidebar actions**: Take back an unpin, settle, snooze, archive or discarded draft within a few seconds.
- **Rename a session**: Give a session your own title.
- **Regenerate title**: Ask for a new title based on the conversation.
- **Session title instructions**: Describe how titles should be written.
- **Mark unread**: Flag a session to come back to it later.
- **New session on this branch**: Continue in the same worktree or branch with a clean conversation.
- **Select several sessions**: Move, archive or delete a group of sessions in one step. `Mac beta`
- **Move to project**: File an AGK Director conversation under the project it belongs to.
- **Next session that needs you**: Jump through sessions that wait for an answer or approval.
- **Previous and next session**: Step through the list from the keyboard.
- **Jump to a session by number**: Open one of the first nine sessions with a single chord in the desktop app.
- **Drafts**: Unsent new sessions stay in the list with their text, pictures and files until you send or discard them.
- **Working section**: Running sessions collapse into their own group and return when they finish or need you.
- **Group sessions by project**: Show the list as collapsible project groups.
- **Folders**: Create folders to sort sessions inside a project.
- **Tidy the list**: Close empty groups and put the list in order in one step.
- **AI organization**: Get suggested names, folders and clean-up for the list, and accept only what you want. `Mac beta`
- **Settle, archive or delete all in a project**: Clean up a whole project from its menu.
- **Expand and collapse all**: Open or close every project group together.
- **Filter the sidebar**: Show one project or one instance at a time.
- **Session preview on hover**: Hover a row to see status, branch, host and other facts without opening it. `Mac beta`
- **Session details card**: See branch, checks, servers, usage and linked items beside the conversation.
- **Choose the session details**: Show or hide each row of the details card.
- **All instances overview**: See one card per computer with what runs there, what waits and what needs you.
- **End-time estimates**: See when checks, queued jobs or usage limits should finish, only when it can be measured.
- **Answer from an instance card**: Answer a session's question without opening the session when the card shows all of it. `Mac beta`
- **Sessions of other apps**: Read Claude Code, Codex, terminal and T3 Code conversations in their own sidebar sections. `Mac beta`
- **Continue another app's session**: Send a message to carry on a conversation that began in another app. `Mac beta`
- **Copy session reference**: Copy the pull request link or a session link that pastes as a chip.
- **Copy path, branch or ID**: Take the folder, branch name or session ID from the session menu.
- **Session links**: Open a session from a link on another device that has access.
- **Resize or hide the sidebar**: Drag the edge, or press a shortcut to hide it.
- **Sidebar shortcuts row**: Reach pull requests, issues, workflows, bots and usage from the sidebar.
- **Snooze until limits reset**: Hide sessions that hit a usage limit until the provider allows work again. `Behind a setting`
- **Resume after usage limits**: Let paused sessions continue by themselves once the limit resets. `Behind a setting`
- **Continue sessions after restarts**: Pick up interrupted sessions after an update, crash or reboot.
- **Keep sessions running with the window closed**: Move work into a background service so closing the app does not stop it. `Desktop app`
- **Recent sessions in the palette**: Reopen or clear recent sessions from the command palette.

</details>

### Writing and sending messages

<details>
<summary>Writing and sending messages, 53 features</summary>

- **Rich text composer**: Markdown is styled while you type and the agent still receives your exact text.
- **Attach files**: Add images, videos and other files by picking, pasting or dragging.
- **Photo conversion**: HEIC photos and oversized pictures are converted before they are sent.
- **Large pastes become a file**: Very long pasted text turns into an attachment and keeps the prompt readable.
- **Slash commands**: Type / to run app commands and the commands of the current provider.
- **`/model`**: Change the model for this session.
- **`/side` and `/btw`**: Ask a side question without adding it to the main conversation.
- **`/clear`**: Start a fresh agent session while the earlier messages stay visible.
- **`/compact`**: Shorten the context when the provider supports it.
- **`/goal`**: Give the agent a goal it keeps working toward across turns. `Codex, Claude and OpenCode`
- **`/usage-limits`**: See the current model's limits without running the agent.
- **`/feedback`**: Prepare feedback about the current session for the provider.
- **`/spec`**: Agree on what done means before the agent builds. `Mac beta, behind a setting`
- **`/spec-check`**: Compare the result with the agreed spec or your request. `Mac beta, behind a setting`
- **Skills menu**: Type $ to pick a skill from the current provider.
- **Mention files**: Type @ to point the agent at files and folders of the project.
- **Mention sessions**: Type @ or drag a session onto the composer so the agent can read it.
- **Mention models**: Name a model with @ to tell the agent which one to delegate to.
- **Mention pull requests**: Type # to add a pull request by number or title.
- **Context chips**: Files, terminal output, comments and annotations sit in the message as chips you can open.
- **Attached file preview**: Open any file chip before or after sending.
- **Send shortcut**: Choose whether Enter sends or adds a line.
- **Follow-up behavior**: Choose whether a message during a turn steers the agent or waits in the queue.
- **Send the other way once**: Use the opposite follow-up choice for one message.
- **Message queue**: See, edit, send now or remove messages that wait for the next turn.
- **Compact before sending**: Shorten a long history first, then send your message.
- **Reply to an answer**: Send your next message as a reply to one earlier response.
- **Send the first queued message now**: Push the oldest waiting message into the running turn.
- **Edit the last queued message**: Bring the most recent waiting message back into the composer.
- **Review and resume**: Ask the agent to check its open steps against your original brief before it goes on.
- **Resume**: Continue a stopped session and its paused queue.
- **Recall sent prompts**: Press the up arrow in an empty composer to reuse earlier prompts.
- **Prompt stash**: Put a draft with its files aside and bring it back later.
- **Suggest next prompt**: Get a likely next message that you can accept with Tab. `Behind a setting`
- **Prompt Challenger**: Have a prompt checked for unclear points before it reaches the agent. `Behind a setting`
- **Quote part of an answer**: Select text in a reply and cite it with your own comment.
- **Edit from here**: Go back to an earlier message and change it.
- **Rewind files too**: Return workspace files to the state before that message when it is safe.
- **Copy prompt link**: Share a link that opens AGK Code with the prompt filled in and unsent.
- **Prompt link with repository and model**: Include the project and model in the link.
- **Hidden character warning**: Prompt links with invisible characters are cleaned and you are told.
- **Model picker**: Search, choose and mark favourite models of every connected account.
- **Provider switch in the picker**: Move between providers from the keyboard.
- **Effort picker**: Set how much the model reasons.
- **Permission picker**: Change the permission mode for the session.
- **Host picker**: Choose the computer a new session runs on.
- **Workspace picker**: Choose the current folder or a new worktree.
- **Branch picker**: Choose the branch a session works from.
- **Use the previous worktree**: Start the next session in the last worktree.
- **Keep composer context visible**: Leave branch and workspace controls visible in open sessions.
- **Fast mode**: Switch to a provider's faster service tier when it has one.
- **Change provider mid-session**: Hand the conversation to another provider with a selection of its history.
- **Live drafts between windows**: A draft you edit in one window appears in the other windows of the same session. `Mac beta`

</details>

### Conversation and results

<details>
<summary>Conversation and results, 38 features</summary>

- **Live activity**: Follow commands, edits, searches and plans while the agent works.
- **Tool calls in chat**: Show all steps, hide the successful ones, hide all or use the calm view.
- **Response streaming**: Show replies after the turn or paragraph by paragraph.
- **Find in session**: Search all messages and plans of the open session.
- **Plan card**: Read, copy, download or save a proposed plan and start building from it.
- **Task list**: See the agent's current steps and what is left.
- **Changed files per turn**: Each turn lists the files it changed and opens their diff.
- **Designed pages in replies**: Agents can answer with an interactive page that has tables, tabs and charts.
- **Automatic artifact branding**: Longer replies open with a page in the app's own style.
- **HTML preview width**: Set how wide pages appear in the conversation.
- **Interactive MCP apps**: Use small apps that a connected tool shows inside the conversation.
- **Code blocks**: Copy, wrap and read code with syntax colours.
- **Mermaid diagrams**: Diagrams in replies are drawn, not shown as text.
- **Math**: Formulas in messages and Markdown files are rendered. `Behind a setting`
- **Copy or export tables**: Take a table from a reply as text for another app.
- **Images and videos in messages**: Open, save or copy media an agent shows.
- **Side chats**: Ask a separate question with the same context while the main work continues.
- **Add side chat to the main one**: Bring the side answer back into the main conversation.
- **Fork a session**: Start another conversation from the same history.
- **Open sessions side by side**: View a subagent, side chat or other session in the right panel.
- **Fresh context notice**: The composer says when your next message starts with a clean agent session.
- **Work handed back**: An agent can return work with a reason, what it did and what it left alone. `Mac beta`
- **Stop with a reason**: Stop at once, then tell the agent why for its next turn. `Mac beta`
- **Thank an agent**: Send thanks and tell agents how their work turned out. `Mac beta`
- **Agent ideas**: An agent may suggest one thing it would like to look into, and you decide. `Mac beta`
- **Restart agent session**: Reload skills, tools and settings without losing the conversation.
- **Move a session to another computer**: Continue the work on a linked instance or in another worktree.
- **Guest links**: Let someone read one session and propose messages without an account. `Behind a setting`
- **Guest message requests**: Accept or decline each message a guest proposes. `Behind a setting`
- **Linked items**: Keep the pull requests and issues of a session in one list.
- **Running servers list**: See local servers a session started, open them in the browser or stop them. `macOS and Linux`
- **Context window meter**: See how much of the model's context is used.
- **Token use by session**: See which subagents, side chats and forks used the most. `Mac beta`
- **Background commands**: Follow and stop commands that continue after a reply.
- **Pictures an agent looked at**: See the pictures the agent used below its answer.
- **Limit notice with choices**: When a provider limit stops work, resume, snooze or pick another account from the notice.
- **Fix with an agent**: Start an agent on a crashed page or a failed session from the error itself. `Mac beta`
- **Prompts for one-click answers**: Answer an agent's choice with a button. `Mac beta`

</details>

### Permissions, questions and private values

- **Supervised**: The agent asks before commands and file changes.
- **Auto-accept edits**: File edits go through and other actions may still ask.
- **Auto**: The provider reviews routine actions and asks you about risky ones.
- **Full access**: The agent works without approval prompts.
- **Plan-only tasks**: Let a scheduled task study and plan without changing files.
- **Default permissions**: Save the mode Claude Code and Codex start with.
- **Approve once or for the session**: Decide per request, or allow the same kind for the rest of the session.
- **Deny and stop**: Refuse a request and end the turn.
- **Folder permission cards**: A permission request shows the whole folder it asks for. `Mac beta`
- **Subagent requests in the main session**: Approve what a subagent asks without leaving the parent.
- **Questions with choices**: Answer an agent's questions with buttons or your own text.
- **Files in answers**: Attach files or pictures to an answer.
- **Private values**: Give an agent a key or password in a separate field that never enters the chat.
- **Saved secrets**: Keep private values on the device and reuse them after your approval. `Mac beta, desktop app`
- **Password managers**: Read secrets from 1Password through its app, a service account or a Connect server.
- **Add a password manager**: Set up a new source for secrets.
- **Git hook approval**: The app asks before a push runs local hooks when the session has less than full access.
- **Ask before destructive actions**: Make AGK Director check with you before it deletes or overwrites. `Behind a setting`
- **Prompt before private folders**: On a Mac, agents see the system's own permission questions through AGK Code. `Mac only`
- **Broadcast mode**: Cover addresses, keys, codes and machine names while you share the screen. `Mac beta`

### Agents, subagents and AGK Director

- **Subagents**: Agents split work into child sessions that you can open and follow.
- **Agents panel**: See each subagent's status and timeline from the parent session.
- **Subagents on another model**: Delegate to a different provider, model or worktree.
- **Subagents on another computer**: Send a task to a linked machine and get the result back.
- **Stop a subagent**: End one agent or a whole workflow of agents.
- **Subagent plan**: The agent can plan which tasks fit within the team size you asked for. `Mac beta`
- **Subagents at once**: Limit how many delegated tasks run on a machine. `Mac beta`
- **Wait for other sessions**: A session can pause until others finish, then continue by itself. `Mac beta`
- **Start a waiting session now**: Skip the wait or cancel it. `Mac beta`
- **Check finished work**: A second agent opens the changed app and tries it like a person. `Mac beta, behind a setting`
- **AGK Spec Intelligence**: An optional skill that agrees on goals and checks the result against them. `Mac beta, behind a setting`
- **Build with affectUI**: Let agents use a pinned set of free React components for agent interfaces. `Mac beta, behind a setting`
- **AGK Director**: A standing conversation that can start, read and organize your other sessions. `Mac beta`
- **Director conversations in projects**: A Director conversation about one project also appears there.
- **Director across apps**: The Director can list, read and continue agent sessions outside the app.
- **Agent templates**: Save an agent's role, model and instructions and reuse it.
- **Built-in agent templates**: Start from a quality tester or a computer use agent.
- **Monitor**: A conversation that follows your running sessions and reports what needs a decision. `Mac beta`
- **Monitor decisions**: Read the situation, the options and a recommendation, then send the answer to the session. `Mac beta`
- **Monitor project choice**: Decide which projects the monitor may read. `Mac beta`
- **Needs you marker**: A dot shows when a session waits for you. `Mac beta`
- **Project notes**: People and agents keep short facts, decisions and lessons that new sessions can read. `Mac beta`
- **Search, pin and restore notes**: Manage notes in the project settings and restore a removed one. `Mac beta`
- **Note proposals**: Choose whether agents save notes directly or ask first. `Mac beta`
- **AGK Accord for agents**: Agents may ask, disagree or hand work back with a reason. `Mac beta`

### Providers and models

<details>
<summary>Providers and models, 32 features</summary>

- **Codex**: Run OpenAI Codex with a ChatGPT sign-in or your Codex CLI.
- **Claude Code**: Run Claude Code with your subscription or key.
- **Cursor**: Run the Cursor CLI.
- **Grok Build**: Run xAI's coding CLI.
- **OpenCode**: Run OpenCode 1 or 2, locally or from an external server.
- **Antigravity**: Install and run Google's agent from the app and sign in with Google.
- **Kiro**: Run the Kiro CLI.
- **Pi**: Run Pi with its own models, extensions and session history.
- **Muse Code**: Run Meta's coding CLI.
- **fx**: Run fx with its own backends and skills.
- **ACP Registry**: Add GitHub Copilot and other agents that speak the Agent Client Protocol.
- **Account details**: Set an account's paths, home folder, models and other options.
- **Provider detection**: See which agents are installed, signed in, outdated or missing.
- **Install and sign in from the app**: Finish an agent's setup in a terminal inside Settings.
- **Sign in on another device**: Copy the sign-in link or code when the agent runs on a remote machine.
- **Update an agent**: Install a newer agent version from its card or copy the command.
- **Several accounts per provider**: Add separate instances for work, private use or an API key.
- **Account colour**: Give each account a colour so sessions are easy to tell apart.
- **Binary path**: Point AGK Code at a specific agent binary.
- **Launch arguments**: Pass extra flags to an agent when it starts.
- **Environment variables per account**: Set keys, base addresses and other values, and mark them as sensitive.
- **Custom endpoint**: Connect a compatible service by its address and key.
- **Custom models**: Add a model the provider does not list.
- **Favourite and hidden models**: Choose which models appear in the picker and in what order.
- **Provider per project**: Turn an agent on or off for one project.
- **Compact idle sessions**: Shorten idle Claude conversations to save context. `Behind a setting`
- **Health check interval**: Choose how often provider status is checked.
- **Keep agents and models up to date**: Install new agent versions and read new model lists by itself.
- **Text generators**: Use OpenAI, Anthropic, OpenRouter or a compatible service for titles, commits and other short text.
- **Text generation model**: Choose the model that writes titles and similar text.
- **Provider slash commands and skills**: Commands and skills of each agent appear in the composer.
- **Check for limited support**: The app says when a version of an agent is only partly supported.

</details>

### Accounts, pools and usage

<details>
<summary>Accounts, pools and usage, 27 features</summary>

- **Accounts screen**: See every signed-in account with its plan, limits and state.
- **Add an account**: Sign in by link, code or private window.
- **Import accounts found on the Mac**: Use Claude Code and Codex sign-ins that already exist. `Mac only`
- **Reconnect an account**: Sign in again when a session expires.
- **Remove an account**: Remove an account while its sessions keep their history.
- **Account pools**: Group accounts that may take over from each other.
- **Automatic switching**: Move the next message to another account when one reaches its limit.
- **Observe mode**: See what automatic switching would do before you turn it on.
- **Switching threshold**: Choose how full an account may get before another is used.
- **Account order**: Set which account is tried first.
- **Reserve account**: Keep one account for when the others are used up.
- **Test a pick**: See which account the rules would choose now and why.
- **Decision log**: Read when and why the app changed account.
- **Account history**: Look back at an account's use and limit events.
- **Paid fallback budget**: Allow paid use up to a limit you set, or not at all. `Behind a setting`
- **No paid extra usage**: AGK Code stops instead of continuing a Claude account on paid extra usage. `Mac beta`
- **Held message notice**: See why a message waits and choose the next step.
- **Main provider**: Choose which provider comes first when several can do the work.
- **Usage page**: See cost, tokens, requests and cache use across connected machines.
- **Period views**: Switch between 24 hours, 7, 30 and 90 days.
- **Usage by project and session**: See which sessions of a project used the most tokens. `Mac beta`
- **Limits view**: Compare the remaining allowance of all accounts.
- **Reset credits**: Use a saved limit reset from Codex or Claude when one is available.
- **Model prices**: Set prices for unlisted models or map one model to another.
- **Export usage as CSV**: Save usage data for a spreadsheet.
- **Usage providers**: Add a CLIProxyAPI hub or your own HTTP source for limits.
- **Usage in the status bar**: Keep the current limits visible at the bottom of the window. `Mac beta`

</details>

### Git, worktrees and diffs

<details>
<summary>Git, worktrees and diffs, 45 features</summary>

- **New worktree per session**: Give each task its own branch and folder.
- **Commit**: Commit changes with a written or generated message.
- **Push**: Push the branch from the session.
- **Commit, push and open a pull request**: Run the whole path from one button.
- **Pull**: Bring the remote branch into the checkout.
- **Switch or create a branch**: Search branches and check one out.
- **Initialize Git**: Turn a plain folder into a repository.
- **Publish repository**: Create the remote on your git host and push the first commits.
- **Source control page**: See which git services are found and signed in.
- **GitHub**: Use a saved token, an environment token or the GitHub CLI, including Enterprise.
- **GitLab**: Use projects and merge requests from GitLab.
- **Forgejo and Gitea**: Use your own Forgejo or Gitea server.
- **Bitbucket**: Use Bitbucket repositories and pull requests.
- **Azure DevOps**: Use Azure repositories, pull requests and work items.
- **GitCafe**: Use GitCafe repositories and stacks.
- **Cursor Origin**: Use private Origin repositories.
- **Diff panel**: Review changes beside the conversation.
- **Diff sources**: Compare a turn, uncommitted work, the whole branch or single commits.
- **Unified or split diff**: Choose the diff layout.
- **Hide whitespace changes**: Leave out lines that only changed in spacing.
- **Diff colours**: Use red and green or blue and orange.
- **Default file state in diffs**: Open files folded or unfolded.
- **Find in diffs**: Search every loaded file of a diff.
- **Comment on diff lines**: Select lines and send your remark to the agent.
- **Turn checkpoints**: AGK Code records file states per turn so diffs and rewinds are exact.
- **Open panels automatically**: Show the diff or plan when an agent produces one.
- **Branch update notice**: See how many commits your branch or base is missing and who wrote them. `Mac beta`
- **Ask the agent to update**: Let the agent bring in new commits and resolve conflicts. `Mac beta`
- **Keep projects up to date**: Fast-forward open checkouts when nothing is in the way. `Behind a setting`
- **Git fetch interval**: Choose how often the app looks for remote changes.
- **Start from remote**: Base new worktrees on the newest remote branch.
- **Worktree branch naming**: Use a fixed prefix, a generated one or your own rules.
- **Submodules in worktrees**: Check out all, only the top level or none.
- **Worktree location**: Store worktrees in a folder or on a disk you choose.
- **Fast worktree checkout**: Clone new worktrees almost at once with copy on write. `Mac only, beta, behind a setting`
- **Worktree cleanup**: Remove worktrees after a merge, a deletion or a quiet period.
- **Keep worktrees with local changes**: Protect worktrees that still hold files of yours.
- **Shared worktree dependencies**: Let worktrees share installed packages to save disk space.
- **Sparse checkout**: Check out only part of a large repository.
- **Custom worktree layout**: Use your own create and remove scripts after you approve them.
- **Several repositories in one project**: Read, edit, commit and open pull requests across repositories.
- **Clone into folders by git service**: Sort clones by host and owner. `Behind a setting`
- **Commit and pull request writing**: Follow the repository's style or your own instructions.
- **Source control writer model**: Choose the model that writes commit and pull request text.
- **Hand off between checkout and worktree**: Move a session's work from one to the other.

</details>

### Pull requests

<details>
<summary>Pull requests, 33 features</summary>

- **Pull requests page**: Browse, filter and search pull requests of your projects.
- **Saved views**: Keep a filter and sort order for later.
- **Pull request details**: Read the description, discussion, commits, checks and files in one place.
- **Edit title and description**: Change a pull request without leaving the app.
- **Comment and reply**: Take part in the discussion and in line threads.
- **Line review**: Draft line comments and submit them together.
- **Approve or request changes**: Send a review decision.
- **Resolve review threads**: Close a line discussion when it is handled.
- **Reactions**: React to comments.
- **Viewed files**: Check off files and see which changed since.
- **Load new commits**: Refresh a review when someone pushed.
- **Request reviewers**: Add people or teams to a review.
- **Labels**: Add and remove labels.
- **Checks**: See the state of every check and open its page.
- **Merge**: Merge with the method you choose.
- **Auto-merge**: Merge when the checks pass on hosts that support it.
- **Close, reopen or convert to draft**: Change the state of a pull request.
- **Revert**: Open a pull request that undoes a merged one. `GitHub`
- **Approve workflow runs**: Allow checks on a contributor's fork. `GitHub`
- **Stacked pull requests**: See the layers, merge up to one or rebase the stack. `GitHub and GitCafe`
- **Close several at once**: Drag over the list to close a group. `GitHub`
- **Remove agent credits**: Leave agent co-author lines out of merge messages. `Behind a setting`
- **Follow pull request templates**: Fill in the repository's template when an agent writes the text.
- **Open pull requests in AGK Code**: Choose whether links open in the app or the browser.
- **Copy pull request number**: Copy it from the current session.
- **Link to a session**: Tie one or more pull requests to the work.
- **Watch a pull request**: Wake the agent for failed checks, new comments or conflicts.
- **Work on a pull request**: Start a session on its branch in a worktree.
- **Fix with an agent from a pull request**: Send a failed check or conflict to an agent.
- **Review guides**: Get an ordered reading tour of a large change. `Beta, behind a setting`
- **Review guide model**: Choose the model that writes guides. `Beta, behind a setting`
- **Review guide instructions**: Say what guides should stress. `Beta, behind a setting`
- **Pull request sharing**: Let a trusted instance read or act through another one's sign-in. `Behind a setting`

</details>

### Issues

- **Issues page**: Browse, search and filter issues from your git services and Linear.
- **Saved issue views**: Keep the filters you use often.
- **Edit and comment on issues**: Change the text, answer or change the state.
- **Linear**: Connect one or more Linear accounts and choose teams per project.
- **Link an issue to a session**: Keep the task and the work together.
- **Open in Linear**: Go from a linked issue to the same issue in Linear. `Mac beta`

### Projects

- **Add project**: Open a local folder as a project.
- **New project**: Create a repository with a first commit, and optionally on GitHub.
- **Clone a repository**: Pick one from a git service or paste an address, and draft your prompt while it clones.
- **Import projects**: Bring in projects known to Claude Code, Codex or the earlier app.
- **Open a Windows Linux folder**: Add a project from inside WSL. `Windows only`
- **Start folder for new projects**: Choose where the folder browser opens.
- **Project overview**: Manage name, checkouts, access and settings in one page.
- **Project defaults and overrides**: Change a setting for one project and see where a value comes from.
- **Project icon**: Use an image, symbol, letters or an emoji.
- **Pin a project**: Keep it first in the lists.
- **Archive a project**: Hide it from pickers and keep its sessions.
- **Remove a project**: Take it out of AGK Code while its files stay on disk.
- **Project actions**: Save commands such as test, build or preview as buttons.
- **Action on worktree creation**: Run a setup command for each new worktree.
- **Action when a session settles**: Run a clean-up command at the end.
- **Action shortcuts**: Give a project command its own key.
- **Import package scripts**: Turn scripts of the project into actions.
- **Project file agk.json**: Store shared project settings in the repository, and keep reading an existing t3.json.
- **Grouping of checkouts**: Show copies of one repository as one project or apart.
- **Show in Finder or file manager**: Open the project folder.
- **Reveal in an editor**: Open the project in the editor you prefer.
- **Move a project to a team**: Share a project or copy it to a team without its private history. `Mac beta`

### Files and previews

- **File browser**: Browse project files in the right panel.
- **Open a file by name**: Search file names from anywhere.
- **Search file contents**: Find text across the project.
- **Edit and save files**: Change a file in the app.
- **Copy file paths**: Copy the relative or full path.
- **Add file or lines to chat**: Send a selection to the composer with a comment.
- **Markdown preview**: Switch between rendered text and source.
- **HTML preview**: Open a page in a safe frame.
- **PDF preview**: Read, zoom and search a PDF.
- **Spreadsheet preview**: Open Excel, OpenDocument, CSV and TSV files as tables.
- **Word and presentation preview**: Read Word, PowerPoint, OpenDocument, RTF and EPUB files.
- **Notebook preview**: Read Jupyter notebooks with their outputs.
- **Database preview**: Look into SQLite tables.
- **Image preview**: Open common formats, including HEIC and TIFF.
- **Audio and video preview**: Play media files.
- **Font preview**: See a font file's characters.
- **Archive preview**: Look inside ZIP and TAR files.
- **Large text files**: Read long logs in pages.
- **Open in an editor**: Send a file or project to Cursor, VS Code, Zed, a JetBrains editor and others.
- **Files outside the project**: Open an agent's link to another file for reading.

### Terminal

- **Terminal drawer**: Open a real shell below the conversation in the session's folder.
- **Several terminals**: Create terminals and step between them.
- **Split terminals**: Put shells side by side or one above another.
- **Terminal in the right panel**: Keep a shell in a tab beside the chat.
- **Kept scrollback**: Reconnect and still see earlier output.
- **Add terminal output to chat**: Select lines and send them to the agent.
- **Terminal menu**: Copy, paste, select all and clear with the right button.
- **Links in terminals**: Open web links in the app browser or the system browser.
- **Close confirmation**: Get asked before a terminal with a running command closes.
- **Choose the shell**: Set another shell with an environment variable.
- **Variables for scripts**: Terminals receive the project, worktree and session paths.
- **Terminal font**: Choose the terminal's font and size.

### Built-in browser

- **Browser tabs beside the chat**: Open your local site or any page in the right panel.
- **Address bar and history**: Go to an address, back, forward or reload.
- **Page zoom**: Zoom a page without changing the app.
- **Find on page**: Search inside the open page. `Desktop app`
- **Element picker**: Point at part of a page and send its details to the agent.
- **Page annotations**: Draw, mark a region and add comments.
- **Screenshot of a page**: Capture the page for the conversation.
- **Record a page**: Make a video of a flow.
- **Show key presses in recordings**: Display the keys that are used.
- **Show mouse presses in recordings**: Mark clicks in the video.
- **Device sizes**: Test phone, tablet or free sizes and rotate them.
- **Default zoom**: Set the zoom for new tabs.
- **Light and dark page mode**: Test a page's appearance without changing the system.
- **Browser profiles**: Keep separate cookies and storage.
- **Default browser profile**: Choose the profile new tabs use.
- **Import browser sign-ins**: Copy cookies from Chrome, Safari, Firefox, Zen or Helium. `Desktop app`
- **Search engine**: Use DuckDuckGo, Google, Bing, Brave, Kagi, Ecosia or your own.
- **Agent browser access**: Let agents open, read and use pages.
- **Take control**: Pause the agent and use its page yourself.
- **Floating preview**: Show an agent's page over the chat.
- **Remote browser tabs**: See pages that run on another computer.
- **Port forwards**: Open a port of a remote machine locally.
- **Use as default browser**: Open web links from your Mac in AGK Code. `Mac only`
- **Developer tools for a page**: Inspect the page in a tab. `Desktop app`
- **Downloads**: Save files from a page.

### Simulators and devices

- **iOS Simulators**: See and use a simulator beside the chat. `Host with macOS and Xcode`
- **Android emulators**: Start, see and use an emulator.
- **Physical Android devices**: Use a phone by USB or wireless debugging.
- **Use devices**: Turn device streaming and its helpers on or off. `Behind a setting`
- **Agents can use devices**: Let agents open, tap, type and take pictures. `Behind a setting`
- **Device toolbar**: Rotate the device, use its system buttons and take pictures.
- **3D device view**: Turn a rendered model and fold a foldable phone.
- **Device tools**: Change text size, dark mode, location, permissions and accessibility checks.
- **Float a device over chat**: Keep the phone in view while you write.
- **Devices on another computer**: Use simulators on a machine you reach by SSH.
- **Expo Simulators**: Use simulators from an Expo account.
- **Simlock device servers**: Lease a device from a shared pool. `Alpha, behind a setting`

### Computer use

- **Let agents use Mac apps**: Agents read windows, press buttons and fill in fields in the background. `Mac beta`
- **Agent's screen**: Watch what the agent sees in a panel. `Mac beta`
- **Take control of the app**: Stop the agent and use the app yourself, then give it back. `Mac beta`
- **Bring an app forward**: Allow agents to put an app in front when it cannot work behind. `Mac beta, behind a setting`
- **Protected apps**: Password managers, permission prompts, System Settings and AGK Code stay closed to agents. `Mac beta`
- **Agent desk**: Use a separate macOS desktop in a virtual machine when the host has one. `Mac beta`

### Voice, video and captures

<details>
<summary>Voice, video and captures, 32 features</summary>

- **Dictate messages**: Speak into the composer and correct the text before sending.
- **Dictate comments**: Speak comments on quoted answers and page notes.
- **Transcription place**: Choose this Mac, a connected machine or a cloud service.
- **Apple Speech**: Transcribe on the Mac without sending audio away. `Mac only, macOS 26 or later`
- **OpenAI transcription**: Use OpenAI with your own key.
- **Grok Voice Transcribe**: Use xAI with your own key.
- **OpenRouter transcription**: Pick a speech model from its live list.
- **Local transcription models**: Download a model and run it on your own machine.
- **Models from other apps**: Use speech models already on the disk without copying them.
- **Parakeet on Apple silicon**: Run Parakeet models on the Neural Engine. `Mac only`
- **Transcription hardware**: Choose graphics chip or processor and when to unload the model.
- **Live transcription**: See words while you speak.
- **Dictation shortcut**: Hold, tap or let the app decide.
- **Transcription language**: Choose a language, detect it or translate to English.
- **Personal dictionary**: Teach names and terms.
- **Project dictionary**: Keep terms with one project.
- **Clean up transcripts**: Fix punctuation, numbers and spoken corrections. `Behind a setting`
- **Cleanup model**: Choose the model that cleans transcripts.
- **Correction cue**: Choose the words that mark a spoken correction.
- **Silence filtering**: Skip silent parts before transcription.
- **Remove filler words**: Leave out hesitation sounds.
- **Microphone order**: Rank microphones and use the first one connected.
- **Test microphone**: Record and hear a short local sample.
- **Test transcription**: Try the chosen model.
- **Video prompt**: Record a screen or app while you talk and attach it. `Mac beta, desktop app`
- **Video for agents**: Agents receive the spoken text and can look at frames of a recording.
- **SnapShots**: Capture a window with its text and attach it from anywhere. `Desktop app, behind a setting`
- **Include app text**: Add readable text and controls of the captured window. `Desktop app`
- **Capture shortcut**: Choose the keys for a capture. `Desktop app`
- **Capture sound**: Choose a sound or none. `Desktop app`
- **Capture flash**: Turn the flash on or off. `Desktop app`
- **Capture animations**: Turn the capture movement on or off. `Desktop app`

</details>

### Automations, workflows and bots

<details>
<summary>Automations, workflows and bots, 29 features</summary>

- **Scheduled tasks**: Run a prompt on a time plan.
- **Schedule choices**: Run once, every few minutes or hours, daily, on weekdays or on chosen days.
- **Destination of a task**: Start a new session each time or continue one.
- **Run, pause and edit tasks**: Control each task from the list.
- **Webhook tasks**: Start a task from another service.
- **Webhook signatures**: Accept only requests signed with your secret.
- **Webhook filters**: Start only when the request matches your rules.
- **Webhook values in prompts**: Insert parts of the request as marked, untrusted text.
- **Duplicate and burst control**: Ignore repeats and combine requests that arrive together.
- **Webhook deliveries**: Read recent requests and the prompts they made.
- **Hold webhooks while offline**: Keep requests for up to a day until the machine is back. `Behind a setting`
- **Workflows page**: See definitions, runs and questions.
- **Workflow files**: Write multi-step runs in TypeScript that survive a restart.
- **Approval steps**: Stop a run until a person answers.
- **Agents inside workflows**: Start agents, wait for results and pass them on. `Mac beta`
- **Limits and locks**: Restrict how many runs or steps work at the same time.
- **Workflow triggers**: Start on a timer, webhook, new issue or new pull request.
- **Retry, resume and cancel runs**: Continue from the last finished step or stop.
- **Skipped runs kept**: Choose how much skipped history remains.
- **Ask an agent for a workflow**: Describe the task and review the draft before it runs. `Mac beta`
- **Bots**: Save instructions, account, model and project under a name.
- **Pull request reviewer**: Start from a bot that reviews a change.
- **Nightly project health**: Start from a bot that reports on tests and open problems.
- **Incident triage**: Start from a bot that investigates an alert. `Mac beta`
- **File review**: Start from a bot that reviews files. `Mac beta`
- **Meeting to tasks**: Start from a bot that turns meeting notes into tasks.
- **Bot triggers**: Start a bot by time, webhook or project event.
- **Bot runs**: Run a bot once and read what earlier runs did.
- **Bot visibility**: Keep a bot personal or share it.

</details>

### Teams and delivery

- **Teams on your own Mac**: Host a team on a computer you control.
- **Invite by link or email**: Send a single-use invitation with a role.
- **Invite by code**: Show a QR code for joining.
- **Team link and email domain**: Let a group ask to join and approve each person.
- **Roles**: Use Owner, Admin, Member and Requester.
- **Project access per member**: Give read only, contribute or maintain rights.
- **People list**: See members, their roles and their access.
- **View as a member**: Check what another person can see.
- **Audit log**: Read changes to people and access.
- **Remove a member**: End access and stop their work.
- **Agent connections**: Give agents a personal or team account for Linear, GitHub, Fireflies, Google Chat or another service.
- **Requests**: Let people ask for work and let the owner accept it.
- **Project delivery**: Follow a request through review, staging and production. `Mac beta`
- **Staging evidence**: Attach the preview, checks and pictures to the issue.
- **Approve or request changes on a delivery**: Send the work back with a reason or let it go on. `Mac beta`
- **Linear status sync**: Move the issue as delivery progresses. `Mac beta`
- **Team Macs**: See and manage each computer of the team.

### Remote access and instances

- **AGK Connect**: Reach your own computer from another device without opening a port.
- **Approve new devices**: Compare a code before another device can connect.
- **Full access from my devices**: Give your approved devices the same rights as the host. `Mac beta, behind a setting`
- **Pair by link or QR code**: Connect directly with a one-time code.
- **Access on the local network**: Allow other devices on your network. `Behind a setting`
- **Tailscale HTTPS**: Publish the app inside your tailnet. `Desktop app`
- **Connect by SSH**: Start or use AGK Code on a machine you reach by SSH. `Desktop app`
- **Use AGK Code in a browser**: Open the web client and work on your own hosts.
- **Several instances**: Keep work from different computers in one window.
- **Add a computer**: Connect another Mac, server or saved host from Settings.
- **Switch instance by number**: Jump between computers from the keyboard. `Mac only`
- **Instance icon**: Give each computer its own icon.
- **Instance menu**: Open, rename, change the icon of or remove a computer.
- **Local instance**: Turn the computer's own server on or off. `Desktop app`
- **Linked instances**: Let agents on one computer start work on another.
- **Instance map**: See how computers are connected and draw a new link.
- **Several routes to one computer**: Order routes and see which one is used.
- **Trusted Macs**: Let two private Macs find and trust each other. `Mac only`
- **Load balancing**: Place a new session on the least busy computer. `Behind a setting`
- **Sharing overview**: See sessions, devices and links with access, and revoke them.
- **Windows Linux backend**: Run agents inside WSL from the Windows app. `Windows only`
- **Update connected computers**: Bring all machines to the same version from one button.
- **Share tools between instances**: Let a linked computer use connected tools of this one. `Mac beta, behind a setting`

### Connected tools and other apps

- **Connected tools page**: See the services, servers and skills your agents can use.
- **Add an MCP server**: Connect a local command or web address.
- **Sign in to an MCP server**: Finish a tool's sign-in from the app.
- **Same tools for every agent**: Give Codex, Claude and other agents one shared list. `Mac beta, behind a setting`
- **Services**: Connect GitHub, Cloudflare, Stripe and Linear by command line, Code Mode or MCP. `Mac beta`
- **Command line tools**: See which developer tools are installed and signed in.
- **Import skills and servers**: Use what is already set up in your agents.
- **Tools per project**: Override servers and skills for one project.
- **Use AGK Code in another app**: Let Claude Code, Codex, ChatGPT or another MCP client direct your sessions.
- **Access level for outside clients**: Choose from read only to full access when you approve a client.
- **Events for outside clients**: Let a client follow sessions by polling, stream or webhook. `Mac beta`

### Appearance and languages

<details>
<summary>Appearance and languages, 36 features</summary>

- **Light, dark and system mode**: Choose a mode or follow the computer.
- **Built-in themes**: Pick a light or dark theme from the gallery and More themes.
- **Separate themes for light and dark**: Pair two themes.
- **Theme search**: Install open colour themes from Open VSX.
- **Theme import and export**: Use AGK Code or VS Code theme files.
- **Theme editor**: Change colours with a live view.
- **Custom CSS**: Style the app beyond its colours.
- **Theme picker shortcut**: Try themes from anywhere.
- **Mode shortcut**: Cycle system, light and dark.
- **Themes from the server**: Give all connected clients a theme.
- **Contrast**: Raise or lower contrast.
- **Translucent panels**: Let the window behind show through.
- **Sidebar opacity**: Set how solid the sidebar is. `Mac beta`
- **Main pane opacity**: Set how solid the conversation area is. `Mac beta`
- **Glass opacity**: Set how much shows through the app's glass surfaces.
- **Reduce transparency**: Make every pane solid.
- **Background**: Add a colour, gradient or your own image. `Mac beta`
- **Motion**: Choose system, full, reduced or no motion. `Mac beta`
- **Panel animations**: Set how long panels take to open.
- **Chat text size**: Make messages larger or smaller. `Mac beta`
- **Chat width**: Choose a narrow or wide reading column.
- **Sidebar width**: Set an exact width. `Mac beta`
- **Interface font**: Choose the font of the app.
- **Prompt font**: Choose the font of the composer.
- **Code font**: Choose the font of code.
- **Separate fonts**: Set each font on its own.
- **Font smoothing**: Adjust how text is drawn. `Mac only`
- **Word wrap**: Wrap long code lines.
- **Scroll bars**: Show or hide scroll bars.
- **Effort display**: Choose how reasoning effort is shown.
- **Build identification**: Mark development and release builds differently.
- **Interface zoom**: Make the whole desktop app larger or smaller. `Desktop app`
- **Ten languages**: Use English, German, Spanish, French, Japanese, Korean, Brazilian Portuguese, Russian, Swedish or Chinese.
- **Time format**: Use the 12-hour or 24-hour clock.
- **Screen reader announcements**: Choose which agent events are spoken.
- **Screen reader window title**: Add session status to the window title.

</details>

### Navigation and shortcuts

- **Command palette**: Find sessions, projects, settings and actions in one place.
- **Search all messages**: Find words or an exact phrase in sessions on connected computers.
- **Back and forward**: Move through visited pages.
- **Move focus between areas**: Reach the sidebar, chat and panels without a mouse.
- **Right panel tabs**: Keep files, diffs, pages, terminals and sessions open as tabs.
- **Maximize the right panel**: Give a tab the full width.
- **Reopen closed tab**: Bring back the last closed panel tab.
- **Edit keyboard shortcuts**: Change, add or remove a binding.
- **Shortcut conditions**: Make a key work only in a chosen context.
- **Shortcut file**: Edit bindings as JSON on the host.
- **Settings search**: Find any setting by name.
- **Context menus**: Use the right button on projects, sessions, files, links, media, tabs and terminals.

### Desktop app

- **Mac app**: Runs on Apple silicon. The Mac beta also runs on Intel Macs. `Mac only`
- **Windows app**: Runs on Windows x64. `Windows only`
- **Show AGK Code from anywhere**: Bring the window forward with a global shortcut. `Desktop app`
- **System notifications**: Hear when a session finishes or needs you.
- **Notices inside the app**: Show short messages while the window is in front.
- **Dock badge**: See how many sessions need you. `Mac only`
- **Quit shortcut**: Quit at once, after a hold or after a double press. `Desktop app`
- **Quit and restart choices**: Quit or restart now, or wait until running work is finished. `Mac beta, desktop app`
- **Archive confirmation**: Get asked before a session is archived. `Behind a setting`
- **Unpin confirmation**: Get asked before a session is unpinned. `Behind a setting`
- **Application menu**: Reach settings, updates, zoom, speech and full screen. `Desktop app`
- **Paste as text**: Paste without turning long text into a file. `Desktop app`
- **App links**: Open sessions and prompts from links in other apps. `Desktop app`
- **Install the command line tool**: Add agkcode to the terminal from Settings. `Desktop app`
- **Recovery window**: Update or copy details when the app cannot start. `Desktop app`

### First start and import

- **Welcome page**: Check agents, accounts, appearance and projects before the first session.
- **Agent setup**: Turn on, install, sign in to or update an agent during setup.
- **Mac access in one step**: Go through each macOS permission with one button. `Mac only`
- **Import projects at the start**: Bring in recent Claude Code, Codex and Pi projects.
- **Import sessions**: Pick conversations from Claude Code, Codex, T3 Code, Hermes, Gemini CLI, OpenCode or Pi. `Mac beta`
- **Skip imported sessions**: The list marks conversations that are already here. `Mac beta`
- **Move from an earlier version**: Conversations and settings are copied into the new database.

### Maintenance and updates

- **Automatic app updates**: Download in the background and install when no work runs. `Mac beta`
- **Update track**: Choose the stable or preview releases.
- **Version and update check**: See the installed version and look for a newer one.
- **Updates list**: See the version of the app, agents and models on every machine. `Mac beta`
- **Disk overview**: See space used by worktrees, temporary files, logs and the database.
- **Clean now**: Review what can be removed, then confirm.
- **Clean temporary files and logs**: Set how long old files stay.
- **Low disk warning**: Get a notice at the free space you choose.
- **Machine load**: Limit heavy runs and slow down on battery.
- **Heavy-run queue**: Let agents wait for a free slot before builds and tests.
- **Pause idle processes**: Stop leftover agent processes from using the processor.
- **Stop orphaned processes**: End processes of deleted or archived sessions.
- **Keep awake while agents work**: Stop the computer from sleeping during a turn.
- **Background activity**: Balance speed and battery use.
- **Reclaim database space**: Shrink a large database from Settings.
- **Diagnostics**: Read logs, failures, traces and resource use.
- **Process list**: See child processes and send them a signal.
- **OpenTelemetry export**: Send traces and metrics to your own receiver. `Behind a setting`
- **Triage an issue**: Have an agent investigate a problem with AGK Code and draft a report.
- **Usage data opt-out**: Turn product events off with an environment variable.
- **Privacy policy**: Read the policy from Settings.
- **Open source licences**: Read the licences of the packages in the app.
- **Profile**: Change your photo and name and see where you are signed in.
- **Managed policy**: Let an administrator set defaults, locks and limits on a machine.

### Command line

<details>
<summary>Command line, 62 features</summary>

- **`agkcode`**: Start a server and open the web app, optionally in a folder.
- **`agkcode serve`**: Start a server without opening a browser.
- **`agkcode app`**: Open a folder or project in the running desktop app.
- **`agkcode tui`**: Use sessions, reviews, usage and settings in a terminal, also over SSH. `Mac beta`
- **`agkcode up`**: Set up the background service and access in one guided step.
- **`agkcode status`**: Show how other devices can reach this computer.
- **`agkcode pair`**: Create a one-time pairing link and QR code.
- **`agkcode connect link`**: Link this computer to AGK Connect.
- **`agkcode connect unlink`**: End the link to AGK Connect.
- **`agkcode connect login`**: Sign the command line in.
- **`agkcode connect logout`**: Sign the command line out.
- **`agkcode connect server`**: Ask for browser approval of a new server. `Mac beta`
- **`agkcode connect status`**: Check the link.
- **`agkcode connect publish`**: Choose whether agent activity is published.
- **`agkcode auth pairing create`**: Make a pairing code with chosen rights.
- **`agkcode auth pairing list`**: List open pairing codes.
- **`agkcode auth pairing revoke`**: Cancel a pairing code.
- **`agkcode auth connect-device`**: List, approve or revoke AGK Connect devices.
- **`agkcode auth session`**: Issue, list or revoke sessions with access.
- **`agkcode service install`**: Install or repair the background service.
- **`agkcode service update`**: Update the background service.
- **`agkcode service restart`**: Restart the background service.
- **`agkcode service uninstall`**: Remove it from startup.
- **`agkcode service status`**: Read state, version, port and last error.
- **`agkcode update`**: Update the command and service, or choose a version.
- **`agkcode install`**: Install the launcher and service.
- **`agkcode uninstall`**: Remove them and keep your data.
- **`agkcode project add`**: Add a project folder.
- **`agkcode project rename`**: Rename a project.
- **`agkcode project remove`**: Remove a project from the app.
- **`agkcode project import`**: Import projects from other agent tools.
- **`agkcode thread start`**: Start a session from a script.
- **`agkcode thread send`**: Send a message and optionally wait for the reply.
- **`agkcode thread show`**: Print a conversation.
- **`agkcode thread list`**: List sessions as text or JSON.
- **`agkcode sessions`**: See recent sessions of the running app.
- **`agkcode workflow start`**: Start a workflow with input.
- **`agkcode workflow list`**: List runs with filters.
- **`agkcode workflow show`**: Read one run.
- **`agkcode workflow resume`**: Continue a paused run.
- **`agkcode workflow cancel`**: Stop a run.
- **`agkcode workflow signal`**: Answer a question or wake a waiting run.
- **`agkcode workflow withdraw`**: Take back an open question.
- **`agkcode workflow questions`**: List questions that wait.
- **`agkcode workflow hooks`**: List webhook addresses.
- **`agkcode workflow store`**: List, set or delete values kept between runs.
- **`agkcode environment link`**: Link another computer.
- **`agkcode environment list`**: List linked computers.
- **`agkcode environment unlink`**: End a link.
- **`agkcode theme set`**: Give connected clients a theme.
- **`agkcode theme show`**: List server themes and the default.
- **`agkcode theme clear`**: Remove the default theme.
- **`agkcode trust`**: List, add, change or remove trusted private Macs. `Mac only`
- **`agkcode policy check`**: Test a managed policy file.
- **`agkcode policy show`**: See which policy is active.
- **`agkcode policy settings`**: List the settings a policy can control.
- **`agkcode policy templates`**: Create files for Mac and Windows device management.
- **`agkcode routing import`**: Import account order and switching rules.
- **`agkcode doctor`**: Check the database and win back space.
- **`agkcode setup`**: Set up developer tools, Touch ID for sudo and access. `Mac only`
- **`agkcode trace summary`**: Summarize server speed and errors.
- **`agkcode triage`**: Investigate a problem with an agent in the terminal.

</details>

### Tools for agents (MCP)

<details>
<summary>Tools for agents (MCP), 132 features</summary>

- **`agk_account_history`**: Read past use and limits of an account.
- **`agk_connected_tools`**: List the tools connected to this machine. `Mac beta`
- **`agk_connected_tool_call`**: Run a connected tool. `Mac beta`
- **`agk_mcp_servers_read`**: Read the configured MCP servers.
- **`agk_mcp_server_update`**: Add or change an MCP server.
- **`agk_resources_status`**: Read processor, memory and process load.
- **`agk_storage_status`**: Read disk use.
- **`agk_storage_clean`**: Preview a cleanup or carry it out with full access.
- **`agk_test_queue_status`**: Read the queue of heavy runs.
- **`agk_sessions_launch`**: Start several sessions in one call. `Mac beta`
- **`agk_thread_force_stop`**: End a session that does not stop.
- **`agk_thread_handoff`**: Hand a session to another account, model or machine.
- **`agk_thread_import`**: Import a conversation from another app.
- **`director_whoami`**: Tell an outside client which access it has. `Mac beta`
- **`director_guide`**: Give an outside client the working rules. `Mac beta`
- **`tool_search`**: Find a tool by what it does.
- **`tool_call`**: Run a found tool through its normal checks. `Mac beta`
- **`events_poll`**: Wait for session and workflow events. `Mac beta`
- **`chief_outside_sessions_list`**: List agent sessions outside the app.
- **`chief_outside_session_read`**: Read one of them.
- **`chief_outside_session_continue`**: Continue one of them.
- **`chief_outside_session_type`**: Type into one that runs in a terminal.
- **`chief_session_project`**: File a Director conversation under a project. `Mac beta`
- **`chief_agent_template_save`**: Save an agent template.
- **`chief_agent_template_delete`**: Delete an agent template.
- **`monitor_report`**: Show the monitor's report. `Mac beta`
- **`hand_back`**: Return work to the person with a reason. `Mac beta`
- **`suggest_idea`**: Suggest one idea about the work. `Mac beta`
- **`project_note_save`**: Save a project note. `Mac beta`
- **`project_note_search`**: Search project notes. `Mac beta`
- **`send_to_user`**: Send the person a short message during work.
- **`request_secret`**: Ask for a private value outside the chat.
- **`html_preview`**: Check a designed page before it is shown.
- **`html_render`**: Show a designed page in the conversation.
- **`t3_submit_output`**: Return a structured result to a workflow.
- **`orchestrator_capabilities`**: Read what the host can do.
- **`provider_capabilities`**: Read available providers, models and options.
- **`plan_subagents`**: Plan which tasks can run together. `Mac beta`
- **`delegate_task`**: Start a subagent.
- **`task_status`**: Read a subagent's state and result.
- **`task_cancel`**: Stop a subagent.
- **`create_threads`**: Start separate sessions.
- **`wait_for_sessions`**: Continue when other sessions are done. `Mac beta`
- **`t3_background_wait`**: Wait for background work.
- **`t3_thread_list`**: List sessions.
- **`t3_thread_read`**: Read a session.
- **`t3_thread_search`**: Search session messages.
- **`t3_thread_launch`**: Start a session.
- **`t3_thread_send`**: Send a message to a session.
- **`t3_thread_send_attachments`**: Send files to a session.
- **`t3_thread_wait`**: Wait for a session.
- **`t3_thread_interrupt`**: Stop a running turn.
- **`t3_thread_update`**: Change a session's title or state.
- **`t3_thread_configure`**: Change model and modes of a session.
- **`t3_thread_organize`**: Pin, settle, snooze or sort sessions.
- **`t3_thread_transfer`**: Fork or move work between sessions.
- **`t3_queue`**: Read and change waiting messages.
- **`t3_pending_request`**: List requests and answer questions.
- **`t3_attachment_prepare_upload`**: Prepare a file upload.
- **`t3_attachment_discard`**: Remove an unused upload.
- **`video_frames`**: Get pictures from a recording.
- **`video_transcript_range`**: Read the spoken text of a part.
- **`t3_project_list`**: List projects.
- **`t3_project_read`**: Read a project.
- **`t3_project_create`**: Create a project.
- **`t3_project_update`**: Change a project.
- **`t3_project_delete`**: Remove a project.
- **`t3_project_clone`**: Clone a repository into a project.
- **`t3_worktree_list`**: List checkouts.
- **`t3_worktree_status`**: Read a checkout's state.
- **`t3_worktree_handoff`**: Move work between checkout and worktree.
- **`t3_environment_read`**: Read the host's settings.
- **`t3_environment_preferences_update`**: Change host preferences.
- **`t3_environment_links`**: List linked machines.
- **`t3_environment_link`**: Link a machine after approval.
- **`t3_environment_unlink`**: End a machine link.
- **`schedule_task`**: Create a scheduled task.
- **`list_scheduled_tasks`**: List scheduled tasks.
- **`delete_scheduled_task`**: Delete a scheduled task.
- **`run_scheduled_task_now`**: Start a scheduled task at once.
- **`t3_workflow`**: Read, start and steer workflows.
- **`t3_workflow_stop`**: Stop a provider's agent workflow.
- **`pull_request_list`**: List pull requests of a project.
- **`pull_request_read`**: Read details, files, checks or discussion.
- **`pull_request_create`**: Open a pull request.
- **`pull_request_update`**: Change its text, state or labels.
- **`pull_request_respond`**: Comment or reply.
- **`pull_request_review`**: Send a review.
- **`pull_request_merge`**: Merge when the known head is still current.
- **`link_pull_request`**: Link one to a session.
- **`unlink_pull_request`**: Remove a link.
- **`link_pull_requests`**: Link several to a session.
- **`unlink_pull_requests`**: Remove several links.
- **`list_thread_pull_requests`**: List those linked to a session.
- **`watch_pull_request`**: Wake for checks, comments or conflicts.
- **`unwatch_pull_request`**: Stop watching.
- **`write_pull_request_guides`**: Write review guides. `Beta, behind a setting`
- **`read_pull_request_guide`**: Read a review guide. `Beta, behind a setting`
- **`ci_logs`**: Read the log of a check.
- **`ci_rerun`**: Run a check again.
- **`list_issues`**: List issues.
- **`read_issue`**: Read an issue.
- **`create_issue`**: Create an issue.
- **`comment_on_issue`**: Comment on an issue.
- **`set_issue_state`**: Change an issue's state.
- **`link_issue`**: Link an issue to a session.
- **`unlink_issue`**: Remove an issue link.
- **`list_thread_issues`**: List issues of a session.
- **`preview_status`**: Read the browser's state.
- **`preview_open`**: Open a browser tab.
- **`preview_navigate`**: Go to an address.
- **`preview_snapshot`**: Read the page and take a picture.
- **`preview_act`**: Click, type, scroll and drag.
- **`preview_evaluate`**: Run a script in the page.
- **`preview_wait_for`**: Wait for text, an element or an address.
- **`preview_dialog`**: Answer a page dialog.
- **`preview_resize`**: Change the page size.
- **`preview_set_appearance`**: Switch the page to light or dark.
- **`preview_recording_start`**: Start a page recording.
- **`preview_recording_stop`**: Save a page recording.
- **`t3_preview_list`**: List browser tabs.
- **`t3_preview_close`**: Close a browser tab.
- **`device_list`**: List simulators and devices.
- **`device_open`**: Open a device.
- **`device_screenshot`**: Take a picture of a device.
- **`device_close`**: Close a device.
- **`computer_look`**: Read a Mac window. `Mac beta`
- **`computer_act`**: Use a control in a Mac window. `Mac beta`
- **`desk_look`**: Read the agent desk. `Mac beta`
- **`desk_act`**: Use the agent desk. `Mac beta`
- **`t3_theme_read`**: Read the current theme.
- **`t3_theme_set`**: Change the theme.

</details>

## Limits that matter

- Agents run on the computer that hosts the session. That computer must be on, awake and running AGK Code.
- You need at least one installed agent with its own account. The provider's terms and limits apply.
- An agent with full access can do what your user account can do. It is not a sandbox.
- Passkeys do not work in the built-in browser yet. Use another sign-in method for that page.

## Links and licence

[All versions](https://github.com/agentik-os/AGK-Code-releases/releases) · [Checksums](https://github.com/agentik-os/AGK-Code-releases/releases/download/v0.1.17/SHA256SUMS) · [Agentik OS](https://agentik-os.com) · [AGK Work](https://work.agentik-os.com)

This repository contains downloads and documentation. The application source is private. GitHub’s automatic source archives contain only this distribution repository.

AGK Code is based on T3 Code by T3 Tools Inc. See the [MIT notice](LICENSE) and [third-party notices](third-party-licenses/).
