# one-person-video-studio：AI 视频工程化防抽卡 SOP

用 Agent 指挥 ChatCut 做 AI 视频的工程化流程。8 道门一步步走，每一步停下来让你确认，花积分之前先报价，尽量不抽卡。

## 需要什么

- 本机装好 ChatCut 桌面端，并保持打开
- 一个能在本机运行、能调用 MCP 工具的 Agent，比如 Antigravity、Claude Code、Codex CLI、Cursor
- 在 ChatCut 的「这台电脑上的 Agent」里，把你的 Agent 连上

> 注意：ChatCut 桌面端跑在你自己的电脑上。在云端运行的 Agent（比如网页版的云端任务）连不到它，用不了这个 skill。

## 安装

**方式一：一行命令安装（推荐）**

在终端里运行：

```bash
npx skills add lonely-dance-lab/one-person-video-studio
```

运行后它会问你装给哪个 Agent，用方向键选中你用的（比如 Antigravity、Claude Code），回车确认。它会自动放进对应的 skills 目录，不用手动下载仓库。

需要电脑上装有 Node.js。运行时提示找不到 `npx`，先到 https://nodejs.org 下载安装 Node.js，再运行一次。

**方式二：手动下载**

直接克隆到 skills 目录：

```bash
git clone https://github.com/lonely-dance-lab/one-person-video-studio.git ~/.agents/skills/one-person-video-studio
```

也可以下载压缩包，把整个 `one-person-video-studio` 文件夹放进你的 Agent 的 skills 目录，比如：

| Agent | 目录 |
| --- | --- |
| 通用目录 | `~/.agents/skills/`（ChatCut 自带的 skill 也装在这里，很多 Agent 会读） |
| Claude Code | `~/.claude/skills/` |
| Antigravity | `~/.gemini/config/skills/` |
| Codex CLI | `~/.codex/skills/` |
| 其他 Agent | 以各自文档里的 skills 目录为准 |

不确定的话，放进 `~/.agents/skills/` 和你用的 Agent 自己的目录各一份。

**装好后检查**：问 Agent 一句「你能看到 one-person-video-studio 这个 skill 吗」，能看到就说明装对了。

Agent 不支持 skill 的话，把 `SKILL.md` 的内容直接贴进对话开头也能用。

## 怎么用

跟 Agent 说：

```text
用 one-person-video-studio 这个流程帮我做一条视频。
参考视频：<参考视频路径或链接>
先连接 ChatCut，读取我素材库里的<角色 / 产品>，给我几个方向。这一步不要花积分。
```

之后它会一道门一道门地往下走，每一步告诉你做了什么、花了多少积分、你需要检查哪里。你说继续，它才往下。

## 8 道门

| 门 | 做什么 | 花积分 |
| --- | --- | --- |
| Gate 0 | 检查连接和余额，读素材库，填创作简报 | 不花 |
| Gate 1 | 选方向，写设定集，逐秒脚本，声音计划，预算 | 不花 |
| Gate 2 | 母版：主体多视图、场景空镜 | 少量 |
| Gate 3 | 关键帧，静帧样片看节奏 | 少量 |
| Gate 4 | 生成视频 | 主要花费 |
| Gate 5 | 合成动效、配乐，完整审看 | 基本不花 |
| Gate 6 | 导出、封面，发布停在最后一步 | 不花 |
| Gate 7 | 复盘（可选） | 不花 |

## 文件

- `SKILL.md`：流程和规矩，给 Agent 看
- `references/checklists.md`：每道门的检查清单
- `references/troubleshooting.md`：出问题时怎么查原因、要不要回上一门
- `references/templates.md`：创作简报、设定集、项目记录的模板
- `references/prompts.md`：可以直接复制的提示词

## 许可证

MIT，可以自由使用、修改和分享。
