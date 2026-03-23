---
name: technical-research
description: 进行技术调研，输出技术调研报告
---

# 技术调研

## 何时使用

当需要调研新技术方案、进行竞品分析、评估技术可行性时使用。

## 执行步骤

### 1. 理解调研需求

从用户输入中提取：
- 调研主题
- 调研目的
- 调研范围

### 2. 进行技术调研

使用以下工具：

**搜索技术资料**：
```
使用 remote_web_search 搜索相关技术文章、文档
```

**获取技术文档**：
```
使用 webFetch 获取特定技术文档内容
```

**分析现有代码**：
```
使用 readCode 分析现有技术实现
```

### 3. 生成调研报告

按照workflows/01-technical-research.md定义的格式生成报告。

**文件名**：`YYYY-MM-DD-<feature>-research.md`

**保存位置**：`spec-workspace/requirements/`

**使用工具**：
```
使用 fsWrite 创建报告文件
```

### 4. 报告内容

必须包含：
- 调研背景
- 技术方案分析（至少2个方案）
- 竞品分析（如适用）
- 技术可行性评估
- 结论与建议

## 输出

- 技术调研报告（Markdown格式）
- 保存在 spec-workspace/requirements/ 目录

## 注意事项

1. 调研要全面，至少分析2个技术方案
2. 竞品分析要客观，列出优缺点
3. 可行性评估要结合项目实际情况
4. 结论要明确，给出推荐方案
5. 遵循workflows/01-technical-research.md定义的格式
