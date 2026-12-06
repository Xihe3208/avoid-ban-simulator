# 躲避封号模拟器 (avoid-ban-simulator)

一个纯娱乐的 Claude skill:你伪装成外国人,agent 在后台扮演"风控审核员",综合语言、时区、网站、代码习惯、网络、设备、浏览器、文化等线索推断你的真实国籍。线索达到高置信度就封号 GAME OVER,并列出你暴露的全部线索。

## 安装

把本仓库放到 Claude 的 skills 目录:

```bash
git clone https://github.com/Xihe3208/avoid-ban-simulator ~/.claude/skills/avoid-ban-simulator
```

## 使用

输入 `/avoid-ban-simulator`,或直接说"躲避封号模拟器"开始。游戏内命令:

| 命令 | 作用 |
|---|---|
| `/ignore <clue>` | 降低难度,忽略某类线索(language / timezone / website / code / network / device / browser / culture) |
| `/restore <clue>` | 恢复被忽略的线索 |
| `/end` | 结束游戏 |

游戏在后台运行,可与其他 skill 并存,不影响正常任务。仅供娱乐。
