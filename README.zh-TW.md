# minimalistic-usage

[English](README.md) | 繁體中文

[Herdr](https://herdr.dev) 的 [minimalistic](https://github.com/josedugu/minimalistic) 版面，加上隨時看得到的 Claude Code 和 Codex 每週用量：右側面板最下方、Files、Changes 和 Specs 底下，多了一個 [Agent Usage](https://github.com/stefanoginella/herdr-powertools/tree/main/packages/agent-usage) 小工具。

**改自 José Gutiérrez 的 [minimalistic](https://github.com/josedugu/minimalistic)**（Apache-2.0），而它又是以 0OZ 的 [0oz design](https://github.com/0OZ/0oz-design) 為基礎，0oz design 的 mod 則衍生自 Herdr 內建的 mod。除了下面列出的改動，其他都是他們的作品。

![minimalistic-usage](preview.png)

## 和 minimalistic 的差異

- **用量一眼看見。** 在右側面板的 `panel-body` 下方加了一個 62px 的 `agent-usage` 區塊（`role: "side"`）：每個 agent 的每週額度以長條和百分比顯示，再加一行預測（「heading for N%」）。只要右側面板打開就看得到。點它或按 `Cmd+Shift+U`，可以打開完整的 Agent Usage 對話框。
- 版面名稱是 `minimalistic-usage`（標題「Minimalistic Usage」），可以和 minimalistic 同時安裝。
- mod 和主題都是 minimalistic 的，沒有修改。

適合搭配 [herdr-dev-team](https://github.com/a23444452/herdr-dev-team) 使用：一個側欄區塊，依角色列出你的 coding agent（例如用 `claude-lead`、`agy-analyst` 這類別名啟動的 agent），顯示它們所在的 space 和狀態。

也可以搭配 [herdr-agent-tokens](https://github.com/a23444452/herdr-agent-tokens)：在 Agent Usage 下方加一個區塊，顯示 Grok、Kimi 和 Antigravity 的 token 用量（今天、7 天、30 天）。

## 安裝

1. 從 [herdr-powertools](https://github.com/stefanoginella/herdr-powertools/tree/main/packages/agent-usage) 安裝 Agent Usage：把 `packages/agent-usage/mods/agent-usage/` 複製到 `~/.config/herdr-app/mods/`，並把它的 `keys.json`（`cmd-shift-u`）合併進你自己的 `keys.json`。請先讀它的 README：它會執行 `node`（有 `docker` 時也會用）來讀取 Claude Code 和 Codex 的 session 檔，也會在你其他的 Herdr 機器上執行；它不連網。
2. 安裝這個版面：

   ```sh
   git clone https://github.com/a23444452/minimalistic-usage && cd minimalistic-usage
   cp layouts/minimalistic-usage.json ~/.config/herdr-app/layouts/
   cp -n themes/minimalistic.json ~/.config/herdr-app/themes/
   cp -Rn mods/* ~/.config/herdr-app/mods/
   herdr-app do layout.switch '{"name":"minimalistic-usage"}'
   ```

   `cp -n` 會保留你從 minimalistic 裝過的 `mn-*` mod 和主題，它們是相同的檔案。
3. （選用）顯示 Claude 的每週額度：Claude Code 只會把額度交給狀態列（statusline）指令。請參考 herdr-powertools 的〈[Limits from a statusline of your own](https://github.com/stefanoginella/herdr-powertools/blob/main/docs/usage.md#limits-from-a-statusline-of-your-own)〉。沒設定的話，小工具只會顯示 Codex。

按 `ctrl-shift-l` 可以切回原本的版面；刪除複製進去的檔案就能移除這個版面。

`mn-spaces` 會執行 `git` 和 `hc machine ls` 來顯示分支和機器；`sdd-focused` 會執行 `git`、`find` 和 `hc label`，只有在你要求時才會啟動 agent。這個 repo 裡的東西都不連網。

## 更多

[`RECIPE.md`](RECIPE.md) 描述了這個版面，讓 agent 能照著重建。每個修改過的 mod 檔案都會註明改了什麼、由誰修改；這個 fork 唯一的改動列在「授權」一節。

## 授權

[Apache-2.0](LICENSE)，和 minimalistic、0oz design 及 Herdr 相同。原始外觀、主題和 `oz-*` mod 的版權屬於 0OZ；Herdr 的 mod 屬於 Herdr 作者；minimalistic 的修改和 SDD-Focused 屬於 José Gutiérrez；`layouts/minimalistic-usage.json` 裡的 Agent Usage 區塊屬於 a23444452。Agent Usage 本身不包含在這個 repo 裡：它屬於原作者，採用它自己的 Apache-2.0 授權。

這個 fork 的修改（a23444452，2026-12-09）：`layouts/minimalistic.json` 改名為 `layouts/minimalistic-usage.json`，加入根節點的 `title` 和 `agent-usage` 區塊；`README.md`、`RECIPE.md` 和 `preview.png` 隨之更新；新增 `README.zh-TW.md`（中文說明）。其他檔案都是 minimalistic 原本的，沒有修改。
