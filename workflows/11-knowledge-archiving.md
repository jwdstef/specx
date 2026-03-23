# 步骤11：知识归档

## 目标

将开发过程中的知识沉淀到知识库，更新技术规范。

## 输入

- PRD文档（步骤4输出）
- 执行计划（步骤5输出）
- 源代码（步骤7输出）
- 审查报告（步骤9输出）

## 归档内容

### 1. 更新知识库

根据功能所属模块，更新对应的知识库文档：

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

### 2. 更新技术规范

如果开发过程中发现技术规范需要补充或调整：

| 功能模块 | 技术规范文件 |
|----------|------------|
| IoT设备管理 | technical-specs/backend/aiot-cloud-iot.md |
| 管理前端 | technical-specs/frontend/aiot-cloud-ui.md |

**更新内容**：
- 新增编码规范
- 新增接口规范
- 新增数据库规范

### 3. 归档开发文档

将开发过程中的文档整理归档：

```
spec-workspace/
├── requirements/
│   └── YYYY-MM-DD-<feature>-requirement.md
├── designs/
│   └── YYYY-MM-DD-<feature>-design.md
├── prds/
│   └── <feature-name>/PRD.md
├── plans/
│   └── YYYY-MM-DD-<feature>-plan.md
└── reviews/
    ├── YYYY-MM-DD-<feature>-verification.md
    └── YYYY-MM-DD-<feature>-review.md
```

## 归档流程

### 1. 识别归档内容

根据PRD和执行计划，识别需要归档的内容：

- 新增的功能
- 新增的API
- 新增的数据表
- 新增的页面

### 2. 更新知识库

在对应模块的知识库文档中添加新内容：

```markdown
## 功能列表

### 新增：<功能名称>

**功能描述**：[描述]

**相关API**：
- GET /api/xxx
- POST /api/xxx

**数据表**：
- xxx_table

**前端页面**：
- views/xxx/index.vue
```

### 3. 更新技术规范

如有需要，更新技术规范文档：

```markdown
## 编码规范

### 新增：<规范项>

**规范说明**：[说明]

**示例代码**：
\`\`\`java
// 示例
\`\`\`
```

### 4. 生成归档报告

生成归档报告，记录归档内容：

```markdown
# 知识归档报告：<功能名称>

**日期**：202X-XX-XX

---

## 1. 归档内容

### 1.1 知识库更新

| 文件 | 更新内容 |
|------|----------|
| knowledge-base/modules/xxx.md | 新增功能XXX |

### 1.2 技术规范更新

| 文件 | 更新内容 |
|------|----------|
| technical-specs/backend/xxx.md | 新增编码规范XXX |

---

## 2. 归档清单

- [x] 知识库已更新
- [x] 技术规范已更新
- [x] 开发文档已归档
```

## 输出

- 知识库已更新
- 技术规范已更新（如需要）
- 归档报告已生成

## 完成

至此，完整的Spec编程研发流程已完成！
