---
name: requirement-insight
description: 进行需求洞察分析，输出需求分析报告
---

# 需求洞察

## 何时使用

当需要深入分析用户需求、识别痛点、评估需求价值时使用。

## 执行步骤

### 1. 读取前置文档

**读取技术调研报告**：
```
使用 readFile 读取 spec-workspace/requirements/YYYY-MM-DD-<feature>-research.md
```

### 2. 分析用户需求

从用户输入和技术调研中提取：
- 目标用户画像
- 用户场景
- 用户任务流程
- 期望与诉求

### 3. 识别痛点

分析：
- 当前痛点
- 痛点频率与严重程度
- 痛点根本原因
- 解决优先级

### 4. 评估价值

评估：
- 业务价值
- 用户价值
- 技术实现价值
- ROI预估

### 5. 生成需求分析报告

按照workflows/02-requirement-insight.md定义的格式生成报告。

**文件名**：`YYYY-MM-DD-<feature>-requirement.md`

**保存位置**：`spec-workspace/requirements/`

**使用工具**：
```
使用 fsWrite 创建报告文件
```

### 6. 报告内容

必须包含：
- 需求概述
- 用户场景（至少2个）
- 痛点分析表
- 价值评估
- 需求清单（核心需求、扩展需求、非需求）
- 风险与约束

## 输出

- 需求分析报告（Markdown格式）
- 保存在 spec-workspace/requirements/ 目录

## 注意事项

1. 场景还原要具体，包含触发条件、用户行为、期望结果
2. 痛点分析要量化，标注频率和严重度
3. 需求清单要明确区分核心需求和扩展需求
4. 风险评估要全面，包含技术风险和业务风险
5. 遵循workflows/02-requirement-insight.md定义的格式
