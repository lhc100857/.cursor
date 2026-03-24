# Cursor 治理精简包（无领域工程技能）

本目录是从主仓库拆出的 **蜂群（4+1）+ 军团（L3）+ 外部技能包桥接 + 落盘/多窗口模板**，**不包含** `01_项目知识库`、`02_开发与执行` 等具体工程项目技能。

## 目录结构

```
.cursor/
  rules/                    # hajimidog-4plus1-swarm.mdc、hajimidog-legion.mdc
  skills/
    external-cursor-pack-bridge/
    hajimi-dog/
      00_全局索引/SKILL.md  # 已去掉 01/02 条目，仅元规则 + 军团 + 桥接
      03_AI行为准则/        # 全部治理向技能（无 md借鉴 子目录）
      skills_linter.py
  swarm/                    # 落盘、decisions 模板、multi-window（已去掉口播示例等）
docs/cursor-governance/     # 桥接文档镜像与 PORTING 说明
```

## 接入任意仓库

1. 将本目录下 `.cursor` 与 `docs` **合并**到目标仓库根（或只复制 `.cursor`）。
2. 在目标仓库自建 **`01_项目知识库` / `02_开发与执行`**（可选），并在 **`00_全局索引/SKILL.md`** 中补链。
3. 在仓库根执行：`python .cursor/skills/hajimi-dog/skills_linter.py`。

详见 `docs/cursor-governance/PORTING.zh-CN.md`。

## 推送到 GitLab

已在本目录执行 `git init` 与首次提交。接下来在 GitLab 建空仓库后，按 **`GITLAB.zh-CN.md`** 添加 `remote` 并 `git push`；可选 **子模块** 或 **整目录复制** 接入父项目。
