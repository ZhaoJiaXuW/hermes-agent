# WEAT Agent 二次开发指南

> 本文件面向人类开发者，补充上游 CONTRIBUTING.md 中未覆盖的 fork 工作流。

## 仓库关系

```
NousResearch/hermes-agent  (upstream)  ──fork──▶  ZhaoJiaXuW/hermes-agent  (origin)
     │                                            │
     │  官方更新，只读                              │  我们的开发仓库
     ▼                                            ▼
   main 分支                                   main + develop + feat/* 分支
```

## 分支策略

- **main**: 严格跟踪 upstream/main，只做 `git merge upstream/main`，不直接 commit
- **develop**: 集成分支，所有功能最终合入此处
- **feat/xxx**: 功能分支，从 develop 切出，完成后合并回 develop 并删除
- **fix/xxx**: 修复分支，同上

## 同步上游

```bash
git fetch upstream
git checkout main
git merge upstream/main
git checkout develop
git merge main
# 有冲突时逐文件解决
git push origin main develop
```

## 提交规范

```
<type>(<scope>): <中文简述>

type: feat | fix | refactor | docs | chore | style | test | sync
scope: agent | gateway | cli | tools | providers | plugins | skills (可选)
```

## 改动标记

- 新增文件：正常开发即可
- 修改上游已有文件：在改动处加 `# WEAT-PATCH: 原因` 注释
- 新增依赖：在 commit message 中说明理由

## 开发环境

```bash
cd ~/code/weat-agent
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

## 测试

```bash
bash scripts/run_tests.sh
# 或针对单个模块
python3 -m pytest tests/<module>/ -v
```

## 常用命令

| 操作 | 命令 |
|------|------|
| 拉取上游最新 | `git fetch upstream` |
| 同步 main | `git checkout main && git merge upstream/main` |
| 合入开发 | `git checkout develop && git merge main` |
| 新建功能 | `git checkout -b feat/xxx develop` |
| 推送 | `git push origin develop` |
| 查看差异 | `git log upstream/main..develop --oneline` |
