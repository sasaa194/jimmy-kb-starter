---
name: jimmy-kb-starter
description: 为极米手环用户搭建轻量个人知识库：自动体检本机环境（极米云端 MCP、微信读取工具、Obsidian 或普通文件夹），一步步引导建目录、落盘每日录音清洗规范、人物页双模式规范与热词表，并按当前系统因地制宜实现后台 0 Token 冷备、多源拼图与每日定时清洗。适用于新电脑初始化极米录音知识库、搭建每日录音自动清洗与人物沉淀闭环；不用于搭建复杂多分类知识库或替代第三方微信解密工具安装。
---

# jimmy-kb-starter：极米手环轻量知识库安装与清洗向导

将极米手环的随身录音转化为可持续进化的本地 Markdown 知识库，核心交付四件事：后台 0 Token 冷备、每日录音洁净版、人物客观档案与热词表自动进化。

## 不变量

1. **不绑死 Obsidian**：所有产物均为标准本地 Markdown 文件，既支持已有 Obsidian 仓库或其他本地笔记软件，也支持新建普通文件夹。
2. **先体检，后动手**：未确认云端极米 MCP 连通和知识库存放路径前，不擅自建目录或写脚本。
3. **规则固定，工程因地制宜**：清洗规则、人物页规范与模板原样落盘；底层采集脚本与定时任务由当前 AI 按用户操作系统（Windows / macOS）与主力工具现场实现，只需满足下方验收标准。
4. **一步一确认**：每完成一个向导步骤，向用户汇报结果并确认后再推进，不闷头批量改本机配置。
5. **只进不改与隐私底线**：原始逐字稿冷备严格只追加不修改；脚本绝不硬编码或明文打印 Token、API Key、密码或个人隐私；所有外部源保持只读。

## 何时读取配套文件

- 落盘或执行每日录音清洗时，读取 [references/daily-cleaning-rules.md](references/daily-cleaning-rules.md)。
- 新建或轻维护人物档案时，读取 [references/person-profile-rules.md](references/person-profile-rules.md)。
- 初始化根目录三大核心文件（`AGENTS.md` / `index.md` / `log.md`）时，使用 [assets/kb-core-files-templates.md](assets/kb-core-files-templates.md)。
- 初始化 `_热词表.md` 与 `_索引总表.md` 时，使用 [assets/hotwords-and-index-templates.md](assets/hotwords-and-index-templates.md)。
- 引导用户填写个人背景与高频人脉指纹时，使用 [assets/user-profile-template.md](assets/user-profile-template.md)。

## 5 步交互式安装向导

### Step 1：全自动环境体检

只读检查当前电脑环境，输出一张简洁的「环境体检表」：

1. **系统与运行环境**：识别 Windows 或 macOS，检查 Python / Node 是否可用。
2. **云端极米 MCP 检测（必查）**：检查本机 Codex / Antigravity / Claude 等配置中是否已接入并连通云端极米 MCP。若未检测到或未连通，**必须立刻停止推进**，用大白话分步引导用户配通并实测拉到至少 1 条记录后再继续。
3. **本机 AI 日志探测**：检查是否存在 Codex（`~/.codex/sessions/`）或 Antigravity（`~/.gemini/antigravity/brain/`）等本地会话日志目录，用于清洗时辅助识别 `[对AI]` 独白并纠偏专有名词。
4. **微信读取工具扫描（主动探测）**：扫描本机是否已装现成的微信读取/导出工具、CLI 或 Skill（如 WeFlow 等）。扫到则询问用户是否顺手接入；未扫到则明确说明“本次先用极米 + 本机 AI 双源跑通核心闭环，脚本预留微信扩展口”。
5. **知识库载体确认**：探测本机常见位置是否有 Obsidian 仓库，但**不擅自替用户拍板**，明确询问用户选择：已有 Obsidian 仓库、其他本地 Markdown 笔记目录，还是直接新建一个普通文件夹。

### Step 2：大白话问答，代填个人背景

参照 [assets/user-profile-template.md](assets/user-profile-template.md)，用自然对话一次向用户问 3 个问题，由 AI 代填并落盘为 `我的背景与常聊的人.md`：

