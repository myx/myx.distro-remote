# Extension

[Back to the README](../README.md)

Scope: adding a remote profile option, a workspace command, a maintenance verb or a tool of your own.

## Add a profile option

- A profile is one file, `remote/static/<name>.remote.env`. `--remotes --upsert <profile> <option> <value>` writes any option name into it.
- The console itself reads six of them, at `RemoteConsole.fn.sh:145-151` and `:184-190`. They are `SSH_NAME`, `SSH_HOST`, `SSH_PORT`, `SSH_USER`, `SSH_HOME` and `SSH_ARGS`.
- A seventh name is stored and readable through `--remotes --select`. Nothing acts on it until some code reads it.

## Add a workspace command

- Add one line to `sh-lib/workspace-commands.list`. Its fields are the name with its emoji, how it runs, then the command, a tab between each.
- Two products read that list. The editor's tasks come from `RemoteTools.Make.VSCodeTasksFragment.include`. The console's own place commands come from the manager's `--manager-place-command-list` and `--manager-place-command-run`.
- Where a command names `$MMDAPP`, it means the root of the workspace it runs in.

## Add a verb for `--manage`

- `--manage` runs one `DistroRemoteTools` option on a registered remote, over SSH, then exits.
- Add the option to the dispatcher at `sh-scripts/DistroRemoteTools.fn.sh:23-52`. `--manage` reaches it with no change of its own.

## Add a tool of your own

- A new `sh-scripts/<Name>.fn.sh` carries a help pair under `sh-lib/help/`. `Help.<Name>.include` prints the short forms and `Help.<Name>.help.md` is the manual.
- `sh-lib/console-remote-bashrc.rc` puts this package's `sh-scripts/` on the console's `PATH` first.
- That same file registers completion for every `*.fn.sh` it finds there, at `:106-109`. A new tool gets completion without further wiring.
