# Prompts README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 为公开的 `prompts` Skill 提供可直接阅读的中文 README，并推送至 GitHub。

**Architecture:** 新增根目录 Markdown 文件，作为仓库首页说明。内容只概述 Skill 的用途和调用方法；`SKILL.md` 继续是完整行为规则的唯一来源。

**Tech Stack:** Markdown、Git、GitHub CLI。

## Global Constraints

- 创建 `/Users/xiaosi/.codex/skills/prompts/README.md`。
- 内容必须与 `SKILL.md` 一致，不添加脚本、依赖、许可证或不存在的功能。
- 安装示例必须指向 `https://github.com/xiaosi-1/prompts`。
- 只提交 README 和本轮创建的流程文档。

---

### Task 1: 编写并发布 README

**Files:**
- Create: `/Users/xiaosi/.codex/skills/prompts/README.md`
- Test: `/Users/xiaosi/.codex/skills/prompts/README.md`

**Interfaces:**
- Consumes: `SKILL.md` 中的用途、默认骨架和调用名称 `$prompts`。
- Produces: GitHub 首页展示的中文使用说明。

- [ ] **Step 1: 创建 README**

写入标题与一句话定位、适用场景、安装命令、`$prompts` 调用示例、输出方法说明，以及指向 `SKILL.md` 的链接。

README 中的安装命令为：

    git clone https://github.com/xiaosi-1/prompts.git ~/.codex/skills/prompts

README 中应包含以下调用示例：

    $prompts 帮我为知识库资料整理写一条提示词，要求保留来源、区分事实与推断，并输出候选认知。

- [ ] **Step 2: 静态验证文档**

运行：

    rg -n 'https://github.com/xiaosi-1/prompts|\$prompts|\[TODO|\[TBD' README.md

预期：输出包含仓库 URL 和 `$prompts`，且不包含 `TODO` 或 `TBD`。

- [ ] **Step 3: 检查变更范围**

运行：

    git status -sb
    git diff --check
    git diff -- README.md

预期：README 无空白错误，且不涉及 `SKILL.md`。

- [ ] **Step 4: 提交并推送**

运行：

    git add README.md docs/superpowers/specs/2026-07-22-prompts-readme-design.md docs/superpowers/plans/2026-07-22-prompts-readme.md
    git commit -m "Add prompts README"
    git push origin main

预期：`main` 推送到 `https://github.com/xiaosi-1/prompts`，工作树干净。
