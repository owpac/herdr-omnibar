# herdr-omnibar

**One bar to go to an agent, a tab or a workspace of [herdr](https://herdr.dev), and to create a tab, a split or a worktree.**

![The omnibar: the agents that need you first, the other agents, the tabs, the worktrees of the current project, and the screen of the selected agent](docs/open.png)

## Installation

Install a release: give its tag, from the [releases](https://github.com/owpac/herdr-omnibar/releases) page.

```sh
herdr plugin install owpac/herdr-omnibar --ref <tag>
```

The install downloads the release binary for your machine, and checks it with the `SHA256SUMS` file of the release. Without a binary for your machine, the install builds it with cargo (Rust 1.89 or later). Without `--ref`, herdr installs the last commit of `main`. If this commit is not a release commit, the install builds with cargo. Then bind the actions to your keys (see [Actions](#actions)).

## The 2 doors

- **`open`** goes to what exists. The list has the agents in 4 groups by status: Needs you, Done, Working and Idle (by the key `list_order`: see [Configuration](#configuration)). The tabs without an agent, the worktrees of the current project, the other workspaces and the git projects come next. `↵` goes to the selected row. If you type a text, the last row is `create “<text>”…`: `↵` on it starts the creation in the current place, with this text as the name. A branch of the current project shows the git state of its worktree: `✓` no change, `●` changes that are not committed, `○` no worktree. Its right column tells if its workspace is open, and the age of its last commit.
- **`new`** creates a tab or a worktree, in 2 steps:
  1. **Where:** the list has the current place, then the open workspaces, the row `+ new workspace…`, the git projects without a workspace and the other folders. The selection starts on the current place. Type a text: the text filters the places, and the row becomes `+ new workspace “<text>”`. `↵` on this row creates a workspace in `~` at once, with the text as its label (also if `~` already has a workspace). Without a text, `↵` on it asks for a name. The automatic titles name the first tab, and the agent is the agent of `~`. A place matches by its name, not by its folder. The selection goes to the first place that matches, or to the row `+ new workspace “<text>”` if no place matches. Type `~` or `/` for any folder of the disk: the row goes, and `⇥` completes the path.
  2. **What:** type the name. In a git project, `new worktree <name>` comes first: wt creates the branch, its worktree and its own workspace. `new tab` adds a tab to the workspace of the place. `new workspace` makes a new workspace in the folder of the place, also if the place already has a workspace: the typed name is then the label of the new workspace (the label of the place without a name), and the automatic titles name its first tab. In a place without a workspace, `new workspace` is the first choice after the worktree, and the typed name is the name of its first tab. In the current workspace, `new split` adds a pane next to the focused pane: to the right of a wide pane, below a tall pane. A name that is not a branch name selects `new tab`.

In the step "where", the typed text filters the places and also names a new workspace of `~`. In the step "what", it is the name of the tab or of the branch. A worktree always gets its own workspace, under its project: `herdr-worktrunk ▸ fix-login`.

After `↵`, the popup closes at once. A detached process creates the tab, the workspace or the worktree, then starts the agent. If the creation fails, a herdr notification gives the error.


![The creation: the current place, then a name, then a new worktree, a new tab or a new split](docs/new.gif)

![The filter Worktrees: the branches of the current project, the worktrees of the other open projects, the git state of each worktree, and the diff of the selected branch](docs/worktrees.png)

The filter Worktrees has a group for each project with an open workspace. The current project comes first, with all its branches, and a new worktree if the text is a new branch name. The other projects show only their worktrees, in the order of their workspaces. `↵` goes to the workspace of a worktree, or opens the worktree in its own project.

## Actions

Each filter has its own action. Bind a key to the action of your choice in `~/.config/herdr/config.toml`:

| Action | Opens the popup on |
|--------|--------------------|
| `herdr-omnibar.open` | All: agents, tabs, workspaces and projects |
| `herdr-omnibar.new` | The creation of a tab or a worktree |
| `herdr-omnibar.agents` | The agents |
| `herdr-omnibar.tabs` | The tabs without an agent |
| `herdr-omnibar.workspaces` | The open workspaces |
| `herdr-omnibar.worktrees` | The worktrees of the projects with an open workspace, all the branches of the current project, and a new worktree |
| `herdr-omnibar.folders` | The projects and the folders |
| `herdr-omnibar.actions` | The actions of the herdr plugins |
| `herdr-omnibar.panes` | Each pane of each tab |
| `herdr-omnibar.sort` | Not a popup: it sorts the workspaces of the herdr sidebar |
| `herdr-omnibar.keys` | A tool that shows the keys that the popup receives |

```toml
[[keys.command]]
key = "prefix+p"
type = "plugin_action"
command = "herdr-omnibar.open"

[[keys.command]]
key = "prefix+t"
type = "plugin_action"
command = "herdr-omnibar.new"
```

## Keys

| Key | Result |
|-----|--------|
| `↵` | Go to the selected row, choose a place, create, or run an action. |
| `⇥`, `⇧⇥` | The next or the previous filter. In the step "what": the next agent (claude, codex, opencode, shell). In a path: complete the folder. |
| `@`, `&`, `*`, `#`, `+`, `>`, `%` | On an empty text, from any filter: the agents, the workspaces, the worktrees, the folders, the creation, the actions, the panes. Only the filters of `filters` have a shortcut. The key of the current filter goes back to All. |
| `⌃A` | On a row of `open` that opens a worktree: the next agent. |
| `⌃F` | Fork the session of the selected agent (Claude Code or Codex) into a new tab, with the plugin herdr-fork. The popup closes, the agent gets the focus, then herdr-fork runs its action `tab`. |
| `⌃↵` | A new tab, with its agent, in the open workspace of the selected row: an agent, a tab, a workspace or a worktree. |
| `⌃⌫` | Close the tab of the selected row (the pane only, on a row of the filter Panes), or remove the worktree of the selected branch, after a question on the action line. The main checkout stays. See [Remove a worktree](#remove-a-worktree). |
| `⌃R` | Rename the target of the selected row: the tab of an agent or of a tab, a workspace, or a pane. `↵` saves, `esc` keeps the old name. Other rows do nothing. |
| `⌃T` | Give the tab of the selected agent or tab back to the automatic titles (feature `auto_titles`): the tab takes its number, then the watcher writes the title of its agent in 2 seconds. If the agent gives no useful title (the terminal title of a brief agent is its herdr name), the tab keeps its name and the popup says so. It also replaces a name that you gave with `⌃R`. |
| `⌥↑`, `⌥↓` | Feature `move_workspaces`, off by default. On a row of the filter Workspaces, without a typed text: move the workspace up or down in the herdr sidebar. |
| `⌃Y` | In the step "what": start the agent without its permission prompts, for this tab only. |
| `⌃←`, `⌃→` | The view of the preview of a worktree: diff, log, changes. |
| `⌃O` | Show or hide the preview. |
| `⌃U`, `⌃W` | Clear the text, or delete its last word. |
| `esc` | Close the popup, or go back to the step "where". |
| `?`, `F1` | The help. |

The mouse works too: a click selects a row, a double click runs it, and the wheel moves the selection. A click on a chip opens its filter, and a click on a key of the footer runs this key.

### Shortcuts of herdr in the open popup

herdr sends all the keys to an open popup, the prefix included. So the omnibar reads your herdr config (`HERDR_CONFIG_PATH`, else `~/.config/herdr/config.toml`) and runs your shortcuts itself:

- The prefix keys are `[keys] prefix` and `extra_prefixes`. Without them, the prefix is `ctrl+b`, like herdr.
- A shortcut is a `[[keys.command]]` with `type = "plugin_action"`, a key `prefix+<key>` and a command `herdr-omnibar.<action>`. The action `open` gives the filter All. The other actions give the filter of the same name. `sort` and `keys` have no filter.
- After a prefix key, the key of the action of the current filter closes the popup, like `esc`. The key of the action of another filter switches to this filter, like `⇥`.
- After a prefix key, another key is ignored with the prefix. The popup does not type them in the text.

For example, with `prefix+k` on `herdr-omnibar.actions` and `prefix+p` on `herdr-omnibar.open`, `prefix+k` closes the filter Actions, and `prefix+p` goes from Actions to All. The popup reads the config at each opening. A missing or wrong config gives no shortcut.

The omnibar remembers the last agent of each folder, in `agents.json` of its state folder.

## Remove a worktree

`⌃⌫` on a branch with a worktree asks a question on the action line. The question gives the number of agents of the worktree: in its workspace, or in its folder. After `↵`, the popup closes, then a detached process removes the worktree. A herdr notification gives the result.

The omnibar does not ask the question in 2 cases. The action line then tells why:

- An agent of the worktree works, or waits for an answer.
- The worktree has an idle agent, and herdr-worktrunk 2026.11.33 or later is not installed. Only herdr-worktrunk closes the agents.

- If herdr-worktrunk is installed, its command `remove --path <worktree> --close-agents` removes the worktree. It records the removal for its action `restore`, closes the idle agents, then closes the workspace. An agent that works, or changes that are not committed, stop the removal.
- Else, `wt remove` removes the worktree, and the omnibar closes its workspace. No record exists for a restore.

## Automatic titles of the tabs

A tab with one agent takes the title that the agent gives to its terminal: Claude Code and Codex write their task there. The omnibar renames only a tab with the name that herdr gives (its number), or with the last title that the omnibar wrote. A name that you give stays: after `⌃R` or `herdr tab rename`, the tab keeps your name until it closes. A tab with 2 agents keeps its name. A title that tells nothing (a prompt, the kind of the agent such as `claude`, `codex` or `opencode`, the name of the folder) does not replace a name. The name of a herdr agent (`herdr agent start <name>`) is a title: it replaces the number of the tab, and a later task title of the agent replaces it. When the agent stops, the tab keeps its last title.

One watcher runs for each herdr server. herdr starts it at its start and when it detects an agent. Each opening of the popup starts it again, if it stopped. The watcher reads the snapshot every 2 s. It stops when herdr stops, when you remove `auto_titles` from `features`, or when you disable the plugin. It runs its binary again after a rebuild or an update of the plugin.

herdr-bar also writes the titles of the tabs. While herdr-bar is enabled, and its `config.json` does not set `"auto_titles": false`, the omnibar waits: 2 writers on the same tab fight. To give the titles to the omnibar, write this file:

```sh
echo '{"auto_titles": false}' > ~/.config/herdr/plugins/config/herdr-bar/config.json
```

`herdr-omnibar titles` prints what the watcher does now: the tabs to rename, or the reason to wait. The log of the watcher is `watch.log`, in the state folder of the plugin (`~/.local/state/herdr/plugins/herdr-omnibar/`).

## Configuration

`config.toml` in the config folder of the plugin (`~/.config/herdr/plugins/config/herdr-omnibar/`):

```toml
size = "default"   # "default": 74 % × 62 % of the window, like the other popups. "big": 90 % × 80 %.
roots = ["~/Workspace", "~/projects", "~/src", "~/code", "~/dev", "~/repos"]   # the git projects, 2 levels deep
preview = "full"   # "full": the 3 views of a worktree. "summary": one view.
# The ends of the pills (the current filter, the crumb, the places of the action line).
# "square": half blocks, square corners. "round": half circles of a Nerd Font. "flat": a space.
pills = "square"
# The optional features. Remove a name to turn its feature off.
features = ["mouse", "rename_tab", "auto_titles", "agent_logos"]
# The filters of the chips, in the order of ⇥. Remove a name to hide its filter.
filters = ["all", "agents", "tabs", "workspaces", "worktrees", "folders", "new", "actions"]
# The order of the workspaces in the herdr sidebar (see below).
sidebar_order = ["git", "other"]
# The order of all the lists (see below).
list_order = ["attention", "activity", "visit"]
```

`rename_tab` turns on `⌃R`: it renames the tab, the workspace or the pane of the selected row. The filter `panes` shows the label that herdr gives to a pane. A git workspace with a name that you gave shows this name: `<project> ▸ <name>` for a linked worktree.

`move_workspaces` is off by default: add it to `features` to turn it on. The filter `workspaces` then shows the order of the herdr sidebar, not the order of use. `⌥↑` and `⌥↓` move the selected workspace, if you typed no text: a text sorts the rows by the score of the match. A main workspace moves with its worktrees, and a workspace without a group moves alone. A linked worktree moves only among the worktrees of its project. At the first or the last position, the key does nothing. The move uses the socket of herdr (`workspace.move_block`). The sidebar groups the worktrees of a project: the number of a workspace is not its position on the screen. Run `herdr-omnibar.keys` to check that your terminal sends `⌥↑` and `⌥↓`.

`filters` gives the chips of the search line, in the order of `⇥` and `⇧⇥`. A filter outside the list has no chip and no shortcut, but its action still opens it: its chip then shows until `⇥` leaves it. The filter `panes` is off by default: it has one row for each pane of each tab. `%` opens it on an empty text. `↵` goes to the tab of the pane, and to the pane of an agent.

`list_order` sorts all the lists: the agents, the tabs, the panes, the workspaces, the groups of the filter `worktrees` and the open workspaces of the step "where". It is a list of criteria. The first criterion sorts, and the next criterion sorts the rows that are equal. The default is `["attention", "activity", "visit"]`:

- `attention`: the agents that need you first (the group "Needs you"), then the agents that are done and that you have not seen, then the others. A workspace has the status that herdr gives, and a group of worktrees has the best status of its workspaces. If `attention` is the first criterion, if the query is empty, the filters `all` and `agents` show the agents in 4 groups: "Needs you", "Done", "Working" and "Idle". The group "Idle" also holds the agents with an unknown status. In each group, the next criteria sort the agents. If you type a text, or if `attention` is not the first criterion, all the agents are in the group "Agents". The score of the match sorts them, and `list_order` breaks the ties.
- `activity`: the last activity first, with `state_change_seq` of herdr. A row without an agent has no activity: the next criterion sorts it.
- `visit`: the last visit of the tab first. The watcher writes the time of each change of the focused tab in `recent.json`, in the state folder, and the popup writes the time of its tab when it opens. Without `visit`, nothing is written.
- `herdr`: the order of herdr: the workspaces as the sidebar shows them, then the number of the tab, then the order of the panes. It is always the last criterion, also if the list does not have it. An empty list gives the order `herdr`. An unknown entry does nothing.

The current tab goes at the end of its section, with its agent, its panes and its workspace, for each order. With a typed text, the score of the match sorts first, and `list_order` sorts the rows with the same score. In the filter `worktrees`, the current project stays first. With `move_workspaces`, the filter `workspaces` keeps the order of the sidebar. The old feature `recent_first` does nothing: `list_order` replaces it, and `visit` is the same criterion.

`auto_sort` is off by default, because it changes the order of the sidebar. The watcher then sorts the workspaces with `sidebar_order`, at its start and each time the set of the workspaces changes: a workspace opens or closes. A move of your own (a drag in the sidebar, `⌥↑`, `⌥↓`) stays until the next change of the set. If the sidebar already shows this order, the watcher makes no call to herdr. It writes each sort in `watch.log`. The watcher needs the socket of herdr: it works when herdr starts it.

`agent_logos` shows the logo of each agent before its name, if the font Herdr Agent Icons Max of [herdr-radar](https://github.com/hhdebb/herdr-radar) is installed, like herdr-bar. The omnibar never installs a font. On macOS:

```sh
curl -fsSL -o ~/Library/Fonts/HerdrAgentIconsMax-Regular.ttf \
  https://raw.githubusercontent.com/hhdebb/herdr-radar/main/dist/HerdrAgentIconsMax-Regular.ttf
```

2 features are off by default. Add their names to `features` to turn them on:

- `pull_requests`: the pull request of each branch row. A branch row shows the number of its pull request in the color of its state (open, draft, merged, closed), and the glyph of its checks (✓ passed, ✗ failed, ◐ running). The preview of a worktree gets a 4th view, PR: its title, its state, its size, its checks, its review, its merge state and its last update. One `gh pr list` for each project reads the last 50 pull requests in the background: the network takes 1 to 2 s. gh must be installed and logged in.
- `running_time`: the running time of each agent and of each command, at the right of its row: `47s`, `12m`, `2h04m`, `3d`. A thread reads it in the background, one time for each pane: `herdr pane process-info`, then `ps`. The times show some time after the popup opens.

zoxide adds its folders to the projects and the folders, when it is installed.

## Colors

The omnibar takes the colors of the herdr theme. herdr gives no color to its plugins: the omnibar reads `[theme]` and `[ui] accent` in the config of herdr (`HERDR_CONFIG_PATH`, else `~/.config/herdr/config.toml`). It builds the palette with the rules of herdr: the theme `name`, `dark_name` and `light_name` with `auto_switch`, `[theme.custom]`, then `[theme.custom.dark]` or `[theme.custom.light]`. With the theme `terminal`, the omnibar uses the ANSI colors of the terminal, and fixed greys for the secondary text, the rules and the selected row. The popup reads the config at each opening: after a change of theme, the next opening has the new colors.

With `auto_switch`, herdr asks the terminal for its appearance (dark or light), but the omnibar asks macOS. If the appearance of the terminal differs from the appearance of macOS, the omnibar can use the other theme of the pair. On Linux, the omnibar takes the dark theme. A key with a wrong type in the config of herdr stays without effect.

## The keyboard

The omnibar asks the terminal for the keyboard protocol of kitty. herdr then forwards the modifiers of Enter, Backspace and the arrows to the popup, if your terminal sends them to herdr. The action `herdr-omnibar.keys` shows each key that the popup receives: use it to check `ctrl+Enter`, `ctrl+Backspace`, `ctrl+Left`, `alt+Up` and `alt+Down`.

## Development

```sh
mise install                                        # Rust and shellcheck of mise.toml
HERDR_OMNIBAR_BUILD=source sh scripts/install.sh    # build bin/herdr-omnibar with cargo
herdr plugin link "$PWD"
```

`herdr plugin link` does not run the build step: run `scripts/install.sh` again after each change. The checks:

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
shellcheck scripts/*.sh docs/make-images .github/actions/release-build/*.sh
```

`docs/make-images` makes the images of this README with VHS (`brew install vhs`): a demo folder with 2 git projects, a herdr snapshot of example and the screens of its panes. With `OMNIBAR_DEMO=<folder>`, the omnibar reads them, and asks nothing to herdr.

`herdr-omnibar sort` sorts the workspaces of the herdr sidebar, with one call of the socket of herdr (`workspace.move_block`): it works inside herdr, where `HERDR_SOCKET_PATH` is set. The git workspaces come first, grouped by repository and sorted by the name of the repository. In a group, the main workspace comes first, then the linked worktrees sorted by label. The workspaces without git come last, sorted by label. The Actions filter shows it as "Omnibar: sort the workspaces". The key `sidebar_order` of `config.toml` changes this order. It is a list of entries, and each entry takes the workspaces that no earlier entry took:

- `"git"` takes the git workspaces, and `"other"` takes the workspaces without git. The default is `["git", "other"]`.
- An entry with a `/` is a folder (`~` is the home folder). It takes the git projects with a repository root in this folder, at any depth. If 2 folders match a project, the first entry wins.
- Any other entry is the exact label of a herdr workspace. `"~"` is the workspace with the label `~`, not the home folder. If the label is the label of a linked worktree, the full group goes there.

A git workspace always moves with its group: the main workspace and the linked worktrees of the same repository. In each entry, the order is the default order. The workspaces that no entry takes go at the end, in the default order. An entry that takes nothing does nothing. For example:

```toml
sidebar_order = ["~", "~/Workspace/owpac", "~/Workspace/keplair", "git", "other"]
```

`herdr-omnibar sort --print` prints the old and the new order, and changes nothing.

`herdr-omnibar list` prints the workspaces, the agents and the tabs, as the popup sees them. `herdr-omnibar titles` prints the renames of the watcher of the titles.

## Release

A release comes from the pull request "chore: release YYYY.M.N". The reusable workflows of [owpac/actions](https://github.com/owpac/actions) do the release. The workflows `release-pr`, `release-merge` and `release` of this repository call them at a pinned commit. A GitHub App opens and merges the pull request: its events start the checks, like the events of a person.

1. After each push to `main`, and each day, the workflow `release-pr` looks for commits after the last release. If it finds commits, it writes the next version in `VERSION`, `herdr-plugin.toml`, `Cargo.toml` and `Cargo.lock`. [git-cliff](https://git-cliff.org) writes all of `CHANGELOG.md` again, from the release tags and the conventional commits.
2. The workflow pushes the branch `release`, and opens or updates its pull request.
3. In this pull request, the workflow `release` builds the binaries for Linux and macOS (`x86_64` and `aarch64`) with the action `.github/actions/release-build`. It writes `SHA256SUMS`, and keeps these files as a candidate. A commit that changes only the documentation keeps the candidate, with no new build.
4. Merge this pull request to release, or let the workflow `release-merge` merge it each day at 19:00 UTC. `release-merge` merges only if all the checks pass and if the pull request is on the head of `main`. To stop the releases, convert the pull request to a draft. `main` gets the version: the marketplace of herdr.dev shows it.

   Merge the pull request yourself only when it is on the head of `main`. If `main` has a newer commit, wait for `release-pr`: it updates the pull request. If not, and if the newer commit changes a file of the build, the release commit gets a different key, and the release finds no candidate.
5. The workflow `release` pushes the tag on the release commit, with the token of the App. Then it publishes the files of the candidate in the GitHub release of the tag, with no new build.

If a release does not complete, read [Recover a failed release](https://github.com/owpac/actions#recover-a-failed-release) of owpac/actions.

## License

[MIT](LICENSE)
