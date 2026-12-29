# Learn with Obsidian Skill

一个可安装的 Agent Skill，用于在多轮会话中通过 `opencli` 获取用户指定课程或原始学习资料的完整内容，并整理为**自洽、教材级质量的 Obsidian Markdown 讲义笔记库**。

**🌟建议搭配 Gemini Notebook 使用🌟**：按需将课程库绑定至专属 Gemini Notebook（`notebook.google.com`）后，每讲定稿讲义可自动同步为云端来源，方便在 Gemini 中跨章节伴学追问与复习。

## 目录结构

```text
learn-with-obsidian/
├── README.md
└── skills/
    └── learn-with-obsidian/
        ├── SKILL.md                       # 核心技能指令与工作流
        └── references/
            ├── obsidian-templates.md      # 课程导航、讲义、术语表与 NOTES.md 模板
            └── opencli-workflow.md        # opencli 抓取、备份分片与 Gemini Notebook 同步规范
```

## 安装方式

### 方式一：使用 Skills CLI（推荐）

从 GitHub 一键全局安装：

```bash
npx skills add naivezip/learn-with-obsidian -g -y
```

或者从本地克隆目录安装：

```bash
npx skills add ./learn-with-obsidian -g -y
```

### 方式二：手动复制到对应 Agent 的 Skills 目录

将 `skills/learn-with-obsidian` 文件夹复制到以下任一目录：

- **通用 / 跨 Agent 全局目录**（Antigravity、Codex、Claude Code 等）：
  - Windows: `%USERPROFILE%\.agents\skills\learn-with-obsidian`
  - macOS / Linux: `~/.agents/skills/learn-with-obsidian`
- **仅当前项目生效**（项目根目录）：
  - `.agents/skills/learn-with-obsidian`

## 前置依赖

- 抓取外部链接/视频字幕需已安装并配置 `opencli`（确保终端可执行 `opencli --help`）。
- 如需同步讲义至 Gemini Notebook（`notebook.google.com`），建议 `opencli >= 2.2.0` 并提前完成浏览器登录认证（`opencli notebooklm login`）。
- 直接提供本地文档、讲稿、PPT/PDF 文本且不启用云端同步时无需额外工具。

## 使用示例

本技能默认设置 `disable-model-invocation: true`（不自动触发，零常驻上下文消耗）。在目标课程的 Obsidian 笔记库目录下启动对话，通过 `/learn-with-obsidian` 显式调用：

- 「`/learn-with-obsidian` 把这个视频整理成第 1 讲：`<课程链接>`」
- 「`/learn-with-obsidian` 继续整理下一章，我已经学过微积分但没学过线代，推导请展开写。」
- 「`/learn-with-obsidian` 把这份教材 PDF 第 3 章整理进当前课程库，并同步更新术语表和公式速查页。」
- 「`/learn-with-obsidian` 把这节课整理成讲义，并同步到 Gemini Notebook」（首次绑定后写入 `0000-课程导航.md`，后续新讲义自动续传）。