1. 当前主营什么业务，最近 3 个月最关注哪 1～3 件事？
2. 平时几点起床、几点睡觉？（用于设定定时清洗时段）
3. 平时最常当面聊或打电话的 5～8 个人是谁？（称呼 + 关系 + 容易认出他的行业/城市/话题指纹）

### Step 3：建极简骨架（3 个根文件 + 4 个目录）并落盘核心规则

在用户选定的根目录 `<KB_ROOT>` 下建立以下极简结构，**必须包含 `AGENTS.md`、`index.md`、`log.md` 三大知识库核心文件**，且不擅自增建复杂分类目录或看板：

```text
<KB_ROOT>/
├── AGENTS.md                  # 总协作规则与路由宪章（拆自 assets/kb-core-files-templates.md）
├── index.md                   # 全库总导航与近期关注主线（拆自 assets/kb-core-files-templates.md）
├── log.md                     # 倒序变更流水与清洗自检台账（拆自 assets/kb-core-files-templates.md）
├── 0_极米原始逐字稿/          # 原始冷备（只进不改，YYYY-MM-DD_极米原始逐字稿.md）
├── 1_每日录音洁净版/          # 每日清洗产物（YYYY-MM-DD_清醒日录音洁净版.md）
│   ├── _索引总表.md           # 拆自 assets/hotwords-and-index-templates.md
│   └── _热词表.md             # 拆自 assets/hotwords-and-index-templates.md
├── 2_人物档案/                # 高频人物客观档案
└── _规则与配置/
    ├── 每日录音清洗规范.md     # 复制自 references/daily-cleaning-rules.md
    ├── 人物页规范与模板.md     # 复制自 references/person-profile-rules.md
    └── 我的背景与常聊的人.md   # Step 2 代填结果
```

### Step 4：按本机环境实现 3 个工程模块

根据当前操作系统和主力 AI 选择最稳、最好维护的实现方案，满足以下验收标准即可：

1. **云端极米 MCP 定时冷备（0 Token 后台增量同步）**
   - 动态读取本机云端极米 MCP 配置，用轻量脚本（推荐 Python 标准库或 Node）每 5～15 分钟通过系统原生定时机制（Windows 用任务计划程序，macOS 用 launchd）后台静默拉取。
   - **验收标准**：0 Token 消耗；每行格式为 `- [HH:MM:SS] \`[id:xxxxx]\` \`说话人\`：原文`；只进不改、按 ID 幂等去重；统一按北京时间（UTC+8）切天；失败时记录最后成功同步时间。
2. **同时间窗多源上下文拼图（只读辅助纠偏）**
   - 提供只读命令（如 `bundle --start "..." --end "..."`），拼出同一北京时间窗内的极米本地冷备切片、本机 Codex / Antigravity 指令轨迹（代码折叠、凭据自动脱敏）；若 Step 1 扫到微信工具且用户同意接入则一并拼入，否则静默跳过不报错。
3. **每日自动清洗触发与本地规则挂载**
   - 按用户作息配置每日自动清洗触发（Antigravity 定时自动化或系统定时任务调用 `codex exec`）；同时支持用户随时口头触发“洗一下今天录音”。
   - **省 Token 与防稀释**：非封口档新增有效原话不足 30 条自动跳过；单次新增超过 1,200 条按时间窗分片细读。

### Step 5：真机端到端验收

用用户当天或昨天的真实极米录音跑通一次完整闭环：

1. `0_极米原始逐字稿/` 成功落盘真实原话，且重复运行一次不产生重复行；
2. 按 [references/daily-cleaning-rules.md](references/daily-cleaning-rules.md) 生成当日 `清醒日录音洁净版.md`；
3. `_索引总表.md` 已新增当日条目，`log.md` 顶部已记录本次清洗与自检结果，如有新错词或高频人物已按 [references/person-profile-rules.md](references/person-profile-rules.md) 轻维护；
4. 确认 `AGENTS.md`、`index.md`、`log.md` 均已就位并完成清洗规范末尾的 5 题自检，向用户汇报生成路径与定时任务状态。

## 停止与安全边界

- 未检测到极米云端 MCP 或授权失败时，停下引导用户配通，不编造假数据。
- 涉及注册系统定时任务或修改用户已有目录前，先说明具体路径与动作并获确认。
- 严禁读取或外发未授权私密文件，严禁在脚本或文档中写入明文密钥、手机号、身份证号或银行卡号。
