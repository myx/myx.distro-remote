# MAGIC.md — myx.distro-remote

Team-owned notes for the magic-* team.

## Goal and where things live

- Drives a myx.distro workspace that lives on another machine, from here. Register a remote once, then open its console or run one maintenance command on it over SSH.
- Not the route to remote deploy targets — the deploy family reaches those. "remote" qualifies the workspace, not the target of a deployment.
- One of five `myx.distro-*` siblings, and `myx.distro-system` is the parent. It reads no index and carries no pipeline builders (`myx.distro-system/MAGIC.md`, "`*Context.include`").
- It is one of the two index non-consumers, with `myx.distro-.local`: zero index reads each, and no tier needed.
- It exports `Remote`, where the siblings export `Source`, `Deploy` and `Agents`.
- `project.inf` declares `Augments: developer-sdk:recommended` and its one `Provides:` line, and no `Requires:`.
- This package's tools: `DistroRemoteTools.fn.sh`, `RemoteConsole.fn.sh`.
- Manual: `sh-lib/help/Help.DistroRemoteTools.help.md`. Read the file rather than running `--help`.
- `sh-lib/Help.DistroRemoteTools.help.md` — at the `sh-lib` root, without the `help/` segment — is a stale duplicate. Only the `help/` copy is referenced by code.
- The console-level help includes, `Help.DistroRemoteConsole.include` and `HelpConsoleRemote.include`, carry no `.help.md`. Every sibling's console and dispatcher includes are the same shape, so this is the family form and not a gap.
- Remote profiles are files: `$MMDAPP/remote/static/<name>.remote.env`. `RemoteConsole.fn.sh` lists them, and removes the file to delete a whole profile. Option reads and writes go through `--remote-config-option`, which `myx.distro-.local`'s `sh-lib/LocalTools.Config.include` implements, not this package.
- `RemoteConsole.fn.sh` refuses to run without `$MMDAPP/remote`. `DistroLocalTools.fn.sh --install-distro-remote` creates it.
- `sh-lib/console-remote-bashrc.rc` is the console. It puts its own and `.local`'s `sh-scripts/` on `PATH`, then system, deploy and source when they are installed.

## The subsystem row reads a declaration line

- Four of the five siblings declare their own `distro-image-sync:source-prepare-pull:repo:` line. `myx.distro-deploy` declares the `image-prepare-pull:` form instead.
- One reader of that line is `myx.distro-.local/sh-lib/manager/LocalTools.ManagerSubsystem.include:74`. Its own comment says "a package that declares none has none".
- That reader fills the `repository` row of the console's subsystem view. Four siblings yield their clone address there. `myx.distro-deploy` declares the `image-prepare-pull:` form instead, so its row reads `-` as well.
- This package declared neither form until 2026-10-31. It now carries the `source-prepare-pull:` line, in the same form as four siblings.
- This workspace receives the package through a different mechanism: its own remotes list at `util.workspace-myx.devops/sh-data/repository/remotes-list-myx.devops.txt`, which names it.
- No other reader of the line was established here. Add one to this note only against that finding.

## The console-start arms delegate, and the spelling must match

- `RemoteConsole.fn.sh:253-257` sends `--start-console` to `Remote --start-console`, and `:258-262` sends `--start-local-console` to `Remote --start-local-tools-console`.
- `RemoteConsole.include:21-30` accepts `--start-console`, `--start-remote-tools-console`, `--start-local-tools-console` and `--start-*-tools-console`. Nothing else.
- So a delegation to any other spelling prints `⛔ ERROR: Remote: Invalid argument:` on stderr and exits 1. That is the trap here: the arm reads right and the console never starts.
- Measured 2026-10-31 20:10: both forms start their console and exit 0.
- The other three reach the `--start-*-console` arm. It builds `console-<type>-bashrc.rc`, and that file is present in source, deploy and remote.

## Which of the three verbs is real

