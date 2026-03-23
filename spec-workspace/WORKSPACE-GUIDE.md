# Spec工作区使用指南

## 📚 快速导航

- [目录说明](#目录说明)
- [文件命名规范](#文件命名规范)
- [使用流程](#使用流程)
- [模板使用](#模板使用)
- [示例参考](#示例参考)

---

## 目录说明

### requirements/ - 需求分析文档
**用途**: 存放需求分析文档（步骤2输出）

**文件命名**: `YYYY-MM-DD-<feature>-requirement.md`

**内容包含**:
- 需求概述
- 用户场景
- 痛点分析
- 价值评估
- 需求清单

### designs/ - 设计文档
**用途**: 存放设计文档（步骤3输出）

**文件命名**: `YYYY-MM-DD-<feature>-design.md`

**内容包含**:
- 设计目标
- 交互设计
- 视觉设计
- 技术方案

### prds/ - PRD文档
**用途**: 存放PRD文档（步骤4输出）

**目录结构**: `<feature-name>/PRD.md`

**内容包含**:
- 用户旅程地图
- 用户故事
- 验收准则
- 接口需求
- 数据字典

### plans/ - 实施计划
**用途**: 存放实施计划（步骤5输出）

**文件命名**: `YYYY-MM-DD-<feature>-plan.md`

**内容包含**:
- 文件操作清单
- 任务分解
- 时间估算
- 风险评估

### reviews/ - 审查记录
**用途**: 存放代码审查记录（步骤9输出）

**文件命名**: `YYYY-MM-DD-<feature>-review.md`

**内容包含**:
- 审查清单
- 发现的问题
- 改进建议
- 审查结论

---

## 文件命名规范

### 时间格式
```
YYYY-MM-DD
```
示例: `2025-01-15`

### 功能名称
- 使用小写字母和连字符
- 简洁明了，不超过30个字符
- 示例: `device-alert`, `user-management`

### 完整示例
```
requirements/2025-01-15-device-alert-requirement.md
designs/2025-01-16-device-alert-design.md
prds/device-alert/PRD.md
plans/2025-01-17-device-alert-plan.md
reviews/2025-01-20-device-alert-review.md
```

---

## 使用流程

### 步骤1：创建需求文档（步骤2）
```bash
# 复制模板
cp spec-workspace/requirements/_template.md \
   spec-workspace/requirements/2025-01-15-device-alert-requirement.md

# 编辑内容
# 填写需求概述、用户场景、痛点分析等
```

### 步骤2：创建设计文档（步骤3）
```bash
# 复制模板
cp spec-workspace/designs/_template.md \
   spec-workspace/designs/2025-01-16-device-alert-design.md

# 编辑内容
# 填写设计目标、交互设计、技术方案等
```

### 步骤3：创建PRD文档（步骤4）
```bash
# 创建PRD目录
mkdir -p spec-workspace/prds/device-alert/attachments

# 复制模板
cp spec-workspace/prds/_template/PRD.md \
   spec-workspace/prds/device-alert/PRD.md

# 编辑内容
# 填写用户旅程、用户故事、验收准则等
```

### 步骤4：创建实施计划（步骤5）
```bash
# 复制模板
cp spec-workspace/plans/_template.md \
   spec-workspace/plans/2025-01-17-device-alert-plan.md

# 编辑内容
# 填写文件操作清单、任务分解、风险评估等
```

### 步骤5：创建审查记录（步骤9）
```bash
# 复制模板
cp spec-workspace/reviews/_template.md \
   spec-workspace/reviews/2025-01-20-device-alert-review.md

# 编辑内容
# 填写审查清单、发现的问题、审查结论等
```

---

## 模板使用

### 模板位置
- 需求分析模板: `spec-workspace/requirements/_template.md`
- 设计文档模板: `spec-workspace/designs/_template.md`
- PRD模板: `spec-workspace/prds/_template/PRD.md`
- 实施计划模板: `spec-workspace/plans/_template.md`
- 审查记录模板: `spec-workspace/reviews/_template.md`

### 模板特点
- ✅ 结构完整
- ✅ 内容详细
- ✅ 易于填写
- ✅ 格式统一

---

## 示例参考

### 完整示例
`spec-workspace/examples/device-alert/`

包含设备告警功能的完整文档：
1. 需求分析文档
2. 设计文档
3. PRD文档
4. 实施计划
5. 审查记录

### 学习建议
1. 先阅读模板，了解文档结构
2. 再阅读示例，了解如何填写
3. 对比模板和示例的差异
4. 根据实际项目调整内容

---

## 版本管理

### 提交策略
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

### 建议提交
- ✅ **必须提交**: PRD、实施计划
- 🔄 **建议提交**: 需求分析、设计文档
- ⚠️ **可选提交**: 审查记录

---

## 归档策略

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

---

## 常见问题

### Q1: 什么时候创建文档？
A: 每个步骤完成后立即创建对应的文档。

### Q2: 文档必须完全按照模板填写吗？
A: 不是，模板只是参考，可以根据实际情况调整。

### Q3: 所有文档都要提交到Git吗？
A: PRD和实施计划必须提交，其他文档建议提交。

### Q4: 如何查找历史文档？
A: 使用文件名中的日期和功能名称进行搜索。

### Q5: 文档可以归档吗？
A: 可以，建议按季度或按功能归档已完成的文档。

---

## 联系方式

如有问题，请联系：
- 文档规范：技术负责人
- 归档策略：项目经理
