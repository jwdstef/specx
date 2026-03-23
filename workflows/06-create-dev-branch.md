# 步骤6：创建开发分支

## 目标

使用Git Worktree创建隔离的开发环境，确保开发工作不影响主分支。

## 输入

- 执行计划（步骤5输出）
- 功能名称

## 分支命名规范

格式：`{type}/{feature|fix}/{简短描述}`

| 类型 | 前缀 | 示例 |
|------|------|------|
| 功能开发 | feature/ | feature/device-alert |
| Bug修复 | fix/ | fix/device-status |
| 文档更新 | docs/ | docs/api-document |
| 优化重构 | refactor/ | refactor/device-service |

**规则**：
- 使用小写字母
- 单词之间用连字符 `-` 分隔
- 描述简洁明了，不超过50个字符

## 操作流程

### 1. 检查当前状态

```bash
# 检查当前分支
git branch

# 检查未提交的更改
git status
```

### 2. 确定Worktree目录

优先级顺序：
1. 检查是否存在 `.worktrees/` 目录
2. 检查是否存在 `worktrees/` 目录
3. 检查 `CLAUDE.md` 中的配置
4. 询问用户选择

### 3. 创建Worktree

```bash
# 创建并切换到新分支
git worktree add .worktrees/<branch-name> -b <branch-name>

# 进入worktree目录
cd .worktrees/<branch-name>
```

### 4. 安装依赖

根据项目类型自动安装依赖：

```bash
# Node.js项目
npm install

# Java项目
mvn install

# Python项目
pip install -r requirements.txt
```

### 5. 验证环境

运行测试确保环境正常：

```bash
# 运行测试
npm test / mvn test / pytest
```

## 用户确认机制

创建分支前必须获得用户确认：

```
❓ 确认创建开发分支？

分支名称：feature/device-alert
基于分支：main
Worktree位置：.worktrees/feature/device-alert

操作：将创建并切换到新分支

请回复：
- [是/确认/OK] - 创建分支
- [否/取消] - 不创建，在当前分支开发
```

## 输出

- Git分支已创建
- Worktree环境已就绪
- 依赖已安装
- 测试通过

## 后续步骤

开发分支创建完成后，进入**步骤7：代码实现**
