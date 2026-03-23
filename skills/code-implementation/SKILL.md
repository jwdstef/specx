---
name: code-implementation
description: 使用TDD方式实现代码
---

# 代码实现

## 何时使用

当需要根据执行计划实现代码时使用。

## 执行步骤

### 1. 读取前置文档

**读取执行计划**：
```
使用 readFile 读取 spec-workspace/plans/YYYY-MM-DD-<feature>-plan.md
```

**读取技术规范**：
```
使用 readFile 读取 technical-specs/backend/aiot-cloud-*.md
使用 readFile 读取 technical-specs/frontend/aiot-cloud-*.md
```

### 2. TDD开发流程

按照TDD方式开发：

**Red**：先写失败的测试
```bash
# 编写测试用例
# 运行测试，确认失败
npm test / mvn test
```

**Green**：写最少的代码让测试通过
```bash
# 编写实现代码
# 运行测试，确认通过
npm test / mvn test
```

**Refactor**：重构优化
```bash
# 重构代码
# 运行测试，确认通过
npm test / mvn test
```

### 3. 按任务实现

按照执行计划中的任务分解，依次实现：

**阶段1：基础架构**
- 创建数据库表
- 创建实体类
- 创建Mapper接口
- 编写单元测试

**阶段2：核心功能**
- 创建Service接口和实现
- 编写Service单元测试
- 创建Controller
- 编写Controller单元测试

**阶段3：前端实现**
- 创建API接口文件
- 创建页面组件
- 实现业务逻辑
- 编写组件测试

### 4. 遵循技术规范

严格遵循技术规范文档中的要求：
- 包结构
- 命名规范
- 代码规范
- 接口规范

### 5. 代码提交

按照规范提交代码：

```bash
# 添加文件
git add .

# 提交
git commit -m "feat(<scope>): <subject>

<body>

<footer>"
```

提交类型：
- feat: 新功能
- fix: Bug修复
- docs: 文档更新
- style: 代码格式
- refactor: 重构
- test: 测试
- chore: 构建/工具

### 6. 自我审查

每完成一个任务后，进行自我审查：
- [ ] 代码符合技术规范
- [ ] 单元测试已编写且通过
- [ ] 代码已提交到Git
- [ ] 提交信息清晰明确

## 输出

- 源代码（已提交到Git）
- 单元测试（测试通过）
- 提交记录（符合规范）

## 注意事项

1. 严格遵循TDD流程：Red → Green → Refactor
2. 每个任务完成后必须提交代码
3. 提交信息必须符合规范
4. 遵循技术规范文档的要求
5. 单元测试覆盖率 ≥ 80%