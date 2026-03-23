---
name: verification
description: 完成功能验证测试，确保代码质量和功能正确性
---

# 验证测试

## 何时使用

当代码实现完成后，需要验证功能正确性和代码质量时使用。

## 执行步骤

### 1. 读取前置文档

**读取执行计划**：
```
使用 readFile 读取 spec-workspace/plans/YYYY-MM-DD-<feature>-plan.md
```

**读取PRD文档**：
```
使用 readFile 读取 spec-workspace/prds/<feature-name>/PRD.md
```

### 2. 运行单元测试

```bash
# 运行所有单元测试
npm test / mvn test / pytest

# 查看覆盖率报告
npm run coverage
```

**验证标准**：
- 测试用例全部通过
- 覆盖率 ≥ 80%

### 3. 运行集成测试

```bash
# 运行集成测试
npm run test:integration / mvn test
```

**验证标准**：
- 核心流程全覆盖
- 接口调用正常
- 数据流转正确

### 4. 功能验证

对照PRD文档，逐项验证功能：

| 功能点 | 验证结果 | 备注 |
|--------|----------|------|
| 功能1 | ✓ 通过 | |
| 功能2 | ✓ 通过 | |

**验证标准**：
- 所有用户故事已实现
- 验收准则全部满足
- 边界条件已处理
- 异常场景已覆盖

### 5. 接口验证

对照接口文档，逐个验证API：

| 接口 | 方法 | 验证结果 | 响应时间 |
|------|------|----------|----------|
| /api/xxx | GET | ✓ 通过 | 50ms |

**验证标准**：
- 所有接口可访问
- 请求响应正确
- 错误处理完善

### 6. 生成验证报告

按照workflows/08-verification.md定义的格式生成报告。

**文件名**：`YYYY-MM-DD-<feature>-verification.md`

**保存位置**：`spec-workspace/reviews/`

**使用工具**：
```
使用 fsWrite 创建验证报告文件
```

### 7. 报告内容

必须包含：
- 测试结果（单元测试、集成测试、功能测试、接口测试）
- 验证结论
- 遗留问题（如有）

## 输出

- 验证报告（Markdown格式）
- 保存在 spec-workspace/reviews/ 目录

## 注意事项

1. 所有测试必须通过才能生成报告
2. 测试覆盖率必须 ≥ 80%
3. 功能验证要对照PRD逐项检查
4. 接口验证要覆盖所有定义的接口
5. 遵循workflows/08-verification.md定义的格式