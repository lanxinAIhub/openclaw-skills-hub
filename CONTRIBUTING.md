# 贡献指南

感谢您对 OpenClaw Skills Hub 的关注！欢迎提交新的 Skill 到本仓库。

---

## 📋 提交流程

### 1. Fork 仓库

点击 GitHub 页面右上角的 **Fork** 按钮，将仓库复制到您的 GitHub 账号下。

### 2. 创建 Skill 目录

在本地克隆您的 Fork 仓库后，创建以下结构：

```
skills/<your-skill-name>/
├── SKILL.md          # 必须：Skill 说明文件
├── scripts/          # 可选：辅助脚本
├── references/       # 可选：参考资料
└── assets/          # 可选：图片/图标等资源
```

### 3. 编写 SKILL.md

每个 Skill 必须包含一份 `SKILL.md`，格式如下：

```markdown
---
name: your-skill-name
description: 简短描述，控制在 100 字以内，说明 Skill 的核心功能和触发场景
---

# 技能名称

## 功能

详细描述技能提供的功能。

## 使用方式

说明如何使用该技能。

## 示例

提供使用示例。
```

**注意**：`name` 字段必须与目录名一致，且仅使用小写字母和连字符（`-`）。

### 4. 提交 Pull Request

- PR 标题格式：`feat: 添加 <技能名称> 技能`
- 在 PR 描述中说明：
  - Skill 解决了什么问题
  - 主要功能
  - 测试结果

---

## ✅ Skill 审核标准

提交前请确认以下事项：

| 检查项 | 要求 |
|--------|------|
| SKILL.md 完整性 | 包含 `name`、`description` 和功能说明 |
| 命名规范 | 目录名和 name 字段一致，小写+连字符 |
| 实用性 | 技能有真实使用场景 |
| 安全性 | 不包含敏感信息、硬编码密钥 |
| 依赖说明 | 明确说明外部依赖（如 CLI 工具、API Key） |

---

## 🐛 发现问题？

如果您发现现有 Skill 有问题，请提交 Issue，并注明：

- Skill 名称
- 问题描述
- 期望行为

---

## 📌 分类建议

如果您不确定将 Skill 放到哪个分类，请参考 README.md 中的分类目录，选择最接近的类别，或在 PR 中注明建议的分类。
