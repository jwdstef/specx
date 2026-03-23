---
name: design-exploration
description: 进行交互设计、视觉设计和技术方案设计
---

# 设计探索

## 何时使用

当需要完成产品的交互设计、视觉设计和技术方案设计时使用。

## 执行步骤

### 1. 读取前置文档

**读取需求分析报告**：
```
使用 readFile 读取 spec-workspace/requirements/YYYY-MM-DD-<feature>-requirement.md
```

**读取技术调研报告**：
```
使用 readFile 读取 spec-workspace/requirements/YYYY-MM-DD-<feature>-research.md
```

### 2. 进行交互设计

设计：
- 信息架构
- 页面流程
- 交互模式
- 异常流程

### 3. 进行视觉设计

设计：
- 设计风格
- 色彩与排版
- 组件设计
- 响应式适配

### 4. 进行技术方案设计

设计：
- 系统架构
- 数据模型
- 接口设计
- 技术选型

### 5. 生成设计方案

按照workflows/03-design-exploration.md定义的格式生成文档。

**文件名**：`YYYY-MM-DD-<feature>-design.md`

**保存位置**：`spec-workspace/designs/`

**使用工具**：
```
使用 fsWrite 创建设计方案文件
```

### 6. 设计内容

必须包含：
- 设计目标
- 交互设计（信息架构、页面流程、交互模式、异常处理）
- 视觉设计（设计风格、组件设计）
- 技术方案（系统架构、数据模型、接口设计）
- 设计评审要点

## 输出

- 设计方案文档（Markdown格式）
- 保存在 spec-workspace/designs/ 目录

## 注意事项

1. 页面流程使用Mermaid流程图表示
2. 交互模式要具体，包含用户操作和系统反馈
3. 技术方案要可执行，包含具体的实现方式
4. 遵循workflows/03-design-exploration.md定义的格式