# Spec工作区 (Spec Workspace)

## 📚 目录说明

本目录用于存放开发过程中产生的所有文档，包括需求分析、设计文档、PRD、实施计划、审查记录等。

## 📁 目录结构

```
spec-workspace/
├── requirements/     # 需求分析文档（步骤2输出）
├── designs/          # 设计文档（步骤3输出）
├── prds/             # PRD文档（步骤4输出）
├── plans/            # 实施计划（步骤5输出）
└── reviews/          # 审查记录（步骤9输出）
```

## 🎯 使用场景

### 1. 需求分析阶段（步骤2）
输出到: `requirements/YYYY-MM-DD-<feature>-requirement.md`

**内容包含**:
- 需求概述
- 用户场景
- 痛点分析
- 价值评估
- 需求清单

### 2. 设计探索阶段（步骤3）
输出到: `designs/YYYY-MM-DD-<feature>-design.md`

**内容包含**:
- 设计目标
- 交互设计
- 视觉设计
- 技术方案

### 3. PRD撰写阶段（步骤4）
输出到: `prds/<feature-name>/PRD.md`

**内容包含**:
- 用户旅程地图
- 用户故事
- 验收准则
- 接口需求
- 数据字典

### 4. 实施计划阶段（步骤5）
输出到: `plans/YYYY-MM-DD-<feature>-plan.md`

**内容包含**:
- 文件操作清单
- 任务分解
- 时间估算
- 风险评估

### 5. 代码审查阶段（步骤9）
输出到: `reviews/YYYY-MM-DD-<feature>-review.md`

**内容包含**:
- 审查清单
- 发现的问题
- 改进建议
- 审查结论

## 📝 文件命名规范

### 时间格式
```
YYYY-MM-DD
```
示例: `2025-01-15`

### 功能名称
- 使用小写字母和连字符
- 简洁明了，不超过30个字符
- 示例: `device-alert`, `user-management`

### 完整文件名示例
```
requirements/2025-01-15-device-alert-requirement.md
designs/2025-01-16-device-alert-design.md
prds/device-alert/PRD.md
plans/2025-01-17-device-alert-plan.md
reviews/2025-01-20-device-alert-review.md
```

## 🔍 快速查找

### 查找需求文档
```bash
# 查找设备告警的需求文档
ls spec-workspace/requirements/*device-alert*

# 查看最新的需求文档
ls -lt spec-workspace/requirements/ | head -5
```

### 查找PRD文档
```bash
# 查找设备告警的PRD
cat spec-workspace/prds/device-alert/PRD.md

# 列出所有PRD
ls spec-workspace/prds/
```

### 查找实施计划
```bash
# 查找设备告警的实施计划
ls spec-workspace/plans/*device-alert*
```

## 📦 版本管理

### 提交到Git
```bash
# 提交PRD和实施计划（重要文档）
git add spec-workspace/prds/device-alert/
git add spec-workspace/plans/2025-01-17-device-alert-plan.md
git commit -m "docs: 添加设备告警功能的PRD和实施计划"

# 其他文档可选择性提交
git add spec-workspace/requirements/
git add spec-workspace/designs/
git commit -m "docs: 添加设备告警功能的需求和设计文档"
```

### 建议提交策略
- ✅ **必须提交**: PRD、实施计划
- 🔄 **建议提交**: 需求分析、设计文档
- ⚠️ **可选提交**: 审查记录（可能包含敏感信息）

## 🗂️ 归档策略

### 按季度归档
```bash
# 创建归档目录
mkdir -p spec-workspace/archive/2025-Q1/

# 移动已完成的文档
mv spec-workspace/requirements/2025-01-* spec-workspace/archive/2025-Q1/
mv spec-workspace/designs/2025-01-* spec-workspace/archive/2025-Q1/
```

### 按功能归档
```bash
# 创建功能归档目录
mkdir -p spec-workspace/archive/device-alert/

# 移动相关文档
mv spec-workspace/requirements/*device-alert* spec-workspace/archive/device-alert/
mv spec-workspace/designs/*device-alert* spec-workspace/archive/device-alert/
mv spec-workspace/plans/*device-alert* spec-workspace/archive/device-alert/
```

## ⚠️ 注意事项

1. **及时创建** - 每个阶段完成后立即创建文档
2. **规范命名** - 严格遵循命名规范
3. **内容完整** - 确保文档内容完整准确
4. **版本管理** - 重要文档提交到Git
5. **定期归档** - 定期归档已完成的文档

## 🚀 快速开始

### 创建新功能的文档
```bash
# 设置功能名称和日期
FEATURE="device-alert"
DATE=$(date +%Y-%m-%d)

# 创建需求文档
cp spec-workspace/requirements/_template.md \
   spec-workspace/requirements/${DATE}-${FEATURE}-requirement.md

# 创建设计文档
cp spec-workspace/designs/_template.md \
   spec-workspace/designs/${DATE}-${FEATURE}-design.md

# 创建PRD目录
mkdir -p spec-workspace/prds/${FEATURE}/attachments
cp spec-workspace/prds/_template/PRD.md \
   spec-workspace/prds/${FEATURE}/PRD.md

# 创建实施计划
cp spec-workspace/plans/_template.md \
   spec-workspace/plans/${DATE}-${FEATURE}-plan.md
```

## 📞 联系方式

如有问题，请联系：
- 文档规范：技术负责人
- 归档策略：项目经理
