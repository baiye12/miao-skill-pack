# 推送到 GitHub

目标仓库建议名：`miao-skill-pack`  
作者账号：https://github.com/baiye12

> 当前工作目录生成位置：`D:\claude_rop\miao\skill-pack`  
> 本环境无法代替你完成 GitHub 登录与 `git push`，请在本机终端执行以下步骤。

## 1. 在 GitHub 创建空仓库

1. 打开 https://github.com/new
2. Repository name：`miao-skill-pack`
3. Description：`AI 视频制作与新媒体运营技能合集 — 名称/描述/GitHub链接/技能组工作流`
4. Public
5. **不要**勾选 Add README / .gitignore / license（本地已有）
6. Create repository

可选 Topics：`ai-agent` `skill` `claude` `short-video` `douyin` `skill-pack`

## 2. 本地初始化并推送

在 PowerShell 或 Git Bash：

```bash
cd D:\claude_rop\miao\skill-pack

git init
git add .
git commit -m "初始提交：MIAO 技能合集目录与技能组"

# 默认分支改为主流 main
git branch -M main

# 关联远程（HTTPS）
git remote add origin https://github.com/baiye12/miao-skill-pack.git

# 或 SSH
# git remote add origin git@github.com:baiye12/miao-skill-pack.git

git push -u origin main
```

## 3. 用 GitHub CLI（可选）

若已安装并登录 `gh`：

```bash
cd D:\claude_rop\miao\skill-pack

gh repo create baiye12/miao-skill-pack \
  --public \
  --source=. \
  --remote=origin \
  --description "AI 视频制作与新媒体运营技能合集 — 名称/描述/GitHub链接/技能组工作流" \
  --push
```

若目录尚未 `git init`：

```bash
cd D:\claude_rop\miao\skill-pack
git init
git add .
git commit -m "初始提交：MIAO 技能合集目录与技能组"
gh repo create baiye12/miao-skill-pack --public --source=. --remote=origin --push
```

## 4. 推送后检查

- 打开 https://github.com/baiye12/miao-skill-pack
- 确认 `README.md`、`CATALOG.md`、`owned/`、`skillsets/` 均可见
- 在仓库 About 中填 Homepage（可选）与 Topics

## 5. 后续更新

```bash
cd D:\claude_rop\miao\skill-pack
# 改完 catalog / skillsets 后
git add .
git commit -m "更新技能目录"
git push
```

## 6. 与独立技能仓库的关系

| 仓库 | 职责 |
|---|---|
| `baiye12/miao-skill-pack`（本仓库） | 合集索引、技能组、目录 JSON |
| `baiye12/ai-short-ad` 等 | 单个技能完整 `SKILL.md` 源码 |

合集仓库 **不复制** 各技能全文，只保留链接与摘要，避免多仓同步问题。新增自有技能时：

1. 先在独立仓库发布技能
2. 在本仓库 `owned/<name>/README.md` 与 `catalog.json` / `CATALOG.md` 增加条目
3. 如需并入技能组，编辑 `skillsets/*.md`

## 7. 可选：发布到 skills.sh

单个技能仓库（含根目录 `SKILL.md`）可用：

```bash
npx skills add baiye12/<skill-repo>
```

合集仓库本身是索引，一般不作为 `npx skills add` 的单一技能源；用户按 `owned/*` 或 `CATALOG.md` 逐个安装即可。
