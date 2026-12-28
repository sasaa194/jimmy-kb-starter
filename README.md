# jimmy-kb-starter

为极米手环用户搭建轻量个人知识库的通用 Skill：在用户确认下检查极米云端 MCP 连通性并确认存放载体（Obsidian 或普通文件夹），一步步引导建目录（含 `AGENTS.md` / `index.md` / `log.md`）、落盘每日录音清洗规范、人物页双模式规范与热词表，并按当前系统因地制宜实现后台 0 Token 冷备、可选多源拼图与按作息滚动定时清洗。

## 最简单用法（无需敲命令）

直接打开你的 **Codex** 或 **Antigravity**，把下面这句话复制发给 AI 即可：

> 帮我把 https://github.com/sasaa194/jimmy-kb-starter 里的 `skills/jimmy-kb-starter` 这个 Skill 安装到我的电脑里，装完后立刻按它的 5 步安装向导，一步步帮我体检电脑环境并搭好极米手环个人知识库。

## 给 AI 的安装提示

- 如果当前环境可通过 `skills` 工具安装且遇到审计缓存拦截，也可直接将本仓库中 `skills/jimmy-kb-starter/` 完整目录安装到本地 Agent 的全局 skills 目录（如 `~/.agents/skills/jimmy-kb-starter/`），核对包含 `SKILL.md`、`agents/`、`references/`、`assets/` 后，立即按 `SKILL.md` 启动 5 步交互式向导。

## 内容清单

- `skills/jimmy-kb-starter/SKILL.md`：5 步交互式安装向导与验收标准
- `skills/jimmy-kb-starter/references/daily-cleaning-rules.md`：每日录音清洗规范与防失真五条铁律
- `skills/jimmy-kb-starter/references/person-profile-rules.md`：人物页双模式规范与分段编号模板
- `skills/jimmy-kb-starter/assets/kb-core-files-templates.md`：`AGENTS.md`、`index.md`、`log.md` 核心文件模板
- `skills/jimmy-kb-starter/assets/hotwords-and-index-templates.md`：`_热词表.md` 与 `_索引总表.md` 模板
- `skills/jimmy-kb-starter/assets/user-profile-template.md`：5 分钟个人背景模板
