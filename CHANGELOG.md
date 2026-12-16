# Changelog

All notable changes to GitEmUp will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.33] - 2026-12-16
### Added
- CI/CD: Azure Pipelines in folders are grouped under their folders in the sidebar, as on Azure's Pipelines page (folders fold, remembered per repository). Runs, badges, Checks and notifications add the folder only when two pipelines share a name.
- CI/CD: **Find a pipeline** box in the sidebar (more than five pipelines), **Favourites** (star a pipeline) and **Recent** (the last five you started), and a right-click menu on pipelines: **Run…**, add / remove favourite, show its runs, open it.
- CI/CD: **▶ Run** on the selected pipeline. **Run pipeline** has a searchable pipeline list (↑ ↓ Enter) with favourites, recent and folders, and warns when the pipeline can't be started by hand on that branch.
- CI/CD: **Parameters** in a run's Summary: the values the run was started with. On Azure, every runtime parameter with its display name, including the ones left at their default; changed values first, booleans as ✓ / ✗, and the section folds. GitLab and Bitbucket show the run's variables.
- CI/CD: **Run again with these values…** opens Run pipeline with a run's pipeline, branch and values. Run pipeline remembers the last values per pipeline (never secrets), with **Reset to defaults**.
- CI/CD: the run Summary's **Stages** show as cards from left to right or as a timeline with a bar per stage showing when it ran and for how long; **Auto**, **Cards** and **Timeline** buttons choose. A stage line sums it up (*3 of 4 passed · 12m 30s · failed at Deploy*). Azure stages expand to their jobs and steps with durations, the failed step marked; a step opens its log, and a stage opens the Logs tab narrowed to it.
- CI/CD: **approvals and checks** (Azure) sit in front of the stage they guard: stage approvals, Manual Validation steps, exclusive locks and other checks, each saying where it stands (*Waiting for Release team*, *Approved by Ana*, *Not approved: no answer in time*). Open one for its instructions and every approver's decision and comment, and **Approve** / **Reject** while it waits.
- CI/CD: runs held at an approval show **Waiting for approval** (hand icon) in the runs list, the badges and Checks, are counted in the sidebar, and are announced once after a push.
- CI/CD: runs and stages that finished with issues show **Succeeded with warnings** (orange), and stages that didn't run show **Skipped**, as on Azure.
- **Settings → Tools**: a ▾ list beside **Detect** for the terminal and the editor (also this repository's editor) with the ones installed on this computer. Each system's terminals are recognised and opened with their own options: on Linux, 14 terminals with the desktop's own first; on Windows, Windows Terminal, PowerShell 7 (`pwsh`), Windows PowerShell, Git Bash and cmd; on macOS, Terminal, iTerm, Ghostty, WezTerm, kitty, Alacritty and Warp.

### Changed
- CI/CD: clicking a status badge (branches, commit graph, pull requests) opens the run in the CI/CD window instead of the browser. Right-click it, or a run in a commit's Checks, for its logs, the runs of its branch, commit or pipeline, or the browser.
- CI/CD: the run Summary keeps what you expanded and its scroll position when you come back from the Logs tab.
- CI/CD: on Azure, **Re-run all** starts the new run with the original run's parameters and variables instead of the pipeline file's defaults.

### Fixed
- Azure DevOps: CI status badges on branches and commits sometimes disappeared until a restart.
- Azure DevOps: the pipelines list showed only the first page in projects with many pipelines.
- Reads from the hosts and CI queries are tried once more after a passing network or server failure (the pull request window sometimes needed **Retry**).
- Windows: a terminal set as `pwsh` or `powershell`, or as a full path, didn't open; an unknown terminal opened cmd instead of saying so.

## [0.4.32] - 2026-12-15
### Added
- **CI/CD window, rebuilt**: a sidebar with the pipelines (success rate and usual duration) and environments, the runs list and the selected run, in three switchable layouts (columns, list above the run, run across the bottom).
- CI/CD: find any run with filters sent to the host (pipeline, branch, status, commit, **Started by me**) and **Load more** for older pages. A run that took much longer than its pipeline usually does is marked.
- CI/CD: **Why it failed** lists a failed run's errors with their job, step, file and line; the file opens at that line in Repo Explorer.
- CI/CD: **logs** in the app (GitHub Actions, Azure Pipelines, GitLab CI, Bitbucket Pipelines), cleaned of colour codes and timestamps, with folding sections, errors highlighted and search. A running step's log follows as it grows (GitHub only provides a job's log once it finishes).
- CI/CD: **Re-run failed jobs**, **Re-run** and **Cancel**, **Run pipeline** with the inputs the pipeline file declares (GitHub `workflow_dispatch`, Azure runtime parameters, GitLab variables, Bitbucket custom pipelines), and **Approve / Reject** for deployments waiting on you (GitHub environments, Azure checks and approvals), where the host allows them.
- CI/CD: **Artifacts** tab: list a run's artifacts with size and expiry and download one or all to a folder kept per repository, as zips or unpacked, with progress and Cancel (GitHub, Azure DevOps, GitLab, Gitea).
- CI/CD: a notification when the CI runs started by your push finish (**Settings → CI/CD**: on failure, on failure and success, or never).
- CI/CD: a **Checks** section in commit details and a **Checks** tab in pull requests, with runs and other services' checks, required checks marked (GitHub branch protection and rulesets, Azure DevOps policies), checks still expected, the run's detail and **Re-run failed**.
- CI/CD: keyboard keys (↑↓ / J K, Home / End, R, L / S / A, O, /) and **?** to list them.
- **Settings → Authentication → Check CI access**: what the repository's token can do with its CI and the permission that's missing.
- **Git hooks** run as with git (needs git 2.36 or later): `pre-commit`, `prepare-commit-msg`, `commit-msg` and `post-commit` on commit and amend, `post-rewrite` after amend, and `pre-push` on every push (branches, tags, notes, releases, pull request conflict resolution). A bar shows the running hook with **Cancel**; a failing hook shows its output and offers to go ahead without hooks once. **Settings → Workflow** turns them off and sets their timeout.
- **Revert** and **cherry-pick** open the message first (with the `-x` origin line as an option); the hooks check it. A stopped revert gets its own banner with **Abort Revert**.
- **Commit signing** with OpenPGP, X.509 and SSH keys, from your git config: commits, amends, merges, reverts, cherry-picks, rebased commits and annotated tags (**Sign the tag** in Create tag). **Settings → Identity → Commit signing** sets it up for all repositories or one, with a key picker, **Test signing** and **Trust this key for checking** for SSH.
- Signed commits and tags are marked in History and the Tags list, and a badge in the details checks the signature (good, untrusted, bad, expired, revoked).
- **CODEOWNERS**: the commit panel shows the owners of the staged files; **Create PR** suggests reviewers from the target branch's CODEOWNERS; **Repository → Manage CODEOWNERS** edits the file with checks as you type, coverage, a **Who owns this?** tester and, on GitHub and GitLab, whether the branch requires a code owner's approval; **Set code owner…** in Repo Explorer and the Changes tab changes one line with a preview.
- **Settings search** (Ctrl+F) across every tab, a **This repository** tab with every per-repository override and **Remove**, **Export / Import settings** (**Settings → Data**) and **Reset this tab**.
- Settings for values that were fixed before: git fetch timeout, provider API connect and read timeouts, the longest rate-limit wait and pull requests loaded per list.
- File filters take globs (`*.ts`, `src/**/test_*`) and exclusions (`!*.lock`), and Alt+click on a status chip shows only that kind of change.

