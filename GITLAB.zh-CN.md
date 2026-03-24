# 推送到 GitLab

## 1. 在 GitLab 新建空仓库

1. GitLab：**新建项目** → **创建空白项目**。
2. 项目名称示例：`cursor-governance-only`（可自定）。
3. **不要**勾选「使用 README 初始化」（本目录已有内容）。
4. 复制 SSH 或 HTTPS 远程地址，例如：
   - `git@gitlab.com:YOUR_GROUP/cursor-governance-only.git`
   - `https://gitlab.com/YOUR_GROUP/cursor-governance-only.git`

## 2. 在本目录首次推送

在 **`cursor-governance-only`** 根目录执行（将 `REMOTE_URL` 换成你的地址）：

```bash
git remote add origin REMOTE_URL
git branch -M main
git push -u origin main
```

若 GitLab 默认分支为 `master`，可改为：

```bash
git branch -M master
git push -u origin master
```

## 3. 作为「子目录」放进别的仓库（不用子模块）

直接把本目录下 **`.cursor`** 与 **`docs`** 复制到目标仓库根目录，合并提交即可（见根目录 `README.md`）。

## 4. 作为 Git **子模块**挂进父仓库

在**父仓库根目录**执行（路径按实际调整）：

```bash
git submodule add REMOTE_URL cursor-governance-only
git commit -m "Add cursor-governance-only as submodule"
git push
```

克隆带子模块的父仓库时：

```bash
git clone --recurse-submodules PARENT_REPO_URL
# 或克隆后：
git submodule update --init --recursive
```

更新子模块到远端最新：

```bash
cd cursor-governance-only
git pull origin main
cd ..
git add cursor-governance-only
git commit -m "Bump cursor-governance-only submodule"
```

## 5. 个人访问令牌（HTTPS）

若用 HTTPS 且需输入密码，GitLab 应使用 **Personal Access Token**（权限含 `write_repository`），而非账户登录密码。
