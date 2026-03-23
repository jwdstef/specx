# Spec编程研发流程 - Skills实现

本目录包含Spec编程研发流程的AI执行能力实现。这些skills是**给AI用的可执行定义**，说明如何执行每个步骤。

## 与workflows/的关系

- **workflows/**：定义"应该做什么"（给人看的标准）
- **.kiro/skills/**：定义"如何做"（给AI执行的实现）

两者必须保持一致：
- workflows定义输出格式 → skills按此格式生成
- workflows定义保存位置 → skills保存到指定位置
- workflows定义文件命名 → skills按规范命名文件

## Skills索引

| Skill | 对应Workflow | 说明 |
|-------|-------------|------|
| technical-research | 01-technical-research.md | 技术调研能力 |
| requirement-insight | 02-requirement-insight.md | 需求洞察能力 |
| design-exploration | 03-design-exploration.md | 设计探索能力 |
| prd-writing | 04-prd-writing.md | PRD编写能力 |
| implementation-planning | 05-implementation-planning.md | 实施计划能力 |
| create-dev-branch | 06-create-dev-branch.md | 创建分支能力 |
| code-implementation | 07-code-implementation.md | 代码实现能力 |
| verification | 08-verification.md | 验证测试能力 |
| code-review | 09-code-review.md | 代码审查能力 |
| finish-development | 10-finish-development.md | 完成开发能力 |
| knowledge-archiving | 11-knowledge-archiving.md | 知识归档能力 |

## 目录结构

```
.kiro/skills/
├── README.md                           # 本文件
├── technical-research/
│   └── SKILL.md                        # 技术调研skill
├── requirement-insight/
│   └── SKILL.md                        # 需求洞察skill
├── design-exploration/
│   └── SKILL.md                        # 设计探索skill
├── prd-writing/
│   ├── SKILL.md                        # PRD编写skill
│   └── assets/
│       └── prd-template.md             # PRD模板
├── implementation-planning/
│   └── SKILL.md                        # 实施计划skill
├── create-dev-branch/
│   └── SKILL.md                        # 创建分支skill
├── code-implementation/
│   └── SKILL.md                        # 代码实现skill
├── verification/
│   └── SKILL.md                        # 验证测试skill
├── code-review/
│   ├── SKILL.md                        # 代码审查skill
│   └── prompts/
│       ├── spec-reviewer.md            # 规范审查prompt
│       └── quality-reviewer.md         # 质量审查prompt
├── finish-development/
│   └── SKILL.md                        # 完成开发skill
└── knowledge-archiving/
    └── SKILL.md                        # 知识归档skill
```

## Skill格式

每个SKILL.md文件必须包含：

```markdown
---
name: skill-name
description: Skill描述
---

# Skill名称

## 何时使用

[说明何时使用这个skill]

## 执行步骤

[详细的执行步骤]

## 输出

[输出内容和格式]

## 注意事项

[重要的注意事项]
```

## 使用方式

Kiro会自动加载.kiro/skills/目录下的所有SKILL.md文件，AI可以直接调用这些skills。

## 维护原则

1. **与workflows保持一致**：workflows变更时，skills必须同步调整
2. **遵循格式规范**：所有SKILL.md必须包含frontmatter
3. **清晰的执行步骤**：每个步骤要具体、可执行
4. **完整的工具调用**：明确需要使用哪些工具
