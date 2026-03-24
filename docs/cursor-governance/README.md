# Cursor 治理体系 · 文档镜像（GitLab 友好）

本目录是 **`.cursor/` 内 Agent 技能与规则的人类可读镜像与移植说明`**，便于在 GitLab 网页上直接浏览，而不依赖 Cursor 的 SKILL 发现机制。

> 若你从 **`cursor-governance-only/`** 精简包获得本目录：该包**不含** `01_项目知识库` / `02_开发与执行`；见包根目录 `README.md`。

## 目录

| 路径 | 说明 |
|------|------|
| [external-pack-bridge/README.md](./external-pack-bridge/README.md) | 外部 `cursor_skills` 包桥接：原则、落位路径、与蜂群规则的关系 |
| [external-pack-bridge/SKILL.md](./external-pack-bridge/SKILL.md) | 与 `.cursor/skills/external-cursor-pack-bridge/SKILL.md` 内容对齐（泛化版） |
| [external-pack-bridge/15-外部技能包桥接索引.md](./external-pack-bridge/15-外部技能包桥接索引.md) | 与 `03_AI行为准则/15_外部Cursor技能包桥接索引.md` 对齐（泛化版） |
| [PORTING.zh-CN.md](./PORTING.zh-CN.md) | Fork 后如何改目录名、规则文件名与领域技能占位 |

## 与 `.cursor` 的关系

- **运行时**：Cursor Agent 仍以 `.cursor/skills/` 与 `.cursor/rules/` 为准。
- **本目录**：同源内容的**泛化表述副本** + 移植说明；若二者冲突，以仓库内 **`.mdc` 强制条款** 为准。