- `--manage` is built. `RemoteConsole.fn.sh:279-299` resolves one profile, and `DistroRemoteConsoleManageRemote` at `:180-220` runs one `DistroRemoteTools` verb over SSH and exits.
- `--interactive` is a stub. `RemoteConsole.fn.sh:300-304` prints "not implemented yet" and returns 1.
- `--install` does not exist. The dispatch carries no such arm, and a target workspace is still made by hand or by the workspace installer run on that host (`docs/use.md`, "The workspace on the host").

## Current state, measured 2026-10-31 20:09 +0200

| Dimension | This package | Sibling range |
|---|---|---|
| `sh-scripts/*.fn.sh` | 2 (71 and 357 lines) | 1 to 22 |
| `docs/*.md` | 218 lines in 8 files | 331 to 478 lines in 8 files |
| `sh-test/*.test.sh` | 0 | agents 568, deploy 1, the rest 0 |
| Dashboard panel rows | 0 | `.local`, source, deploy and agents carry rows |
| VSCode fragments | tasks and folders | deploy 3, agents 2, source 1, system 0 |
| `Declares:` line | `source-prepare-pull:repo:`, as four siblings have | deploy declares the `image-prepare-pull:` form instead |

- `sh-lib/config/dashboard-panels.list` says "No panel on day one". Its Dashboard is empty by decision, not by omission.
- `sh-lib/workspace-commands.list` declares one command, `🖥️ Start Remote Console`.
- `sh-lib/RemoteTools.Make.VSCodeTasksFragment.include:4` still carries `# TODO: list configured remotes`.
- `docs/extension.md` describes the four things a reader can add. It was a five-line stub until 2026-10-31.
- `sh-lib/RemoteTools.Make.VSCodeFoldersFragment.include` adds `$MMDAPP/remote` as "📡 Remotes", so a reader of the workspace data can find the profile files. It was added 2026-10-31.
- `RemoteConsole.fn.sh:163` and `:209` write `cd $SSH_HOME` unquoted, so a remote home containing a space breaks the command.

## What is planned, and where it is written down

- `DistroRemoteTools.fn.sh --manager`, with Dashboard and Manuals only on day one (`20261016-refactorings.epic.md:2641-2661`, `20261016-refactorings.sketch.md:664`, `20261026-refactorings.sketch.md:1211`). The arm exists at `DistroRemoteTools.fn.sh:32-38` and starts the shared `.local` manager include.
- A folders VSCode fragment, beside the tasks one, is built. `SourceTools.Make.BuildCodeWorkspaceData.include:71-75` names it, so the workspace data carries it.
- A settings VSCode fragment was refused on 2026-10-31. This package owns no setting to contribute, and an empty include is the one the owner's section 23 resolution forbids. `myx.distro-deploy` ships one empty, and that is not a precedent to copy.
- Wizard chunks for each tool's own configuration, `DistroRemoteTools` included, as the last step of the `--owner-setup-<domain>` work (`myx.distro.backlog.md:1435`).
- `--install` as a bootstrap verb beside `--manage` (`keeper-myx/reference/distro-remote-install-manage-design.md`). The owner parked it: `--manage` semantics are settled and safe to build on, and the mechanism for `--install` stays open.
- A `util.repository-myx` workspace run from a rig, "better still, `myx.distro-remote` or an extra workspace checkout on the `magic.meloscope.nz` rig" (`20261016-refactorings.epic.md:2772`, `20261016-refactorings.sketch.md:712`, `20261026-refactorings.sketch.md:1273`).
- An admin reaching a client through an mdci machine "by myx.distro-remote". Three INTENT and TEST rows, all still `gap` (`mdci-server.backlog.md:1009`, `:1045`, `:1326`).
- A console verbosity home, the four rcs unsettled, open on the owner's choice (`mdat-console.backlog.md:7186`).

## Reading this package's history

- `--manage` and `--interactive` began as two stubs. `--manage` was built on or after 2026-07-18.
- A retired status file once recorded `--manage` as built while the tree still carried the stub. The parked design thread kept both readings until someone re-measured.
- Measured 2026-10-31: the two stubs are no longer stubs, except `--interactive`. Read the dispatch before trusting any older note about either.
