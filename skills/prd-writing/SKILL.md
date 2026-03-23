---
name: prd-writing
description: 采用故事驱动方式撰写PRD文档
---

# PRD编写

## 何时使用

当需要生成产品需求文档（PRD）时使用。

## 执行步骤

### 1. 读取前置文档

**读取需求分析报告**：
```
使用 readFile 读取 spec-workspace/requirements/YYYY-MM-DD-<feature>-requirement.md
```

**读取设计方案**：
```
使用 readFile 读取 spec-workspace/designs/YYYY-MM-DD-<feature>-design.md
```

### 2. 知识库检查（必须）

**检查现有功能**：
```
使用 readFile 读取 knowledge-base/modules/aiot-cloud-*.md
```

根据功能模块选择对应的知识库文件：
- IoT设备管理 → knowledge-base/modules/aiot-cloud-iot.md
- 系统管理 → knowledge-base/modules/aiot-cloud-system.md
- AI模型 → knowledge-base/modules/aiot-cloud-aimodel.md
- 前端项目 → knowledge-base/modules/aiot-cloud-ui.md

### 3. 技术规范检查（必须）

**检查技术规范**：
```
使用 readFile 读取 technical-specs/backend/aiot-cloud-*.md
使用 readFile 读取 technical-specs/frontend/aiot-cloud-*.md
```

### 4. 生成PRD文档

按照workflows/04-prd-writing.md定义的格式生成文档。

**文件名**：`PRD.md`

**保存位置**：`spec-workspace/prds/<feature-name>/`

**使用工具**：
```
使用 fsWrite 创建PRD文件
使用 listDirectory 确保目录存在
```

### 5. PRD内容

必须包含：
- 文档概述
- 用户旅程地图
- 现有功能复用分析
- 用户故事地图
- 用户故事详情（故事模板、验收准则、业务流程、线框图）
- 详细功能说明
- 非功能需求
- 接口需求
- 数据字典
- 技术规范检查结果

### 6. 用户确认

生成PRD后，向用户请求确认：

```
📄 已生成PRD文档，请确认：

文件位置：spec-workspace/prds/<feature-name>/PRD.md

包含内容：
- 用户故事：X个
- 验收准则：X个
- 流程图：X张
- 线框图：X张

请回复：
- [确认/通过] - 确认文档，进入下一步
- [需要修改] - 指出需要修改的部分
```

## 输出

- PRD文档（Markdown格式）
- 保存在 spec-workspace/prds/<feature-name>/ 目录

## 注意事项

1. 知识库检查是必须步骤，必须在PRD中体现复用分析
2. 技术规范检查是必须步骤，如不存在要标记"待补充"
3. 用户故事必须使用故事驱动模板
4. 验收准则要具体、可验证
5. 遵循workflows/04-prd-writing.md定义的格式