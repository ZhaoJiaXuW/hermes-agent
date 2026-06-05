# WEAT Agent — AI 辅助开发规范

> 本文件约束 Claude Code、Cursor、Hermes 等所有 AI 编码工具在此项目中的行为。
> AI 工具必须先阅读本文件，再执行任何开发任务。

## 项目性质

这是一个基于 [hermes-agent](https://github.com/NousResearch/hermes-agent) 的**二次开发项目**，
代码主体来自上游，本仓库在此基础上进行定制开发。

## 仓库与分支

```
upstream → https://github.com/NousResearch/hermes-agent.git  (官方上游，只读)
origin   → https://github.com/ZhaoJiaXuW/hermes-agent.git   (我们的 fork)
```

| 分支 | 用途 | 规则 |
|------|------|------|
| `main` | 同步上游，禁止直接修改 | 只做 `git merge upstream/main` |
| `develop` | 集成分支，日常开发基准 | 所有功能分支从此切出，最终合回 |
| `feat/*` | 功能分支 | 命名：`feat/简短描述`，完成后删掉 |
| `fix/*` | 修复分支 | 命名：`fix/简短描述`，完成后删掉 |

**绝对禁止：**
- 在 `main` 上直接 commit
- force push 到 `main` 或 `develop`
- 修改 `.git` 配置或 remote 地址
- 删除或重命名上游已有的文件（除非有明确需求并在 commit 中说明理由）

## 同步上游

```bash
git fetch upstream
git checkout main
git merge upstream/main
git checkout develop
git merge main
# 如有冲突，逐文件解决，保留我们的定制逻辑
```

## 提交规范

使用 Conventional Commits 中文格式：

```
<type>(<scope>): <简短描述>

<body 可选>
```

type 取值：
- `feat`: 新功能
- `fix`: 修复
- `refactor`: 重构（不改变功能）
- `docs`: 文档
- `chore`: 构建/工具/依赖
- `style`: 格式调整（不影响逻辑）
- `test`: 测试
- `sync`: 同步上游更新

scope 可选，指出影响的模块：`agent`, `gateway`, `cli`, `tools`, `providers`, `plugins`, `skills` 等。

示例：
```
feat(tools): 添加自定义工具注册接口
fix(gateway): 修复 WebSocket 重连时消息丢失
sync: 同步上游 v0.15.1
```

## 代码风格

- Python：遵循 PEP 8，使用 `python3 -m py_compile` 检查语法
- 中文注释和文档字符串是允许的，但代码标识符（变量名、函数名、类名）必须用英文
- 每个新增/修改的文件顶部如有必要可加 `# WEAT: <说明>` 标注我们的改动
- 不要改变上游原有的代码风格和缩进方式

## 开发工作流

1. 从 `develop` 切出功能分支
2. 编写代码 + 测试
3. 运行 `python3 -m py_compile <改动文件>` 确保无语法错误
4. 如有测试套件，运行相关测试
5. 提交，遵循上述 commit 规范
6. 合并回 `develop`，推送 `origin`

## 冲突解决原则

当我们的定制代码与上游更新冲突时：
1. 优先保留上游的 bug fix 和安全修复
2. 保留我们的功能扩展
3. 如果两者都改了同一逻辑，需要理解双方意图后手动合并，不可盲目选择一方
4. 冲突解决后必须测试通过

## 文件归属标识

我们新增的文件（上游没有的）放在以下位置之一：
- 项目根目录新增独立模块
- `tools/` 下新增工具
- `plugins/` 下新增插件
- `gateway/platforms/` 下新增平台适配
- `skills/` 下新增技能

不要修改上游已有文件的核心逻辑，除非是扩展点（明确的 plugin hook、配置项等）。
如果必须修改上游文件，在改动处加注释说明原因：

```python
# WEAT-PATCH: <为什么修改这里，关联的 issue 或需求>
```

## 安全红线

- 不提交任何 API key、token、密码等敏感信息
- 不修改 `SECURITY.md`、`LICENSE` 等合规文件
- 不引入未审查的第三方依赖（新增依赖需在 commit 中说明理由）
- 不修改 `.github/workflows/` 下的 CI 配置，除非明确要求

## AI 工具行为约束

1. **先读后改**：修改任何文件前，先完整阅读相关上下文，理解上游的设计意图
2. **最小改动**：只改必要的部分，不做无关的重构或格式化
3. **保留上游注释**：不要删除上游的注释、docstring、type hint
4. **不改测试风格**：新增测试要和上游现有测试的风格保持一致
5. **说明理由**：每次改动在 commit message 中说明为什么改，不只是改了什么
6. **不自动 push**：AI 不应自动执行 `git push`，需要确认后再推送
7. **不修改本文件**：本文件的修改必须由人工确认
