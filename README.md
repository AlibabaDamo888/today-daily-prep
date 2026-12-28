# today-daily-prep

```yaml
skill: daily-prep
repo: https://github.com/AlibabaDamo888/today-daily-prep
for: Today (todayai.cn) local skill
category: productivity
what: "取明天（或指定日期）的日程/会议，合并相关待办与近期话题，产出一份可直接看的准备文件（Markdown 或 HTML），并对紧张的一天给取舍建议。"
use_when:
  - "下班前说「准备下明天」"
  - "问「明天有什么」「周五什么安排」"
  - "给一整周逐天做预备"
not_for:
  - "替用户排日程或发邀请"
  - "周报、复盘（各自有对应技能）"
triggers:
  - "准备一下明天"
  - "明天我都有什么会"
  - "周五的安排帮我理理"
skill_path: ~/.today/skills/user/daily-prep/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-daily-prep.git ~/.today/skills/user/daily-prep
commands:
  - "读 references/upstream-skill.md 的准备文件结构"
input: "明天的日程（来自日历同步/用户粘贴）+ 可选：当前待办、近期聊过的事"
output: "一份准备文件：会议逐项（时间/主题/要点/需带材料/留意思考的问题）+ 当天节奏建议"
runtime: "纯提示词（读日历/工作区文件）"
upstream: https://github.com/github/awesome-copilot
upstream_stars: "42,499"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [github/awesome-copilot](https://github.com/github/awesome-copilot)（2026-12-28：42,499 ★ · MIT）。

上游依赖 WorkIQ 拉 Outlook 日历并输出 HTML；Today 版改为从已同步到 Today 的日历（小米/安卓日历同步）或用户粘贴的日程里取，输出 Markdown 存工作区，用户要 HTML 再转。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-daily-prep.git ~/.today/skills/user/daily-prep
```

说「准备下明天」；没给日程就先把日历里明天的安排列出来确认，再逐项准备。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词，无需脚本。已核对 YAML 摘要可解析、技能已装入 `~/.today/skills/user/daily-prep/`。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
  upstream-skill.md
```

## 致谢

- 上游：[github/awesome-copilot](https://github.com/github/awesome-copilot)

## 许可证

MIT，见 `LICENSE`。
