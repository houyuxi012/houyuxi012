# GitHub 个人主页 README 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 用一份可公开展示、准确且易维护的 README 替换 GitHub 个人资料仓库中的默认模板。

**Architecture:** README 由语义化 Markdown 区块组成，核心内容完全静态；第三方统计卡片仅作为非关键补充。内容只引用已核验的公开资料和用户已批准的身份定位。

**Tech Stack:** GitHub Flavored Markdown、shields.io 静态徽章、github-readme-stats 公开图片端点。

## Global Constraints

- 不创建“精选开源项目”区块。
- 不展示个人敏感联系方式。
- 所有外链使用 HTTPS。
- 不引入 JavaScript、追踪代码、动态打字效果或来源不明的 SVG。
- 安全表述必须限制在合法授权与负责任披露范围。
- 第三方统计图不可用时，正文必须独立可读。

---

### Task 1: 编写并验证个人主页 README

**Files:**
- Modify: `README.md`
- Test: `README.md` 静态 Markdown 与外链格式检查

**Interfaces:**
- Consumes: 已批准的个人主页设计说明；公开 GitHub 用户资料中的姓名、个人站点、所在地与技术方向。
- Produces: 可由 GitHub 渲染的个人资料 README。

- [ ] **Step 1: 建立失败条件清单**

验证 README 不得包含 GitHub 默认模板标识、HTML 注释模板、`TODO`、`TBD` 和非 HTTPS 超链接：

```bash
rg -n 'Hi there|\*\*houyuxi012/houyuxi012\*\*|<!--|TODO|TBD|\]\(http://' README.md
```

预期：现有文件至少命中 `Hi there` 和默认模板标识，因此检查失败。

- [ ] **Step 2: 执行失败检查并记录基线**

运行：

```bash
rg -n 'Hi there|\*\*houyuxi012/houyuxi012\*\*|<!--|TODO|TBD|\]\(http://' README.md
```

预期：命中 GitHub 默认 README 文本。

- [ ] **Step 3: 以静态 Markdown 实现已批准的信息架构**

将 `README.md` 替换为以下六个明确区块：首屏、当前关注、写作与思考、技术能力、开源协作、GitHub 活动。只使用已核验的站点链接和技术描述；统计图 URL 使用 `https://github-readme-stats.vercel.app`。

- [ ] **Step 4: 执行静态验证**

运行：

```bash
rg -n 'Hi there|\*\*houyuxi012/houyuxi012\*\*|<!--|TODO|TBD|\]\(http://' README.md
rg -n '^#{1,3} ' README.md
rg -n 'https://(github\.com/houyuxi012|www\.houyuxi\.com|github-readme-stats\.vercel\.app|img\.shields\.io)' README.md
```

预期：第一条命令无输出并返回 1；标题与 HTTPS URL 检查输出对应区块和合法链接。

- [ ] **Step 5: 提交变更**

```bash
git add README.md docs/superpowers/specs/2026-08-11-github-profile-readme-design.md docs/superpowers/plans/2026-08-11-github-profile-readme.md
git commit -m "docs: add profile README"
```
