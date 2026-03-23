---
name: implementation-planning
description: 生成可执行的实施计划，明确文件操作清单和任务分解
---

# 实施计划

## 何时使用

当需要根据PRD生成可执行的代码实现计划时使用。

## 执行步骤

### 1. 读取前置文档

**读取PRD文档**：
```
使用 readFile 读取 spec-workspace/prds/<feature-name>/PRD.md
```

**读取技术规范**：
```
使用 readFile 读取 technical-specs/backend/aiot-cloud-*.md
使用 readFile 读取 technical-specs/frontend/aiot-cloud-*.md
```

### 2. 分析文件操作需求

根据PRD中的功能需求，分析需要：
- 创建的文件（新建功能）
- 扩展的文件（复用现有功能）
- 调整的文件（修改现有功能）
- 删除的文件（如有）

### 3. 任务分解（WBS）

将功能分解为可执行的任务：
- 每个任务工作量 ≤ 2天
- 任务可独立验证
- 任务有明确的输入和输出

### 4. 风险评估

识别AI代码操作的风险：
- 🔴 高风险：影响范围大，可能导致系统崩溃
- 🟡 中风险：影响范围中等，可能导致功能异常
- 🟢 低风险：影响范围小，一般不会造成严重问题

### 5. 生成执行计划

按照workflows/05-implementation-planning.md定义的格式生成文档。

**文件名**：`YYYY-MM-DD-<feature>-plan.md`

**保存位置**：`spec-workspace/plans/`

**使用工具**：
```
使用 fsWrite 创建执行计划文件
```

### 6. 计划内容

必须包含：
- 概述（目标、范围）
- 文件操作清单（创建、扩展、调整、删除）
- 任务分解（WBS）
- 风险评估（高/中/低风险）
- 技术规范遵循说明
- 时间估算

### 7. 用户确认

生成执行计划后，向用户请求确认：

```
📋 已生成执行计划，请确认：

文件位置：spec-workspace/plans/YYYY-MM-DD-<feature>-plan.md

包含内容：
- 文件操作清单：X个文件
- 任务分解：X个任务
- 预计工期：X天

请回复：
- [确认/通过] - 确认计划，开始开发
- [需要修改] - 指出需要修改的部分
```

## 输出

- 执行计划文档（Markdown格式）
- 保存在 spec-workspace/plans/ 目录

## 注意事项

1. 文件操作清单要具体，包含完整路径
2. 任务分解要细化到可执行的粒度
3. 风险评估要全面，标注风险等级
4. 技术规范遵循说明要明确引用规范文件
5. 遵循workflows/05-implementation-planning.md定义的格式