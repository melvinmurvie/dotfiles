# Dotfiles

Configurations with Arch Linux (Hyprland)

Most configuration scripts are written in [Taskfile]("https://github.com/go-task/task") scripts. Install it by running [init.sh](./init.sh) first.

## Steps

1. Run `init.sh`.
2. Run `mise use --global task`.
3. Finally just run `task`.

## Basic Memory in OpenCode

Install `uv` once with `mise use --global uv`, then run `task sync` to copy the OpenCode MCP configuration to
`~/.config/opencode`. Quit and restart OpenCode; `uvx` downloads and launches Basic Memory on first use
(`--prerelease=allow` is required by its current dependencies). Notes live in `~/basic-memory` by default,
outside this dotfiles repo.

Check connection with `opencode mcp list`. Ask OpenCode to create or search a note to try it.
