# ShellHUD Trainer — 单机修改器

![License](https://img.shields.io/badge/license-GPL--3.0-blue)
![Version](https://img.shields.io/badge/version-0.2.0-green)
![Requires](https://img.shields.io/badge/requires-ShellMods%20API%20v1-3A70FF)
![Game](https://img.shields.io/badge/Buckshot%20Roulette-2.2.0.6-lightgrey)

适用游戏：Buckshot Roulette **2.2.0.6**（Steam / Windows）　｜　引擎：Godot 4.1.1
协议：**GPL-3.0**　｜　非官方作品，与游戏开发者无关联

> 这是 [ShellMods](https://github.com/shiyidzyk/ShellMods) 框架下的 mod，不能单独安装。`mod.json` 声明 ShellMods API v1 与 `health`、`shell`、`item`、`stats` 四项能力，需由框架（ModCore 1.1.0+）加载。
>
> **只用于单机。** 多人对局中，框架不会执行任何写入操作，面板会提示不可用。

---

## 免责声明

- 第三方非官方作品，与 Buckshot Roulette 的开发者 Mike Klubnika、发行方及 Steam 无隶属、合作或背书关系，未获授权。
- 直接改写本局的内存数值（血量、弹仓、道具），可能使对局无法正常结束或触发未预料的游戏行为。后果由使用者承担。
- 按现状提供，不附带任何明示或默示担保。

---

## 安装

1. 先按 [ShellMods](https://github.com/shiyidzyk/ShellMods#readme) 的说明装好框架。
2. 把 `trainer.gd`、`mod.json`、`mod.api.json` 放进 `_shellmods\mods\trainer\`；或在管理器里导入这个仓库的 zip。
3. 进入对局后按 `F1` 呼出面板，`F1` 或 `Esc` 收起。

## 功能

面板打开时游戏交互被冻结，收起后恢复。

| 区域 | 能做什么 |
| --- | --- |
| 血量 | 「你」「恶魔」两行各有 `-` / `+` 逐点调整；按住 `Shift` 时上限放宽到 99 |
| 血量按钮 | `满血`（你回到上限）、`归零`（恶魔血量清零）、`秒杀`（调用框架的 `kill_dealer`） |
| 锁血 | 「你」「恶魔」各一个开关，锁定后游戏改写血量会被拦下 |
| 弹仓 | 点方块翻转该发（实弹 ↔ 空包）；按 `1`–`8` 选中并翻转对应位置；`<` `>` 选位后点 `flip` |
| 弹仓批量 | `全实弹`、`全空包` |
| 同步 | `同步 AI 已知`：把当前弹仓序列同步给对手的已知状态 |
| 道具 | 每个道具一个按钮，左键给一个，右键直接使用 |

语言跟随游戏当前语言切换，覆盖游戏使用的 15 种。

## 按键

| 键 | 作用 |
| --- | --- |
| `F1` | 打开 / 收起面板 |
| `Esc` | 收起面板 |
| `1`–`8` | 面板打开时翻转对应位置的弹仓 |
| 按住 `Shift` 后点 `+` / `-` | 上限按 99 计算 |

## 日志

写入 `_shellmods\modcore.log`，行首带 `[trainer]` 前缀。加载结果与失败原因见 `_shellmods\last_session.json`。

## 已知限制

- 绑定 2.2.0.6 + Godot 4.1.1；游戏更新后需等 ShellMods 的 `api.gd` 适配。
- 只在本局生效，不写存档，退出游戏即恢复。
- 多人对局无效：联机时框架拒绝写入（返回 `false` 或 `-1`），面板会提示不可用。

## 相关项目

- [ShellMods](https://github.com/shiyidzyk/ShellMods) — 所依赖的框架。
- [ShellHUD](https://github.com/shiyidzyk/ShellHUD) — 同作者的弹仓统计 HUD。

## 反馈

走 [Issues](https://github.com/shiyidzyk/ShellHUD-Trainer/issues)。请附上：`_shellmods\modcore.log` 末尾约 30 行、游戏版本、面板上的提示文字、出问题的操作步骤。

## 许可

GPL-3.0-only，全文见 [`LICENSE`](LICENSE)。
