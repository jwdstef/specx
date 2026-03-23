---
name: finish-development
description: 完成开发工作，合并分支，清理环境
---

# 完成开发

## 何时使用

当代码审查通过后，需要完成开发工作时使用。

## 执行步骤

### 1. 验证测试

在合并前，再次运行所有测试：

```bash
# 运行测试
npm test / mvn test / pytest
```

**如果测试失败**：
- 停止合并流程
- 修复失败的测试
- 重新审查

### 2. 确定基础分支

```bash
# 确定基础分支
git merge-base HEAD main
```

### 3. 用户确认

向用户展示4个选项：

```
✅ 实现完成。请选择后续操作：

1. 合并回main分支（本地合并）
2. 推送并创建Pull Request
3. 保持分支不变（稍后处理）
4. 放弃本次开发（删除分支）

请选择：[1/2/3/4]
```

### 4. 执行选择

#### 选项1：合并回main

```bash
# 切换到main分支
git checkout main

# 拉取最新代码
git pull

# 合并开发分支
git merge feature/xxx

# 验证测试
npm test

# 如果测试通过，删除开发分支
git branch -d feature/xxx
```

#### 选项2：创建Pull Request

```bash
# 推送分支
git push -u origin feature/xxx

# 创建PR
gh pr create --title "feat: xxx" --body "..."
```

#### 选项3：保持分支

不做任何操作，保留分支和Worktree。

#### 选项4：放弃开发

**需要二次确认**：

```
⚠️ 警告：此操作将永久删除：
- 分支：feature/xxx
- 所有提交记录
- Worktree目录

请输入 'discard' 确认删除：
```

确认后：
```bash
# 切换到main分支
git checkout main

# 强制删除分支
git branch -D feature/xxx

# 删除Worktree
git worktree remove .worktrees/feature/xxx
```

### 5. 清理Worktree

对于选项1和4，需要清理Worktree：

```bash
# 检查是否在Worktree中
git worktree list

# 删除Worktree
git worktree remove <worktree-path>
```

## 输出

- 分支已合并（选项1）或PR已创建（选项2）
- Worktree已清理（选项1、4）
- 环境已恢复

## 注意事项

1. 合并前必须再次验证测试
2. 必须获得用户确认才能执行操作
3. 选项4需要二次确认
4. 完成后要清理Worktree（选项1、4）