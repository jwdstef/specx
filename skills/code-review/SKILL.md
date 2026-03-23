---
name: code-review
description: 通过SubAgent进行代码审查，确保代码质量和规范一致性
---

# 代码审查

## 何时使用

当代码实现和验证测试完成后，需要进行代码审查时使用。

## 执行步骤

### 1. 准备审查材料

```bash
# 获取Git提交范围
BASE_SHA=$(git rev-parse main)
HEAD_SHA=$(git rev-parse HEAD)

# 查看变更文件
git diff --name-only $BASE_SHA $HEAD_SHA
```

### 2. 读取前置文档

**读取验证报告**：
```
使用 readFile 读取 spec-workspace/reviews/YYYY-MM-DD-<feature>-verification.md
```

**读取PRD文档**：
```
使用 readFile 读取 spec-workspace/prds/<feature-name>/PRD.md
```

**读取执行计划**：
```
使用 readFile 读取 spec-workspace/plans/YYYY-MM-DD-<feature>-plan.md
```

### 3. 规范一致性审查

检查：
- [ ] 代码符合技术规范
- [ ] 命名符合规范
- [ ] 目录结构符合规范
- 接口设计符合规范

### 4. 代码质量审查

检查：
- [ ] 代码可读性良好
- [ ] 逻辑清晰合理
- [ ] 异常处理完善
- [ ] 注释清晰充分

### 5. 功能完整性审查

检查：
- [ ] PRD需求全部实现
- [ ] 验收准则全部满足
- [ ] 边界条件已处理
- [ ] 异常场景已覆盖

### 6. 测试覆盖率审查

检查：
- [ ] 单元测试覆盖率 ≥ 80%
- [ ] 核心逻辑有测试
- [ ] 边界条件有测试
- [ ] 异常场景有测试

### 7. 处理审查意见

根据审查结果分类处理：

| 严重程度 | 处理方式 |
|----------|----------|
| Critical | 必须立即修复 |
| Important | 修复后再审查 |
| Minor | 记录，后续优化 |

### 8. 生成审查报告

按照workflows/09-code-review.md定义的格式生成报告。

**文件名**：`YYYY-MM-DD-<feature>-review.md`

**保存位置**：`spec-workspace/reviews/`

**使用工具**：
```
使用 fsWrite 创建审查报告文件
```

### 9. 报告内容

必须包含：
- 审查概述（变更文件数、新增/删除代码行数）
- 规范一致性审查结果
- 代码质量审查结果（优点、问题清单）
- 功能完整性审查结果
- 审查结论
- 后续行动

## 输出

- 审查报告（Markdown格式）
- 保存在 spec-workspace/reviews/ 目录

## 注意事项

1. 审查要全面，覆盖所有维度
2. 问题要分类，标注严重程度
3. Critical问题必须修复后才能通过
4. 遵循workflows/09-code-review.md定义的格式