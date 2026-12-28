# `opencli` 源材料获取与 Gemini Notebook 同步规范

抓取源材料时，仅针对用户明确提供的外部链接、视频、平台帖子或文档源调用 `opencli`；**绝不主动搜索用户未提供的外部资料**。

## 1. 命令发现（以本地 `opencli` 帮助为准）

不同站点的子命令和参数随 `opencli` 版本演进，先查询再调用，避免猜测参数：

```bash
# 查看可用站点适配器或按关键词筛选
opencli list <关键词>

# 获取某个站点适配器的全部命令与参数结构（推荐 JSON 结构化输出）
opencli <site> --help -f json
```

## 2. 抓取优先级策略

1. **优先使用站点专用适配器获取完整正文或字幕**：
   - 视频类优先拉取完整字幕/逐字稿与元信息（如 `opencli youtube transcript <url>`、`opencli youtube video <url>`、`opencli bilibili subtitle <bvid>`、`opencli bilibili video <bvid>`）；若平台同时提供官方分段摘要，仅作章节边界参考，绝不用摘要替代完整字幕。
   - 文章/社区/论文类优先使用对应站点适配器（如 `zhihu`、`arxiv`、`weixin`、`weread`、`github`、`medium`、`substack`、`wikipedia` 等）。
2. **通用网页回退**：无专用适配器时，使用 `opencli web read` 将目标页面导出为完整 Markdown（先用 `opencli web read --help -f json` 确认参数）。
3. **浏览器会话诊断**：若涉及需登录页面或桥接异常，可用 `opencli doctor` 或 `opencli auth status` 检查状态，需要用户登录时明确提示用户完成认证。

## 3. 长内容留存与自然切分

当抓取到的正文、字幕或讲稿较长时：

1. 将未经删改的原始文本保存至 `./sources/<编号或日期>-<源简称>.md`（或 `.txt` / `.json`），确保全程可溯源、可复查。
2. 按原课的**自然章节、概念边界或时间戳段落**切分阅读并对应生成一篇或多篇连续编号讲义，不要为凑单篇长度而压缩或略过原课论证。

## 4. 残缺与失败汇报协议

遇到以下任意情况时，**立即停止编造并直接向用户如实汇报**：

- `opencli` 命令报错、超时、反爬拦截或需要登录后才能查看完整内容；
- 视频无可用字幕，或仅能拿到简介/AI 总结而拿不到逐字稿；
- 网页正文被截断、付费墙遮挡或动态内容未完整加载；
- 原材料严重依赖图片、板书、幻灯片图表或扫描公式，而当前拉取结果仅含纯文本、丢失了关键视觉信息。

汇报时写明：
1. **已成功获取的部分**（起止位置或字段）；
2. **缺失或截断的部分**（具体缺哪些章节/图表/公式）；
3. **建议的补充方式**（例如请用户粘贴缺失片段、提供字幕文件、上传 PPT/PDF 或截图，或确认仅基于已获取范围先行整理）。

## 5. Gemini Notebook 伴学同步规范（可选）

仅在 `./0000-课程导航.md` 的 Frontmatter 中 `notebook` 字段已非空，或用户本轮明确要求绑定/同步至 Gemini Notebook（`notebook.google.com`）时执行；未启用时完全跳过。

1. **绑定与创建（`opencli notebooklm` 适配器）**：
   - 调用前可通过 `opencli notebooklm --help -f json` 核对当前版本参数。
   - **指定链接或 ID**：若用户提供了 Gemini Notebook URL 或 UUID，规范化为 `https://notebook.google.com/notebook/<uuid>` 写入 `./0000-课程导航.md` 的 `notebook` 字段。
   - **自动复用或新建**：若用户仅要求同步但未提供链接，先执行 `opencli notebooklm list` 查找是否存在与课程同名（或用户指定名称）的 Notebook；匹配则直接复用其 `url`，否则执行 `opencli notebooklm create "<课程名称>" --execute` 新建，并将返回的 `url` 写回 `./0000-课程导航.md` 的 `notebook` 字段。
2. **同步粒度与远端幂等补传**：
   - **仅上传定稿讲义**：默认只将 `./lessons/000x-<主题名>.md` 作为来源（Source）上传（除非用户显式点名额外同步某份 `./reference/<速查主题>.md`）。不上传未经整理的原始字幕，也不上传每轮动态改写的 `0000-课程导航.md` 与 `术语表.md`（`opencli notebooklm` 无删除/覆盖接口，重复上传动态文件会产生历史冗余副本）。
   - **按文件名去重与历史补齐**：先执行 `opencli notebooklm open <notebook>` 与 `opencli notebooklm source-list` 读取远端已有来源标题；对比本地 `./lessons/*.md` 文件名（同时兼容匹配带 `.md` 与不带 `.md` 后缀的 `title`），自动跳过已存在的讲义，仅对远端缺失的讲义逐一执行：
     ```bash
     opencli notebooklm add-source <notebook> --file ./lessons/000x-<主题名>.md --execute
     ```
     若用户在课程中途才首次绑定，该比对逻辑会自动把前序未同步的历史讲义一并补齐。
3. **本地优先与非阻塞降级**：
   - 必须在本地讲义、术语表、速查页与 `0000-课程导航.md` 全部写入落盘后，再执行远端同步。
   - 若执行 `opencli notebooklm` 时遇到未登录、浏览器会话过期或桥接异常，**绝不阻塞或回滚本地讲义交付**：如实告知本地讲义已完成，并提示用户执行 `opencli notebooklm login` 完成认证（下次同步时将自动检测并补传缺失讲义）。
