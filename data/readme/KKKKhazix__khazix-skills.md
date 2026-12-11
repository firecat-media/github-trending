**中文** · [English](./README.en.md)

# 🧰 Khazix Skills

#### 我自己每天在用的一些 AI Skill，都开源在这里

[ ](./LICENSE)
[ ](#-skills)
[ ](https://agentskills.io)

都是在自己项目里跑通了一段时间，确实省事，才搬出来开源的。没什么花活，就是几个挺实用的东西。

这里的每个 Skill 都是 Agent 能直接加载的结构化指令集，遵循 [Agent Skills](https://agentskills.io) 开放标准。Claude Code、Codex、Qoder、Kimi Code、iFlow、CodeBuddy、Cursor 等 40+ 支持该标准的 Agent 都能装。

---

## 📋 目录

| 名字 | 一句话 | 讲解 |
|---|---|---|
| 🎭 [**agent-cast（多模型协作）**](#-agent-cast多模型协作) | 让你正在用的 AI 助手，随时叫电脑上装的其他 AI 过来一起出方案、看方案、干活、审改动 | [详细说明](./agent-cast/README.md) |
| 🧭 [**leader（领导）**](#-leader领导) | 帮你把一句模糊的想法定义成一个清晰的**目标**，让 AI 拿着自己跑几个小时到完成 | — |
| 💽 [**storage-analyzer（清理垃圾）**](#-storage-analyzer清理垃圾) | 一句话扫描 Mac / Windows / Linux 整机磁盘，三色分级给清理决策，网页上一键移废纸篓 | [公众号文章](https://mp.weixin.qq.com/s/NyOMIlOD986OC4SI9vmxlA) |
| 🔥 [**aihot（AI HOT 资讯查询）**](#-aihotai-hot-资讯查询) | 让 Agent 用一句话拿到 aihot.news 每天的 AI HOT 日报和全部 AI 动态，无需 API Key | [aihot.news](https://aihot.news) |
| 🧹 [**neat-freak（洁癖）**](#-neat-freak洁癖) | 干完活跑一下 `/neat`，自动对齐项目文档、CLAUDE.md、Agent 记忆，并审计规则有没有被执行 | [公众号文章](https://mp.weixin.qq.com/s/tg1wd-iN2gWHWhXdY0faeg) |
| 🔭 [**hv-analysis（横纵分析法）**](#-hv-analysis横纵分析法) | 想搞懂一个产品/公司/概念是怎么回事，丢给它，给你一份万字 PDF 研究报告 | [公众号文章](https://mp.weixin.qq.com/s/Y_uRMYBmdLWUPnz_ac7jWA) |
| ✍️ [**khazix-writer（卡兹克写作）**](#-khazix-writer卡兹克写作) | 装上之后，Agent 用我的口吻和节奏写公众号长文 | [公众号文章](https://mp.weixin.qq.com/s/AtxGrii_K-nzkwUM9SNhEg) |

---

## 📦 安装方式

在 Claude Code、Codex 等支持 Agent Skills 的工具里，直接说：

```
帮我安装这个 skill：https://github.com/KKKKhazix/khazix-skills/tree/main/ 
```

把 ` ` 换成你想装的那个，比如 `agent-cast`、`leader`、`neat-freak`。Agent 会自己 clone 到对应目录，不用你操心路径。

装的时候把整个 Skill 文件夹一起放进去，别只复制单个 `SKILL.md`——里面还带着配套脚本和参考资料，光看文字干不了活。另外，扫硬盘、联网调研、生成文件这些能力都需要 Agent 有读写文件和上网权限，纯网页聊天框用不了；具体用哪个模型或搜索工具都行，不挑厂商。

手动安装就把整个目录放进 Agent 读取的 skills 目录：

| 工具 | 所有项目可用 | 只在某个项目里用 |
|---|---|---|
| Claude Code | `~/.claude/skills/ /` | `.claude/skills/ /` |
| Codex、Gemini CLI、GitHub Copilot 等 | `~/.agents/skills/ /` | `.agents/skills/ /` |

也可以把全部七个 Skill 当成一个插件装，以后跟着版本更新。Claude Code 里输入：

```text
/plugin marketplace add KKKKhazix/khazix-skills
/plugin install khazix-skills@khazix-skills
```

更新：在 `/plugin` 的 Installed 里选 khazix-skills 点 Update now，或在终端运行 `claude plugin update khazix-skills@khazix-skills`。第三方插件目录默认不自动更新，想省心就在 `/plugin` 的 Marketplaces 里选 khazix-skills，打开 Enable auto-update。

Codex 在终端运行：

```bash
codex plugin marketplace add KKKKhazix/khazix-skills
codex plugin add khazix-skills@khazix-skills
```

更新：`codex plugin marketplace upgrade khazix-skills`。

插件装出来的 Skill 会带 `khazix-skills:` 前缀（比如 `khazix-skills:leader`）。插件和手动复制选一种就行，别两边都装，免得列表里出现两份一样的。

想直接下压缩包或看历史版本，去 [Releases](https://github.com/KKKKhazix/khazix-skills/releases)。有些第三方市场同步慢，或者会漏掉里面的脚本和资料，完整版都以这个仓库和 Release 为准。

顺带说一句，以前老教程里提过的 `skill-manage`／自演进管理器三件套不在这里分发，现在维护的就是下面这七个。

---

## ✨ Skills

### 🎭 agent-cast（多模型协作）

> *"别让一个模型自己写、自己审、自己拍板。需要时叫另一个模型过来配合，最终决定权还在你正在用的主助手手里。"*

让你正在用的 AI 编程助手，随时调用电脑上装的其他 AI 工具过来配合：一起独立出方案、帮忙挑毛病、接一块活在独立目录里写，或者改完代码审一遍。你只管开口，找谁、怎么交代
