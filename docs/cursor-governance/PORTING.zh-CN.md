# 将本治理体系移植到任意仓库（泛化清单）

## 1. 可选重命名（非必须）

当前仓库为历史兼容保留了以下**路径与文件名**，Fork 到新产品后可按需重命名，并 **全局替换引用**：

| 当前 | 建议泛化名 | 影响范围 |
|------|------------|----------|
| `.cursor/skills/hajimi-dog/` | `.cursor/skills/agent-skills/` 或 `your-org-skills/` | `00_全局索引/SKILL.md`、`.mdc` 内所有技能路径、`skills_linter.py` 若写死路径则需同步 |
| `hajimidog-4plus1-swarm.mdc` | `4plus1-swarm.mdc` 等 | `.cursor/rules/`、全局索引、`12`/`16` 等所有锚点 |
| `hajimidog-legion.mdc` | `legion-mode.mdc` 等 | 军团技能 `18`–`20`、`hajimidog-legion.mdc` 自身引用 |

重命名后务必在仓库根执行：

`python .cursor/skills/hajimi-dog/skills_linter.py`（或你迁移后的脚本路径）

## 2. 领域技能（01 / 02）= 占位

`01_项目知识库`、`02_开发与执行` 下的正文可能是**某一具体产品**（固件、硬件引脚、特定前端栈等）。通用开源仓库建议：

- **删除**或 **清空改写** 为「本仓库架构 / 技术栈 / 测试约定」；
- 同步修改 `00_全局索引/SKILL.md` 中的链条描述，避免误导协作者。

## 3. `.cursor/swarm/` 中非通用文件

- `RECENT-DECISIONS.md`、`蜂群体系升级记录.md`：多为**本仓演进史**，可清空模板化或保留作示例。
- `douyin-skills*.md` 等：属**营销/口播示例**，非治理核心，可移出仓库或删除。

## 4. 外部技能包落位

默认约定外来包根路径（相对仓库根）：`_import_cursor_skills/cursor_skills/`  
若解压到别处，只需改 **桥接 SKILL** 与 **15 桥接索引** 中**同一行**路径说明。
