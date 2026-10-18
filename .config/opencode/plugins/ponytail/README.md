# Ponytail for OpenCode V2

Vendored from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail), version **5.1.0**,
commit [`9cc65d0`](https://github.com/DietrichGebert/ponytail/commit/9cc65d03aa2da1db7121b912d03596409ee340b8).
The upstream files retain their original layout and MIT license. Local `index.ts` and `package.json` files expose
the V2 directory entry point.

## Loading

The parent `opencode.json` uses the native V2 `plugins` key and a relative package directory:

```json
"plugins": ["./plugins/ponytail"]
```

The plugin exposes an `id` and `setup(ctx)` entry point for OpenCode V2. It uses only Node built-ins; no npm install
or automatic plugin download is needed. The existing sync rules include this entire directory.
After syncing the configuration yourself, run `opencode service restart` and reopen OpenCode.
The vendored V1 `server()` entry point remains upstream compatibility code; V2 uses `setup(ctx)`.

Keep these files together:

- `index.ts` and `package.json`: local entry point; keeps the shared `.js` helpers in CommonJS mode.
- `.opencode/plugins/ponytail.mjs` and `ponytail-frontmatter.cjs`: plugin and parser.
- `.opencode/command/*.md`: six slash commands, registered by the plugin's command transform.
- `hooks/ponytail-config.js` and `ponytail-instructions.js`: mode settings and instruction builder.
- `skills/*/SKILL.md`: six skills, registered by the plugin's skill transform.
- `LICENSE`: upstream MIT license.

## Usage

Ponytail defaults to `full`. Use `/ponytail lite`, `/ponytail full`, `/ponytail ultra`, or `/ponytail off`.
Bare `/ponytail` keeps the current level, or turns it on if it was off.
Other commands: `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`, `/ponytail-gain`, `/ponytail-help`.

OpenCode persists the level in `$XDG_CONFIG_HOME/opencode/.ponytail-active`
(default: `~/.config/opencode/.ponytail-active`), outside this vendored directory.
The default can be set with `PONYTAIL_DEFAULT_MODE` or `~/.config/ponytail/config.json`
(`$XDG_CONFIG_HOME/ponytail/config.json` when set), for example `{"defaultMode": "lite"}`.

## Updating

Replace the upstream files listed above from one reviewed upstream commit, preserving their relative
paths and the local entry-point files, and update the version and commit recorded here. This copy does not auto-update.
