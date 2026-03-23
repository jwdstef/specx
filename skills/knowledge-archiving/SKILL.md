---
name: knowledge-archiving
description: 将开发过程中的知识沉淀到知识库，更新技术规范
---

# 知识归档

## 何时使用

当开发完成后，需要将知识沉淀到知识库时使用。

## 执行步骤

### 1. 读取前置文档

**读取PRD文档**：
```
使用 readFile 读取 spec-workspace/prds/<feature-name>/PRD.md
```

**读取执行计划**：
```
使用 readFile 读取 spec-workspace/plans/YYYY-MM-DD-<feature>-plan.md
```

**读取审查报告**：
```
使用 readFile 读取 spec-workspace/reviews/YYYY-MM-DD-<feature>-review.md
```

### 2. 识别归档内容

根据PRD和执行计划，识别需要归档的内容：
- 新增的功能
- 新增的API
- 新增的数据表
- 新增的页面

### 3. 更新知识库

根据功能模块，更新对应的知识库文档：

| 功能模块 | 知识库文件 |
|----------|------------|
| 系统管理 | knowledge-base/modules/aiot-cloud-system.md |
| IoT设备管理 | knowledge-base/modules/aiot-cloud-iot.md |
| AI模型 | knowledge-base/modules/aiot-cloud-aimodel.md |
| 前端项目 | knowledge-base/modules/aiot-cloud-ui.md |

**更新内容**：
- 新增功能说明
- 新增API接口
- 新增数据库表
- 新增前端页面

**使用工具**：
```
使用 readFile 读取现有知识库文件
使用 strReplace 更新知识库文件
```

### 4. 更新技术规范

如果开发过程中发现技术规范需要补充或调整：

| 功能模块 | 技术规范文件 |
|----------|------------|
| IoT设备管理 | technical-specs/backend/aiot-cloud-iot.md |
| 管理前端 | technical-specs/frontend/aiot-cloud-ui.md |

**更新内容**：
- 新增编码规范
- 新增接口规范
- 新增数据库规范

**使用工具**：
```
使用 readFile 读取现有技术规范文件
使用 strReplace 更新技术规范文件
```

### 5. 生成归档报告

生成归档报告，记录归档内容：

**文件名**：`YYYY-MM-DD-<feature>-archiving.md`

**保存位置**：`spec-workspace/reviews/`

**使用工具**：
```
使用 fsWrite 创建归档报告文件
```

### 6. 报告内容

必须包含：
- 知识库更新内容
- 技术规范更新内容
- 归档清单

## 输出

- 知识库已更新
- 技术规范已更新（如需要）
- 归档报告已生成

## 注意事项

1. 知识库更新要准确反映新增功能
2. 技术规范更新要具体、可执行
3. 归档报告要完整记录所有更新
4. 遵循workflows/11-knowledge-archiving.md定义的格式