### Changed
- The CI/CD window is no longer read-only, and clicking a run selects it instead of opening the browser (**Open in browser** is in the run).
- **Settings → Performance → Commit log limit** is now **Commits loaded per page**.

## [0.4.31] - 2026-12-11
### Added
- **Repo Health** (Repositories Hub toolbar, or a Hub folder's menu): checks every repository in the Hub, or in one folder, and lists what needs attention, worst first. Missing folders, credentials stored in `.git`, a merge or rebase left in progress, no remote or no upstream, branches behind or with unpushed commits, branches whose upstream is gone, merged and stale branches, tracked build output (`node_modules`, `target`, `bin`/`obj`…), uncommitted changes, an old last fetch and old stashes. Thresholds for stale branches and old stashes are set in the window.
- Repo Health fixes, each previewed and confirmed: delete merged branches, delete branches whose upstream is gone (unmerged ones need an explicit tick) and remove credentials from `.git`. Deleted branches go to the branch recovery history.
- Repo Health security checks, from the last scans of each repository: secrets in pushed commits and critical or high vulnerabilities (problems), secrets only in local commits or in the current files and other vulnerabilities (warnings), and scans never run or older than a set number of days (30 by default). Each has **Open in Security**, which runs that scan when there are no results to show.
- Repo Health **Scan selected**: tick repositories and scans (dependencies, secrets in files, secrets in history) and run them one repository at a time, with progress and **Stop**. Repositories that aren't open in any window can be scanned too.
- **Scheduled scans** (**Settings → Security**): pick the weekdays, the time, the scans, the dependency checker and the repositories, and GitEmUp scans them while it's open. Only new findings are notified, with a system notification and an entry under the toolbar's bell that opens Repo Health. A scheduled time missed while GitEmUp was closed is offered as **Run now / Skip** when it opens (within 30 minutes it just runs). Scheduled history scans only check commits added since the last scan. **Run now** and the last run's result are shown in Settings, and Repo Health shows a running scan with **Stop**.
- Dependencies: the built-in check also reads `uv.lock`, `pylock.toml`, installed Python packages (`.venv`/`venv`), .NET project files (`PackageReference`, with `Directory.Packages.props`), `packages.config`, `obj/project.assets.json` and `node_modules/.package-lock.json`. In each project folder a lockfile wins over installed packages, which win over a project file. The tab lists each source with its kind and package count.
- Dependencies: dependencies written as version ranges with no lockfile (`pyproject.toml`, unpinned `requirements*.txt` lines, `package.json`, .NET floating versions and ranges) are checked at the version an install would get today, looked up on PyPI, npm or nuget.org (only package names are sent). A banner says which files aren't pinned and lists what couldn't be resolved and why (for example, a package from a private feed); those findings are tagged **resolved**, and Repo Health notes it.
- Dependencies: **Use installed resolver tools** (**Settings → Security**, off by default) works out the whole tree, dependencies of dependencies included, with **uv** or **npm** when installed. They run on a temporary copy of the manifest, never in the repository, and without running its code (`uv pip compile --no-build`, `npm install --package-lock-only --ignore-scripts`). When a tool is missing or fails, the registry lookup is used and the banner says why.
- Dependencies: development and test dependencies are marked **dev** (npm `devDependencies`, Pipfile `develop`, Composer dev packages, NuGet `PrivateAssets="all"` and test projects), and **Check dev and test dependencies too** (**Settings → Security**, on by default) decides whether they're checked.

### Changed
- The OSV.dev permission now also covers asking the package registries for the versions of unpinned dependencies; its text says that only package names and versions are sent, never code.
- Security window scans keep their results for the window whichever started them (the Security window, Repo Health or the schedule), and an open Security window updates when a scan of its repository finishes.

### Fixed
- The Pull Requests window could stay on "Checking permissions…" forever after sleep or a network change. Connections now time out, and the window shows the error with **Retry**.
- Other screens could also spin or hang forever on a dead connection (GitLab, Gitea, Bitbucket and Bitbucket Server pull requests and CI, Jira, OSV.dev, pull request details). Every service request now times out, an abandoned fetch no longer stays stuck, and rate-limit refusals and timeouts are no longer retried automatically, so **Cancel** on the rate-limit banner sticks.
- AI pull request descriptions for Azure DevOps often went over its 4000-character limit. The limit now overrides the template, and a description that's still too long is shortened.
- Numbered and bulleted lists showed no numbers or bullets in Markdown previews, and a checklist item could show a second, empty checkbox. Checkboxes in numbered lists can now be ticked too.
- Repo Explorer opened from a Security window for a repository with no open window showed no files.

## [0.4.30] - 2026-12-10
### Added
- **Providers window** (**Explore → Providers…**, **Settings → Authentication → Open Providers window** or the command palette): your accounts grouped by provider with a status dot, plus your self-hosted servers. An account's **Overview** checks the connection (GitHub: name, token scopes, expiry and rate limit; Azure DevOps: each organization or collection), edits its Azure organizations and lists the repositories that use it.
- Providers window → **Repositories**: the repositories of a GitHub or Azure DevOps account (cloud or server), marked when they're already in the Repositories Hub, with a filter, **Open**, **Clone**, **Clone selected…** and **Open on web**.
- Repository administration from the Repositories tab (GitHub and Azure DevOps): **New repository**; a settings dialog to rename (optionally re-pointing your local clone's remote), edit the description and visibility (GitHub), change the default branch, archive (GitHub) or disable (Azure DevOps); and **Delete**, which asks you to type the repository's name. Several repositories can be archived or unarchived at once. The local clone is never touched.
- Read-only tabs in the repository settings dialog: **Branch rules** (GitHub branch protection and rulesets, Azure DevOps branch policies), **Access** (GitHub collaborators and teams, Azure DevOps project teams) and **Webhooks** (GitHub webhooks with their last delivery, Azure DevOps service hooks).
- Rate limits (GitHub and Azure DevOps): when a service says to slow down, requests wait up to a minute with a banner in every window (with **Cancel**) and retry; longer waits fail at once with when to try again, without contacting the service. Limits are tracked per account, and the Providers window's **Overview** shows each account's remaining quota and reset time.
- **Move wizard** (Remotes window, the Hub's repository menu, a Hub folder header, or the Providers window's Repositories tab): move repositories to GitHub or Azure DevOps. It creates the target (or reuses an empty one), pushes every branch and tag, renames branches on the way if you want (with a **master → main** suggestion), copies Git LFS files, sets the default branch and assigns the target account. It can then switch the local remote (keeping the old one under another name) and archive or disable the source after a separate confirmation. Several repositories can be moved at once, including ones you haven't cloned, with progress per repository, **Retry** and **Cancel**.
- Releases from tags (GitHub, GitLab and Gitea): **Create Release on…** in the Tags panel's tag menu, and a **Then create a release** checkbox in **Create tag**. The release notes start from the tag message and can be written by the AI; options such as draft, pre-release and latest appear when the service supports them. Tags with a release show a clickable badge. The tag is pushed first if the remote doesn't have it.
- AI release notes in **Create tag**: a **Since** picker (the nearest earlier tag by default) and an AI button that writes the tag message from the commits since then. The prompt is set in **Settings → AI**, globally or per repository.
- AI generation shows the seconds elapsed and a **Cancel** button, and closing the form cancels it.
- Push to a chosen remote: when a repository has several remotes, the Push button shows where it pushes (**Push → origin**), and **Push to…** in the push menu lets you pick another, with **Remember for this branch**. If nothing says which remote to use, GitEmUp asks. **Settings → Workflow** has an option to ask on every push.
- Notes: several notes per repository, listed beside the editor:
  - **Local notes** and **branch notes**. A branch with a note shows a note icon in the branch tree, with its first line as the tooltip, and the branch menu has **Branch note…**.
  - **Repository files** (such as `NOTES.md`), edited in place so you can commit them.
  - Templates, rename, delete and a count of open tasks.
- Notes: **Search notes (all repositories)…** from the command palette or the Notes header, opening the note in its repository's window. Secret blocks are never searched.
- Notes: secret blocks (```` ```secret ````) are stored encrypted, hidden in the editor until the cursor enters them, and offer **Reveal** and **Copy** in the preview.
- Notes: a history of each note (the last 50 versions) that can be read, restored or cleared.
- Notes: links in the preview, where commit hashes and branch names in `code` open History, `!12` opens the pull request and `#12` opens the issue or work item.
- Notes: a new editor with Markdown highlighting, list continuation, find (**Ctrl/Cmd+F**) and **Ctrl/Cmd+B / I / K**, plus **Write**, **Split** and **Preview** views and a **Code block** toolbar button.
- **Copy** button on code blocks in every Markdown preview (notes, pull requests, tag messages, the Markdown preview window), shown on hover.

### Changed
- Account and self-hosted server settings moved from **Settings → Authentication** to the Providers window; Settings keeps the per-repository account choice.
- The AI commit prompt now includes the branch name and recent commit subjects, so messages follow the repository's style. The AI pull request prompt includes the repository's pull request template, linked work items and the commit list, and fills in the description's text instead of replacing it. Custom prompts get these only through the new placeholders listed in **Settings → AI**.
- Fetch and Pull dialogs start on the remote the current branch tracks. Pull pulls the branch it tracks there, even when its name is different.
- Remote lists show the main remote first (`remote.pushDefault`, then `origin`).

### Fixed
- Push, Force push, Sync notes, Create pull request, pull request and CI detection and the release tag check used the alphabetically first remote instead of the branch's own, for example after adding a second remote.
- Notes edits could be lost when switching repository, leaving the tab or closing the window. Edits are now saved at those moments, kept through a crash or quit, and other windows on the same repository reload or offer **Load theirs / Keep mine**. A damaged notes file is restored from its latest saved version.
- An AI generation that timed out kept the AI tool running in the background.
- Pushing, deleting or listing tags and other network actions no longer freeze other windows while they wait.

## [0.4.22] - 2026-12-05
### Added
- Checks before committing: the lines being added are checked for possible secrets (GitHub, GitLab, Azure DevOps, AWS, Azure, Google, Slack, Stripe, npm, OpenAI and other tokens and keys, private keys, passwords in URLs and connection strings, hardcoded passwords) and for files that usually hold secrets (`.env`, SSH private keys, keystores…). The same check warns about files newly over a size limit (5 MB by default), files Git LFS should have handled but were staged in full, and commits straight onto a protected branch (`main`, `master`, `release/*` by default, plus branches Azure DevOps protects with a blocking policy). Nothing is blocked: a dialog lists the findings, with values masked, and offers **Unstage**, **Add to .gitignore**, **Track with LFS**, **Ignore** and **Commit anyway**.
- Checks before pushing: the commits the remote doesn't have yet get the same secret check, catching commits made outside GitEmUp, and a force push to a protected branch always asks first.
- **Settings → Security**: turn each check on or off (the secret check also per repository), set the size limit and protected branch patterns, and manage ignored findings. Files with ignored findings show an eye-off icon in the Changes panel.
- **Repository → Security…**: a Security window that scans every commit on every branch, remote branch, tag and the stash (findings grouped by secret, marked **Pushed** or **Local only**, with advice on what to do), the current files, and credentials in `.git` (the former Credential leak check). Scans show progress and can be cancelled.
- Dependency vulnerabilities: the Security window's **Dependencies** tab lists known vulnerabilities in pinned package versions, with severity and CVSS score, CVE or advisory id, the fixed version and the file that pins it. The built-in check reads Cargo, npm, Yarn, pnpm, Poetry, Pipenv, pip `requirements*.txt`, Go, Composer, Bundler and NuGet lockfiles plus GitHub Actions workflows, and looks them up in OSV.dev after asking (only ecosystem, name and version are sent). **osv-scanner**, **trivy** or **grype** can be used instead when installed; one that isn't shows how to install it. **Settings → Security → Default checker** picks the one the tab opens with.
- Pull requests: unread pull requests (never opened, or with new activity since) show a blue dot and a bold title; the **Open** tab and the Repositories Hub badge count them, one by one.
- Pull Requests window: a header button hides the list so the pull request fills the window, and windows narrower than 700 px show the list or the pull request, with **Back to the list**.
- New version notifications: at startup, at most once a day, GitEmUp asks GitHub for its latest release and when a newer one is out shows a system notification and adds an entry under the toolbar's bell, once per version; clicking the entry opens the release page. The About dialog shows whether you're up to date, with **Check now**. Nothing about you is sent and nothing installs by itself; turn it off in **Settings → Workflow**.

### Changed
- The **Credential leak check** moved from the Repository menu into the Security window's **Credentials in .git** tab.
- Azure DevOps: the description's 4000-character limit is shown as you type, and Create and Save wait until the text fits.
- Azure DevOps: **Merge** waits for Azure to finish completing the pull request and reports merge conflicts or policy rejections.
- The command palette's cherry-pick list shows only commits that aren't on the current branch yet.

### Fixed
- Files handled by Git LFS or git-crypt were staged without their filter, committing the full LFS file or the unencrypted file. They're now staged through git; staging only some lines of such a file is refused with a message.
- Cherry-picking a commit already on the current branch, or a merge commit, is refused with a message instead of adding an empty commit. Palette cherry-picks open the Changes tab on conflicts, and cherry-pick and revert errors are shown instead of failing silently.
- Reverting a merge commit, or a commit whose changes are already undone, is refused with a message instead of failing silently or adding an empty commit.

## [0.4.21] - 2026-11-26
### Added
- **Issues → In this repo**: a new tab listing every issue the repository mentions in commit messages (all branches), branch names, tags, stashes and its most recent pull requests, with a period selector for how far back commits are scanned. Titles and statuses come from one batched request per tracker connection (GitHub without a token looks up only the 20 most recently active issues). Rows show commits, branches, tags, stashes and pull requests per issue and whether its work is in the base branch; expanded, they list authors, the last commit, branches with merged state and **Checkout**, and pull requests that open in the Pull Requests window. Status chips filter by status, and **need attention** shows mismatches: done but not merged, done with a pull request still open, work started but still to do, and keys the tracker doesn't know.
- File list filter: lists of changed files with 15 or more files (commit details, Changes, Diff Viewer, Branch compare, Merge preview, pull request Files, Commit Info, patch preview) get a filter box that matches every word against the path, with a shown/total count and status chips (A, M, D, R…) to hide or show each kind of change. **Cmd/Ctrl+F** focuses it in the tool windows and on the Changes tab, **Cmd/Ctrl+Alt+F** on the Changes tab or in commit details. The threshold is set in **Settings → Workflow → Show file filter from** (0 always shows it).
- Find in files and diffs: **Cmd/Ctrl+F** opens a find bar in every diff and file view, the conflict views, the Markdown and HTML previews and the Docs reader, with match case, whole word and regex toggles. **Enter** / **F3** and **Shift+Enter** / **Shift+F3** move between matches. In diffs it shows a current/total count and, side by side, an Old/New switch. A Repo Explorer content search carries its term into the preview's find bar.
- Catppuccin Latte, Frappé, Macchiato and Mocha themes.

### Changed
- **Collaborate → My Issues** is now **Collaborate → Issues**, with the assigned list in its **Assigned to me** tab.
- On the Changes tab, while the file filter is on, **+ All**, **− All**, the by-status menus, **Discard** and **Cmd/Ctrl+Shift+A / U** act only on the files it shows, and the Discard prompt says so.
- The selected file in a commit's file list is kept by path, so it stays selected while filtering and on the next commit when that commit touches the same file.

## [0.4.20] - 2026-11-03
### Added
- Pull request tags (Azure DevOps) and labels (GitHub): shown as chips on pull request rows and in the pull request, with a list filter, add/remove from the pull request and a field in the Create form. Azure DevOps suggests tags used on recent pull requests; GitHub offers the repository's labels in their colors, and any label GitHub refuses on create is listed with the reason.
- Required tags: a local, per-repository rule (all or any of a list of tags, optionally only for pull requests into certain branches, with `*` wildcards). The Create form, the pull request and the list warn when tags are missing, with one-click **Add them** and a **Missing required tags** filter. It's a reminder only: nothing is blocked.
- Switchable layouts, from a layout button in each area or **Settings → Appearance → Layouts**: four layouts for the Changes tab; graph above or beside details in History; files beside or above the diff in commit details; the sidebar on the left or right, with its sections stacked or as tabs; and list beside or above for Repo Explorer, the commit diff window, Branch compare, Merge preview, Pull request files, Branch history, Contributor history and the Pull Requests window. Each layout keeps its own pane sizes.
- Docs panel: a **Docs** section in the sidebar lists the repository's README, changelog, license, contributing and other standard files plus the `docs/` folder, with last-change dates and a dot for uncommitted changes. Files open in a per-repository **Docs reader** window with back/forward, links between docs, heading anchors, images and **Open in editor**. The Repositories Hub gets **View README**, also for repositories that aren't open.
- Changes tab file menu: **Stage** / **Unstage**, **Discard** on staged files (unstages then discards; a new file is deleted), **Copy Relative Path**, **Copy File Name** and **Open in Editor**.
- File menu for a commit's files in History: **Preview This Version**, **View This Version as Hex**, **Open This Version with…**, **Save This Version As…**, **Blame at This Commit**, **Compare with Working Tree**, and **Restore File to This Version** / **Restore File to Before This Commit** (left unstaged, after a confirmation that warns about uncommitted changes).
- The Compare window's right side offers **Working tree (current file)**.

### Changed
- Pull Requests window: the selected pull request shows next to the list instead of in its own window. ↑/↓/Home/End move the selection, each tab remembers its selected pull request, and the list can sit beside or above. Double-click, middle-click or the pop-out button opens a pull request in its own window. Notifications and Issue activity select the pull request in the window, and a newly created one is selected in the Open tab.
- The pull request view has a header with every action and your vote, a status line (checks, approvals, review state, blocking checks, conflicts, auto-complete/auto-merge with cancel), and **Overview** (description with a rail for reviewers, checks, tags/labels and work items), **Commits**, **Files** and **Discussion** tabs. Files changed is now a tab, with a pop-out button for its own window, and comment locations in Discussion open there.
- Files restored or saved from a commit are written as a checkout would write them: line endings follow `core.autocrlf` and `.gitattributes`, and the executable bit and symlinks are kept. **Open This Version with…** uses a fresh temp folder per copy and clears out folders older than a day.

### Fixed
- The collapsed commit area could vanish, header and expand button included, when a window started on the History tab.
- The commit area now opens again once all merge conflicts are resolved if they had collapsed it, so **Complete merge** doesn't stay hidden.
- Context menus and submenus stay on screen when the window is resized or items appear after they open, and scroll when taller than the window.
- The reviewer, work item and tag/label dropdowns in the pull request forms open above their box when there's more room there, instead of being cut off by scrolling panels.
- Branch history, Contributor history and Repo Explorer windows didn't show notifications or error messages.

## [0.4.17] - 2026-10-17
**Pre-release for testing:** the Repositories Hub has a new layout, so please check that your pinned repositories and folders all show up where you expect, and report anything unexpected.

### Added
- Repository Hub: **New folder** creates an empty folder; a folder's header totals how many of its repositories have changes, are behind or are ahead; and rows show **This window** or **Open** when the repository is already open in a window.

### Changed
- Repository Hub redesign: two panes, with **Pinned**, **Recent** (last 15, newest first), **All repositories**, the folder tree and **No folder** on the left and the selected view's repositories on the right. Folders are sorted by name and no longer reorder when you open a repository; only **Recent** follows opening order, the other views sort by **Name** or **Recent**. Folder actions (fetch/pull, rename, remove) sit next to the selected folder's name, search covers every repository with ↑/↓, Enter and Ctrl+Enter (new window), rows have a right-click menu and middle-click opens in a new window. The Hub remembers the view, sort and expanded folders, and switches to a dropdown in narrow windows.
- Hub folders stay until you remove them, even after their last repository moves out.

### Fixed
- When a Hub repository can't be opened (its folder was moved or deleted), the error offers **Close & Remove** again to drop the stale entry.
- The Tools panel, its confirmations and the messages after stash, remote, branch rename, fast-forward and tag actions were always in English; they're translated now.
- Removing a nested Hub folder moved its repositories out of every folder and turned its subfolders into top-level folders. Its contents now move up one level: removing `Work/ClientA` files its repositories under `Work`, and `Work/ClientA/X` becomes `Work/X`.

## [0.4.16] - 2026-10-15
**Pre-release for testing:** most of what's new writes to the server (votes, reviewers, comments, work item links, completing a pull request), so please try it first on a pull request where a mistake is easy to undo, and report anything unexpected.

### Added
- Review pull requests on Azure DevOps and GitHub: open pull requests show which account you vote as (**Voting as**: the owner of the repository's token, not your git name) and your vote or review actions. Azure DevOps: **Approve**, **Approve with suggestions**, **Wait for author**, **Reject** and **Reset vote**, with your current vote highlighted. GitHub: **Approve**, **Request changes** and **Comment** reviews with a message.
- Manage reviewers from the pull request: **Add** searches people and groups in your Azure DevOps organization (optionally as required reviewers) or lists the GitHub repository's collaborators, and **×** removes a reviewer after asking.
- **Abandon / Reactivate** (Azure DevOps) and **Close / Reopen** (GitHub) in the pull request's header.
- Conversation threads: the pull request detail shows its conversation as threads, general or on lines of code, with replies, statuses (Azure DevOps: Active, Pending, Resolved, Won't fix, Closed, By design; GitHub: Resolve / Unresolve), All / Active / Resolved filters, collapsed resolved threads and, on Azure DevOps, activity hidden behind **Show activity**.
- **Files changed** window: **Files** in the pull request's header opens its diff (the source commit against its merge base, computed from your local repository, with **Fetch** when commits are missing) with a file list, comment counts and each file's threads. On Azure DevOps and GitHub, click the column next to the line numbers to comment on a line. Changes sync with the pull request detail window.
- Linked work items: pull requests list their linked Azure DevOps work items or the GitHub issues they close, with type, state and assignee. **Link** searches by title or number (with suggestions when nothing is typed) and **×** unlinks. On GitHub, linking adds a `Closes #N` line to the description, for pull requests into the default branch.
- Completion options in the merge dialog (Azure DevOps and GitHub): **Delete the source branch after merging**, **Complete linked work items after merging** (Azure DevOps) and a custom merge commit message.
- **Set auto-complete** (Azure DevOps) / **Enable auto-merge** (GitHub) in the merge dialog lets the provider merge once approvals and checks pass; the pull request shows who set it, with a button to cancel.
- Create pull request: reviewers on Azure DevOps (with a **required** tick per reviewer), and a **Work items** / **Linked issues** field on Azure DevOps and GitHub. Both searches work with ↑/↓ and Enter.

### Changed
- Merging an Azure DevOps or GitHub pull request names the source commit GitEmUp last read, so the provider refuses the merge if someone pushed meanwhile instead of merging commits you haven't seen.
- Token guides list the permissions the new features need: Azure DevOps **Work Items (Read & write)** to link work items (Code access alone shows their numbers), and for GitHub fine-grained tokens **Contents (Read and write)** to merge and delete branches and **Issues (Read)** for linked issues.

### Fixed
- Creating a GitHub pull request with reviewers silently dropped the ones GitHub refused. The form now says the pull request was created and lists each refused reviewer with the reason.

## [0.4.15] - 2026-10-14
**Pre-release for testing:** please try the new features on your own repositories and report anything unexpected, especially **Resolve conflicts locally**, which hasn't been tested against every kind of branch policy yet.

### Added
- Preview merge conflicts: right-click a remote branch (e.g. `origin/main`) → **Preview Merge Conflicts (your-branch → origin/main)…** to see whether merging your current branch into it would conflict, before opening a pull request. It checks the server first (offering **Fetch and preview** if your copy is behind), merges in memory without touching your files or branches, and lists the conflicting files with their kind. Click a file for a read-only three-way view; files added on both sides show their shared lines normally. It warns about commits that aren't pushed, and **Create Pull Request…** opens the form with both branches filled in.
- Resolve pull request conflicts locally: an open pull request with merge conflicts shows **Resolve conflicts locally**. It merges the target branch into the PR's branch in a separate worktree, on a temporary `resolve/pr-<number>` branch started from the server's copy, and opens it in its own window, where a banner guides you through resolving, committing and pushing. Your own branch and files are never touched, nothing is pushed until you click the banner's push button, and the push only goes out if nothing on the server would be replaced. On Azure DevOps it checks branch policies first: a protected PR branch gets the resolution through a new branch and a second pull request, and you're warned when the push will reset approvals. **Delete worktree…** removes it afterwards, after asking.
- **Allow rebase when resolving pull request conflicts** setting in Settings → Workflow (off by default): offers Rebase besides Merge, with a force push that's refused if anyone pushed to the branch meanwhile.
- **Repository → Credential leak check**: scans the open repository's `.git` folder (worktrees and submodules included) for passwords and tokens embedded in URLs, lists them with the secret hidden, and **Remove credentials** removes them while keeping usernames, so remotes keep working.
- **Remove credentials from cloned repositories** setting in Settings → Workflow (on by default): runs the same cleanup after every clone.
- Azure DevOps pull requests list every reviewer with their vote (Approved, Approved with suggestions, Waiting for author, Rejected, Declined, No vote), required reviewers first, as Azure DevOps shows them.
- Create pull request: **From** also lists the server's branches you don't have locally, and a line under the branch pickers says whether the pull request would conflict, with **View** opening the merge preview.

### Changed
- Pull request approvals match the provider: on Azure DevOps the required count comes from the *Minimum number of reviewers* policy, *Approved with suggestions* counts as an approval, and group and author votes don't; on GitHub the required count is read from the branch's rulesets and branch protection. Completed and abandoned pull requests show their outcome instead of *Pending review*. The *Block merge when approvals are missing* setting now works on GitHub and Azure DevOps.
- The merge dialog only offers the strategies the provider applies (GitLab: merge or squash; Bitbucket Server: the repository's default), and shows the provider's own message when it refuses a merge.
- Create pull request: the conflict check, commit list and AI-generated text use the server's copies of both branches.
- The Repositories Hub's unread pull request count notices new comments, votes and pushes on Azure DevOps pull requests, not only new pull requests.

### Fixed
- HTTPS clones made with a credential (Clone dialog and Clone Multiple) left your username and token in plain text in the new repository's reflogs (`.git/logs`). Clones now send credentials only when the server asks for them and never write them into the repository. Run **Repository → Credential leak check** on repositories cloned with earlier versions.
- GitLab merge requests merged with **Rebase** got a normal merge commit.
- Bitbucket Server merges ignored the chosen strategy without saying so.
- Completed or abandoned Azure DevOps pull requests showed *Pending review*, and could list policies that no longer applied.
- Creating a pull request into a branch whose local copy was behind the server could list commits the pull request doesn't contain.
- Interactive rebase inside a linked worktree wasn't recognized, so it couldn't be continued or aborted from GitEmUp.

## [0.4.10] - 2026-10-09
### Added
- Clone Multiple: **Clone Multiple…** in the Repositories Hub (and the command palette) lists the repositories in an Azure DevOps organization or collection (cloud or Server) or on GitHub (github.com or Enterprise) using a credential profile's API token. Tick the ones you want, pick a base folder, a layout (**Project / repository** or **Flat**), HTTPS or SSH and optionally a shallow clone, and they're cloned one after another. Existing non-empty folders are skipped, never overwritten, so re-running a batch only clones what's missing. Cloned repositories get the batch's credential profile and are added to the Hub under `<organization> / <project>` (or `<owner>`).
- Fetch / Pull many repositories: **Fetch / Pull…** in the Repositories Hub (also on each Hub folder, and in the command palette) fetches or pulls every repository in a folder, or the whole Hub, one after another, without opening them. **Pull all** only fast-forwards: repositories with uncommitted changes, local commits, a merge or rebase in progress, a detached HEAD or no upstream are skipped with the reason. Each row shows its progress, **Stop** cancels the current repository, and a summary counts updated, unchanged, skipped and failed.
- Progress and Stop for clone, fetch and pull: the dialogs show the server's messages, objects received (with the amount downloaded), deltas resolved and files checked out, with a progress bar. **Cancel** becomes **Stop** while they run. A stopped clone removes its half-cloned folder and a stopped fetch or pull changes nothing; a pull can't be stopped once it's applying the changes. Push can't be stopped.
- **Max diff file size (MB)** setting in Settings → Diff (default 5 MB): files bigger than this are never diffed line by line. The diff viewer shows a "too large to diff" placeholder with the size, the Commit Info dialog shows a **too large · size** badge, the Repo Explorer's file preview shows a "too large to preview" notice, and Stats and the commit graph's +/- counts count the file as changed without its lines. Exported patches always include the full content.

### Changed
- The Repositories Hub is no longer limited to the 20 most recent repositories: it keeps every repository you add until you remove it. The list moved from `settings.json` to its own `repos.json` (migrated automatically on first start), and status chips load only for visible rows.
- The diff viewer is much faster on large files with scattered edits: it lines up whole lines first and only compares characters inside each changed block.
- Commit details, diffs and +/- counts, Commit Info, Contributors, contributor history, commits between branches, blame and line history, file previews and downloads, patch exports and content search now run in the background, so a slow one no longer freezes every window.
- Panels show **Loading…** instead of briefly showing their empty-state message, the branch row shows a spinner during checkout or fast-forward (and blocks a second one), and the submodule Update icon spins while it runs.
- Confirmations and messages are now dialogs inside GitEmUp instead of system dialogs, including the "Unknown SSH Host" prompt. File and folder pickers still use the system dialog.
- SSH: if neither ssh-agent nor a configured key file works, your default keys (`~/.ssh/id_ed25519`, `id_ecdsa`, `id_rsa`) are tried too, like the `ssh` command does. Passphrase-protected keys are skipped.

### Fixed
- Crashes on Linux when a system confirmation or message dialog was shown, most often when closing a window.
- SSH servers on a non-standard port (e.g. `:2222` or `:443`) are now checked and trusted as `[host]:port` in `~/.ssh/known_hosts`; previously they were recorded as the port-22 host, which could cause a false "host key has changed" error.
- Stats on a large repository no longer freeze the window, and file versions over the Max diff file size no longer keep the stats walk running for hours.
- Opening a commit, stash, branch comparison or working-tree change that touched a very large file no longer freezes GitEmUp.
- **Open in new window** sometimes did nothing: for a repository first opened in a window that had since switched to another repository, or when its window was minimized. It now always opens a window or restores and focuses the existing one, and a repository that fails to open in a new window says why instead of showing an empty Hub.
- Clone folder names Windows can't use (`CON`, `NUL`, `COM1`, …) are rejected up front.

## [0.4.9] - 2026-10-04
### Added
- Background fetch: GitEmUp fetches the remotes your local branches track a few seconds after a repository opens and every 10 minutes after that, so the **Pull** button and the branch list show when a branch is behind. Like a manual fetch, it only updates remote-tracking branches; your local branches, staged changes and files are never touched. Failures (offline, missing credentials) stay silent, and an SSH host you haven't trusted yet is skipped instead of showing the trust dialog. On by default; turn it off or change the interval (5 to 60 minutes) in **Settings → Workflow**.
- "Branch behind" notifications: when a background fetch brings in new commits for one of your local branches while GitEmUp isn't the focused window, a system notification says which branch is behind, once per new set of commits. Can be turned off separately in **Settings → Workflow**.
- Customizable AI prompts: the instructions sent with the diff when generating a commit message or a pull request title and description can be edited in **Settings → AI → AI prompts**, with `{diff}`, `{base}` and `{head}` placeholders, a **Copy default** button, and per-repository overrides.

### Changed
- The Commit panel in the Changes tab is now a resizable pane: drag it taller for long descriptions, and the height is remembered. It never shrinks below what its contents need, and switching between Simple and Extended grows or shrinks it by the extra rows so the message box keeps its size.
- Upgraded to Tauri 2.12.1, with updated clipboard, dialog, file system, notification and opener plugins.

### Fixed
- Window titles now show the repository and current branch (e.g. `repo [branch] — GitEmUp`) and update when you switch branches, including on Linux/Wayland, where the title previously never changed.
- Opening a repository could sometimes create a duplicate window for it.

## [0.4.8] - 2026-09-17
### Added
- AI integration: GitEmUp can now shell out to an AI CLI tool you already have installed and signed in (Claude Code, aider, and others). There's no GitEmUp-hosted AI and no API key involved — every feature runs exactly the command you configure, using whatever authentication that tool already has set up.
- **Explore → Open in editor** launches a configured code editor (VS Code, Cursor, Sublime Text, etc.) at the repository root, with a Detect button and a per-repository override.
- **Explore → Open in AI tool** does the same for an AI CLI, launching it in a fresh terminal session at the repository root, the same idea as the existing Terminal button.
- A sparkle button next to the commit composer's Simple/Extended pill pipes the staged diff through a configured, non-interactive AI command and fills in the commit message with its response.
- A matching sparkle button on the pull request create form does the same for the title and description, diffing the merge-base of the base branch and the head branch against the head branch's tip.
- Both AI-generation features share an **AI generation command** setting — the tool's own "print and exit" flag is required (Claude Code's is `-p`), since these run non-interactively rather than opening a session. Diffs over 100,000 characters are truncated before being sent.
- AI tool config file shortcuts: when the configured AI tool command matches one GitEmUp recognizes (`claude`, `aider`, `codex`, `cursor-agent`, `amp`, `opencode`, or `goose`), two buttons appear in Settings → AI to open that tool's own global or repository-level config file directly in your configured editor, if it already exists.

### Changed
- Settings gains a dedicated **AI** tab, split out of Tools, which also picks up a new configurable **Editor application** setting.

### Fixed
- Flickering scrollbar on the Branches panel while a CI/CD build was running, caused by the running-build icon's animation.
- "Open in editor" and "Open in AI tool" failing to launch correctly on Windows.

## [0.4.7] - 2026-09-15
### Added
- CI/CD Deployments: a second tab in the CI/CD Builds window listing recent deployments per environment (status, branch/commit when resolvable, and time), for GitHub, GitLab, Bitbucket, and Azure DevOps. Azure tries the modern multi-stage Environments API first and falls back to classic Release Pipelines automatically; if a deployment's linked build was purged by Azure's retention policy, the build number is shown in place of a missing branch name. Gitea has no deployment-tracking API, so its Deployments tab shows an explanatory message instead of an empty list.
- CI/CD stage/job-level detail: expand a run in the Builds tab to see its individual stages or jobs (name, status, timing), fetched only on expand — shows a multi-stage pipeline's manual approval gate as its own entry instead of one overall run status.
- CI/CD status badges now also appear on commit rows in the commit graph (new, separate Settings → CI/CD toggle) and next to each pull request's target branch in the Pull Requests list (reuses the existing branch-badge setting).
- CI/CD auto-refresh: the Builds and Deployments lists now poll automatically, but only while something in the list is running, queued, or pending, and back off entirely if a provider returns a rate-limit error.
- Gitea CI/CD support (self-hosted only, via a registered custom provider) alongside the four native cloud providers.

### Changed
- Settings: CI/CD badge settings moved out of Issue Trackers into their own dedicated CI/CD tab (eleven tabs total), alongside the new commit-graph badge toggle. The Settings dialog also got a visual refresh — per-tab icons and a wider dialog.

## [0.4.6] - 2026-09-14
### Added
- CI/CD Builds: a read-only list of recent runs for the repository's native CI provider (GitHub Actions, GitLab CI, Azure Pipelines, or Bitbucket Pipelines) via Collaborate → CI/CD Builds — auto-detected the same way Pull Requests are, reusing the same assigned credential, no separate connection or token needed. Each run shows status, branch, commit, trigger, and time; click to open it in the browser. A branch filter narrows the list, and right-click offers "Open Pipeline Definition" (the workflow's/pipeline's own run-history page) on GitHub Actions and Azure Pipelines in addition to the specific run. Self-hosted providers and deployments are not included yet.
- CI/CD branch badges: an opt-in status badge on branch names in the Branches panel reflecting each branch's latest CI/CD run, so you don't need to open the Builds window to check. Off by default (Settings → Issue Trackers → CI/CD Branch Badges), since enabling it means a background API call whenever the panel is visible; choose local branches only (default) or local and remote-tracking branches.

## [0.4.5] - 2026-09-09
### Added
- Issue tracker badges: link Jira (Cloud/Server) and/or Azure DevOps Boards accounts with a personal access token in Settings → Authentication. Commits and branches referencing a ticket key get a clickable badge with a live title/status/assignee tooltip; multiple independent connections are supported. Read-only — no ticket is ever created, edited, or transitioned.
- Per-line staging: hunk-level staging now goes down to individual lines, in both Full file diff and Side by side view. A Staged/Unstaged badge on the diff pane makes clear which side of the index is shown.
- Repo Explorer: untracked/ignored files now show in the tree with four independent filter chips (tracked/deleted/untracked/ignored), a real hex-grid preview for binary files, blame "reblame" navigation (step a blamed line's edit history back/forward), and a status-aware right-click menu (restore a deleted file, toggle `.gitignore`).
- Git notes: a shareable, per-commit annotation stored in git's own standard `refs/notes/commits`, separate from the existing private per-repo Notes tab. Add/edit from a commit's right-click menu; shown in the Commit Info dialog and as a graph badge. Sync is a manual, separate action next to Force Push.
- Git LFS awareness: an LFS-tracked file's diff now shows its real object size instead of raw pointer text, for committed, staged, and untracked pointer files alike. New File size format setting (raw bytes vs. human-readable KB/MB/GB).
- Diff toolbar: a ¶ toggle to show whitespace characters directly (spaces as dots, tabs as arrows).

### Fixed
- Pasting into any text field silently failed on Linux ("clipboard access was denied") — the Cut/Copy/Paste menu relied on the browser's own clipboard API, which Tauri's Linux webview doesn't reliably support for reading; switched to Tauri's native clipboard plugin on every platform.
- Azure DevOps pull requests had no way to open in a browser — Azure's PR API doesn't return a browsable link the way its repository API does, so the button silently never appeared; GitEmUp now builds the standard PR URL itself when the API doesn't supply one.
- "Open in browser" links (PR details, issue tracker badges) could silently do nothing on Linux, relying on a plain link click a webview can swallow instead of launching the system browser; routed through Tauri's opener plugin everywhere.
- A file staged/unstaged partially and then acted on with a whole-file Stage/Unstage/Discard could leave its diff pane showing stale, already-reverted content indefinitely.
- A staging click fired while another was still in flight could occasionally compute against stale content instead of the one just applied; concurrent clicks are now serialized so one is always either applied cleanly or safely ignored.

## [0.4.4] - 2026-09-03
### Added
- Repo Digest: header stats (total commits/contributors/active branches), per-branch diffstat and live ahead/behind count, last-commit summary shown even on branches with no new activity, stale branches collapsed into their own section, new-remote-branch detection, and a per-author commit drill-down window.
- Commit graph: optional Changes column (insertions/deletions pie + count), a hover Info button per row (also in the Branch/Contributor History windows), and SHA search (full or short, prefix-matched) alongside description/author.
- Blame now available in the Staging panel and File Compare Window, in addition to the Commit Detail Panel and Diff Viewer Window, blaming each side of a diff independently where there are two. Repo Explorer's file history Blame now follows whichever version is currently previewed instead of only HEAD.
- Image preview (PNG/JPEG/GIF/SVG/WEBP/BMP/ICO) and HTML preview (read-only, sanitized — scripts/iframes/event-handlers always stripped).
- Diff settings tab: diff algorithm (Myers/Minimal/Patience), whitespace handling, merge conflict marker style (Merge/Diff3), and an optional auto-resolve favor (ours/theirs/union).
- Stats: top commits by additions and by removals, per selected range.
- Branches panel context menu: Copy Branch Name, Compare with Current Branch, Create Branch/Tag/Worktree Here, Push, Publish Branch, Change Upstream, Stop Tracking, Fetch This Branch, Create Pull Request from Branch, Reflog for This Branch, Delete Remote Branch.

### Fixed
- Markdown preview sanitization now explicitly matches the same safe-HTML allowlist used for PR descriptions/comments.
- A pushed branch's ref chip (e.g. `origin/main`) in the History tab could stay stuck on the old commit — push now also invalidates the commit graph's cached ref labels, not just branch ahead/behind state.
- Commit history list could lose its scroll position after switching away from the History tab and back.

## [0.4.3] - 2026-08-31
### Added
- SSH support for repos: clone/fetch/pull/push over SSH with automatic ssh-agent auth, an optional key-file fallback (path + passphrase, per credential profile or one-off per-clone), and known_hosts-style host key verification (silent when known, one-time confirm when unknown, hard refusal when changed).
- Credential profiles now hold SSH fields alongside HTTPS ones, so one profile can serve either kind of remote.
- On an SSH repo with a PR-capable provider, a separate "This Repository's Credentials for Pull Requests" profile picker (PR/API access is always HTTPS-token-based, even over an SSH remote).
- Repo Explorer window, replacing the separate File Explorer and Content Search windows: one per-repo window with a file tree / content-search-results toggle.

### Changed
- Windows/Linux: the AES-256 key that decrypts stored credentials now lives in the OS keychain (Windows Credential Manager / Secret Service) instead of a plaintext-adjacent key file, migrated automatically on first launch; falls back to the old file-based approach if no keychain is reachable. macOS unchanged.

### Fixed
- App-close confirmation dialog could crash the app on Linux (native GTK dialog racing the app's own event loop during teardown); replaced with an in-app dialog.
- SSH with an Ed25519 key silently failed to authenticate on Windows only (incomplete Ed25519 support in Windows' default crypto backend); now routed through the same OpenSSL backend used for HTTPS.
- A console window would briefly flash on Windows during SSH host-key checks.
- Color pickers on Windows closed after the first click, before a color could be picked.
- Adding a new credential profile from inside the Clone dialog closed the whole Clone dialog.
- `origin/HEAD` could leak into the branch list with an empty commit ID, breaking branch-scoped commands.
- Creating and checking out a new branch from a dirty working tree now succeeds whenever the new branch points at HEAD's own commit, matching plain `git checkout -b`.
- Guarded against a keychain-read hiccup silently minting a replacement encryption key and orphaning stored credentials.

## [0.4.2] - 2026-08-24
### Added
- Pull request polish: draft PRs, mark-ready-for-review, edit title/description, PR/MR templates, "create a PR?" prompt after first push — across GitHub/GitLab/Azure DevOps/Gitea/Bitbucket
- Commit composer Simple/Extended modes (conventional-commit fields, subject counter, co-author picker), plus commit.template support
- Repo digest window — activity summary per branch since a chosen date
- Command palette: git-mutating commands, :group filtering, per-item actions (checkout/cherry-pick), live commit search
- Real CSP enabled on the webview (was previously disabled)

### Fixed
- Push left a stale "ahead" count until next fetch
- Push button didn't show its in-progress state
- Toolbar collapses to icon-only on narrow windows
- Help window cross-page anchor links now scroll correctly; external doc links open in the OS browser
- Proper Cut/Copy/Paste context menu on text fields
- Guard against removing a currently-open repo from the Repositories Hub
- A couple of overlay menus (notification bell included) no longer render behind other UI
- (unreleased, just fixed) the CSP hash Tauri auto-injects for index.html's inline <style> block was silently disabling unsafe-inline for all other inline styles in production builds — broke Help docs and diff rendering after tauri build. Fixed by moving that CSS out of index.html into the bundled stylesheet.

## [0.4.1] - 2026-08-21
### Added
- Hex preview for binary files: right-click a binary file → "View as Hex" opens a detached, paginated hex-dump viewer with jump-to-offset and click-to-select-byte.
- Binary file diffs: a real side-by-side byte-level comparison in every diff view, instead of "Binary file — cannot display diff".
- Printable keyboard shortcuts cheat sheet (Ctrl/Cmd+Shift+?), as its own window alongside the existing `?` cheat sheet.

### Fixed
- Console export button silently doing nothing (missing filesystem write permission).
- Repo Stats silently regenerating (a full history walk) on routine cache invalidation instead of only on an explicit Refresh.
- DevTools/Inspect Element were still actually shipping in production builds despite the previous release's fix attempt — the Cargo feature gate never worked as intended; this is now genuinely resolved.
- Text selection and copy broken app-wide in production builds (WebKitGTK requires the `-webkit-user-select` CSS prefix, not just the standard property).

## [0.4.0] - 2026-08-21
### Added
- Git worktree support: list/add/open/remove/lock/prune from a sidebar panel and management window.
- Interactive rebase, startable from a right-clicked commit.
- Submodule support: add, remove, and update recursively, including on clone.
- Self-hosted Git provider support (GitHub Enterprise, GitLab, Bitbucket Server, Azure DevOps Server, Gitea) via a custom-provider override in Settings.
- Cross-repo dashboard in the Repositories Hub showing branch, dirty count, ahead/behind, and unread-PR count for every repo.
- Command palette (Cmd/Ctrl+K) for navigation and repo switching.
- Reflog browser tab in Branch Recovery.
- Shallow clone support with a configurable depth.
- Git blame in the file explorer and content search windows.
- Stage and unstage individual hunks from the diff gutter.
- Amend the last commit from the staging panel.
- Auto-refresh when the repository changes outside the app.
- Merged-branches cleanup tool.
- Global watches management from Settings.
- Undo for soft reset, mixed reset, stash drop, and force push.
- Keyboard shortcuts (v1).

### Changed
- Worktrees panel moved below the branches panel.
- Repo list: added a remove-item confirmation and refreshed stale wording.

### Fixed
- Delete-branch safety check no longer allows a force-delete to slip through.
- Symlinked repos no longer lose credentials, stats cache, or branch-deletion history (repo path keys are now canonicalized).
- Credential-bearing remote URLs are no longer persisted to `.git/config` on clone/add-remote/edit-remote.
- Several cross-window bugs: missing toasts, duplicate credential profiles, and stale Settings state.
- Stale/hanging diff pane for unstaged files.
- Force push, merge strategy, and fetch-ref reporting being ignored in some cases.
- DevTools no longer ship enabled in production builds.
