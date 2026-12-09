# minimalistic-usage

English | [繁體中文](README.zh-TW.md)

[minimalistic](https://github.com/josedugu/minimalistic) for [Herdr](https://herdr.dev), with your Claude Code and Codex weekly limits always in view: an [Agent Usage](https://github.com/stefanoginella/herdr-powertools/tree/main/packages/agent-usage) widget sits at the bottom of the right panel, under Files, Changes and Specs.

**Based on [minimalistic](https://github.com/josedugu/minimalistic) by José Gutiérrez** (Apache-2.0), itself based on [0oz design](https://github.com/0OZ/0oz-design) by 0OZ, whose mods are derived from the ones shipped with Herdr. Everything else here is theirs.

![minimalistic-usage](preview.png)

## What's different from minimalistic

- **Usage at a glance.** A 62px `agent-usage` block (`role: "side"`) is added under the `panel-body` stack in the right panel: each agent's weekly limit as a bar and a percentage, and a forecast line ("heading for N%"). It shows whenever the right panel is open. Click it, or press `Cmd+Shift+U`, for the full Agent Usage dialog.
- The layout is named `minimalistic-usage` (title "Minimalistic Usage"), so it installs beside minimalistic.
- Mods and theme are minimalistic's, unchanged.

Pairs well with [herdr-dev-team](https://github.com/a23444452/herdr-dev-team): a sidebar block listing your coding agents by role (started with aliases such as `claude-lead` or `agy-analyst`), with their space and status.

Also pairs with [herdr-agent-tokens](https://github.com/a23444452/herdr-agent-tokens): Grok, Kimi and Antigravity token usage (today, 7 and 30 days) in a block under Agent Usage.

## Install

1. Agent Usage, from [herdr-powertools](https://github.com/stefanoginella/herdr-powertools/tree/main/packages/agent-usage): copy `packages/agent-usage/mods/agent-usage/` to `~/.config/herdr-app/mods/` and merge its `keys.json` (`cmd-shift-u`) into yours. Read its README first: it runs `node` (and `docker` when present) to read Claude Code and Codex session files, also on your other Herdr machines, and makes no network requests.
2. This layout:

   ```sh
   git clone https://github.com/a23444452/minimalistic-usage && cd minimalistic-usage
   cp layouts/minimalistic-usage.json ~/.config/herdr-app/layouts/
   cp -n themes/minimalistic.json ~/.config/herdr-app/themes/
   cp -Rn mods/* ~/.config/herdr-app/mods/
   herdr-app do layout.switch '{"name":"minimalistic-usage"}'
   ```

   `cp -n` keeps any `mn-*` mods or theme you already have from minimalistic: they are the same files.
3. Optional, for Claude's weekly limit: Claude Code passes its limits only to a statusline command. See [Limits from a statusline of your own](https://github.com/stefanoginella/herdr-powertools/blob/main/docs/usage.md#limits-from-a-statusline-of-your-own) in herdr-powertools. Without it the widget shows Codex only.

`ctrl-shift-l` switches back to your previous layout; deleting the copied files removes this one.

`mn-spaces` runs `git` and `hc machine ls` to show branches and machines; `sdd-focused` runs `git`, `find` and `hc label` and starts agents only when you ask. Nothing in this repo makes network requests.

## More

[`RECIPE.md`](RECIPE.md) describes the layout so an agent can rebuild it. Each modified mod file says what changed and who changed it; the one change in this fork is listed under License.

## License

[Apache-2.0](LICENSE), like minimalistic, 0oz design and Herdr. Copyright of the original look, theme and `oz-*` mods: 0OZ; of Herdr's mods: the Herdr authors; of minimalistic's changes and SDD-Focused: José Gutiérrez; of the Agent Usage block in `layouts/minimalistic-usage.json`: a23444452. Agent Usage itself is not included: it belongs to its authors under its own Apache-2.0 license.

Changed in this fork (a23444452, 2026-12-09): `layouts/minimalistic.json` renamed to `layouts/minimalistic-usage.json`, with a root `title` and the `agent-usage` block added; `README.md`, `RECIPE.md` and `preview.png` updated to match; `README.zh-TW.md` (Traditional Chinese) added. All other files are minimalistic's, unchanged.
