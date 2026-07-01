---
type: tool-guide
title: Codex + NotebookLM + Obsidian Research Pipeline 使用指南
created: 2026-07-01
status: active
tags:
  - Codex
  - NotebookLM
  - Obsidian
  - research-pipeline
  - 本机工具
---

# Codex + NotebookLM + Obsidian Research Pipeline 使用指南

这套系统的核心分工：

- **NotebookLM**：负责读取资料，尤其是 YouTube、网页、PDF、Google Docs、Google Drive 文件。
- **Codex**：负责规划研究、整理本地资料、设计提示词、校验输出、转成结构化 Markdown。
- **Google Drive**：作为本地资料进入 NotebookLM 的中转区。
- **Obsidian**：作为长期知识库，保存可复用的结论、来源索引、研究报告和后续问题。

一句话记忆：

> 让 NotebookLM 帮你读全，让 Codex 帮你想清楚，让 Obsidian 帮你记得住。

## 1. 开始研究前，先写 Research Brief

不要一开始就堆资料。先让 Codex 帮你写清楚：

- 这次到底要回答什么问题？
- 研究结果准备用在哪里？
- 包括什么，不包括什么？
- 哪些资料应该交给 NotebookLM？
- 哪些本地资料要先整理到 Google Drive？
- 最终希望得到什么格式的输出？

推荐从仓库模板开始：

```text
templates/research-brief.md
```

## 2. 所有资料都要进 Source Index

每个来源都要记录，不要只保存链接。

至少记录：

- 来源标题
- 类型：YouTube / Web / PDF / Google Docs / 本地笔记
- 位置：URL、Drive 路径或本地路径
- 为什么纳入
- 可信度：high / medium / low
- 可能问题：过时、单一来源、立场偏差、缺少原始出处

模板位置：

```text
templates/source-index.md
```

这个文件是研究的证据账本。以后判断结论强弱，优先看它。

## 3. 资料入口优先交给 NotebookLM

Codex 不适合硬抓 YouTube 和复杂网页。遇到以下资料，优先让 NotebookLM 读取：

- YouTube 视频
- 公开网页
- PDF
- Google Docs
- Google Drive 文件
- 能直接添加到 NotebookLM 的外部来源

Codex 的工作不是替 NotebookLM 抓网页，而是：

- 设计研究问题
- 整理本地资料
- 生成 NotebookLM 分析提示词
- 检查 NotebookLM 输出是否有证据
- 把输出转成 Obsidian 知识

## 4. 本地资料先清洗，再放 Google Drive

本地资料进入 NotebookLM 的推荐路径：

```text
本地资料 -> Codex 清洗/整理 -> Google Drive -> NotebookLM
```

上传前检查：

- 有没有密钥、token、cookie、账号信息
- 有没有客户信息或私密身份信息
- 有没有不相关的私人笔记
- 文件名是否清楚
- 是否需要先转成 Markdown、PDF 或 Google Docs 更友好的格式

推荐 Drive 目录：

```text
AI-Research/YYYY-MM-DD-topic-slug/
  00-brief/
    research-brief.md
    source-index.md
  10-local-sources/
  20-notebooklm-exports/
  30-final/
```

## 5. NotebookLM 提问要结构化

不要只问：

> 帮我分析一下。

应该要求 NotebookLM 输出固定结构：

- Executive Summary
- Evidence Table
- Consensus
- Disagreements
- Weak Claims
- Missing Sources
- Follow-Up Questions
- Suggested Synthesis Structure

模板位置：

```text
templates/notebooklm-analysis-prompt.md
```

## 6. NotebookLM 输出不要直接当最终结论

NotebookLM 是分析室，不是最终知识库。

NotebookLM 输出后，让 Codex 做二次整理：

- 删除空泛总结
- 标记证据来源
- 区分事实、判断、假设、待验证问题
- 找出弱证据和单一来源结论
- 把结论转成 Obsidian Markdown
- 提取可复用 claim

Obsidian synthesis 模板：

```text
templates/obsidian-synthesis.md
```

## 7. 只有可复用判断才建 Claim Note

不要把每句话都拆成 claim。只有未来可能反复使用的判断，才建独立 claim note。

适合建 claim 的内容：

- 可用于文章论证的判断
- 技术选型依据
- 市场趋势判断
- 研究方法原则
- 长期主题中的稳定结论

每条 claim 至少包含：

- Claim
- Evidence
- Reasoning
- Limits
- Counterpoints
- Confidence
- Last Reviewed

模板位置：

```text
templates/claim-note.md
```

## 8. 长期主题用 Topic Map 管

对长期关注主题，不要只存一篇篇报告。用 topic map 管理：

- 研究历史
- 当前理解
- 重要 claim
- 仍然缺失的来源
- 下一步问题
- 需要持续观察的人、项目、产品、组织

适合长期维护的主题：

- AI Agent
- Codex 工作流
- NotebookLM 研究方法
- Obsidian 知识管理
- 本机工具链
- 文章选题与证据库

模板位置：

```text
templates/topic-map.md
```

## 9. 三种运行模式

### Quick Scan

适合判断一个主题值不值得深入。

- 5 到 10 个来源
- 1 个 NotebookLM notebook
- 1 篇 synthesis
- 3 到 5 个后续问题

### Deep Research

适合文章、产品判断、技术选型。

- 20 到 50 个来源
- 包含本地资料、YouTube、网页、PDF、Docs
- 必须有 evidence table
- 必须标记 weak claims 和 missing sources

### Living Topic

适合长期主题。

- 每次研究都回写 topic map
- claim note 会持续更新
- 下一轮研究先读 Obsidian 历史，再开 NotebookLM

## 10. 每轮研究结束时检查

一轮研究完成前，至少确认：

- 研究问题被回答了吗？
- 主要结论有来源支撑吗？
- 弱证据有没有标出来？
- 分歧有没有保留，而不是被抹平？
- 缺失来源有没有记录？
- 结果有没有进入 Obsidian？
- 下一轮问题有没有留下？

## 11. 推荐第一轮操作路径

```text
1. 打开 QUICKSTART.md
2. 复制 research-brief.md
3. 复制 source-index.md
4. 本地资料清洗后放入 Google Drive
5. 在 NotebookLM 添加 Drive / YouTube / Web / PDF / Docs 来源
6. 使用 notebooklm-analysis-prompt.md 提问
7. 导出 NotebookLM 输出
8. 让 Codex 转成 obsidian-synthesis.md
9. 只为可复用判断创建 claim-note.md
10. 如果是长期主题，更新 topic-map.md
```

快速开始文档：

```text
QUICKSTART.md
```

项目资源说明：

```text
PROJECT-RESOURCES.md
```

## 12. 公开发布前检查

如果要把研究框架或某次研究公开发布，先检查：

- 没有私有 Google Drive 链接
- 没有 NotebookLM 会话隐私内容
- 没有 Obsidian 私人笔记
- 没有 token、cookie、密钥、账号信息
- 没有客户资料或内部资料
- 每个公开结论都有来源依据

## 13. 最重要的使用原则

1. 先定义问题，再收集资料。
2. 让 NotebookLM 处理它擅长的 Google 生态资料入口。
3. 让 Codex 负责结构化、追问、校验和归档。
4. 让 Google Drive 只做中转，不做最终知识库。
5. 让 Obsidian 保存长期可复用的知识。
6. 不把 AI 输出当证据，证据只能来自可追溯来源。
7. 每轮研究都要留下下一轮问题。
