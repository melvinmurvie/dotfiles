# Dotfiles

Configurations with Arch Linux (Hyprland)

Most configuration scripts are written in [Taskfile]("https://github.com/go-task/task") scripts. Install it by running [init.sh](./init.sh) first.

## Steps

1. Run `init.sh`.
2. Run `mise use --global task`.
3. Finally just run `task`.

## OpenCode V2

`.config/opencode` targets native OpenCode V2 configuration, including ordered permissions, MCP servers,
agents, and local Caveman/Ponytail plugins. `task sync` copies these files to
`$XDG_CONFIG_HOME/opencode` (default: `~/.config/opencode`) without replacing local CLI preferences or mode flags.
After syncing, run `opencode service restart` and reopen OpenCode. Do not use this configuration with V1.

Check plugins with `opencode plugin list` and agents with `opencode debug agents`.
Terminal preferences belong in the machine-local `cli.json`; none are managed by this repo.

### Basic Memory

Install `uv` once with `mise use --global uv`, then run `task sync` to copy the OpenCode MCP configuration to
`~/.config/opencode`. Restart the OpenCode service; `uvx` downloads and launches Basic Memory on first use
(`--prerelease=allow` is required by its current dependencies). Notes live in `~/basic-memory` by default,
outside this dotfiles repo.

Check connection with `opencode mcp list`. Ask OpenCode to create or search a note to try it.
