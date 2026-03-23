# 🚀 Spec工作区初始化指南

本文档帮助你将现有项目快速接入Spec编程研发工作区。通过AI自动分析项目代码，自动生成知识库、技术规范、workflows和skills，你只需审核确认即可。

## 📋 初始化检查清单

在开始之前，请确认：

- [ ] 你的项目已经是一个Git仓库
- [ ] 你使用的AI工具支持Agent和Skill机制
- [ ] 你已经阅读了 [README.md](README.md) 了解基本概念
- [ ] 你的项目代码结构相对清晰，有基本的模块划分

## 🤖 AI自动化初始化（推荐）

### 一键初始化命令

将Spec工作区文件复制到你的项目后，直接告诉AI：

```
请帮我初始化Spec编程研发工作区：

1. 分析当前项目的代码结构、技术栈、模块划分
2. 根据 technical-specs/ 中的模板，生成适配当前项目的技术规范
3. 根据 knowledge-base/ 中的模板，生成当前项目的知识库文档
4. 检查 workflows/ 和 skills/ 是否需要调整以适配当前项目
5. 生成初始化报告供我审核

请按照模板格式生成，确保文档结构完整。
```

AI会自动完成以下工作，你只需审核确认。

## 🎯 初始化步骤

### 步骤1: 复制Spec工作区到你的项目

```bash
# 方式1: 如果你的项目是新项目
git clone <spec-workspace-repo> my-project
cd my-project
rm -rf .git
git init

# 方式2: 如果你已有项目
cd your-existing-project
# 将本工作区的文件复制到你的项目根目录
# workflows/, skills/, spec-workspace/, technical-specs/, knowledge-base/
```

### 步骤2: 配置AI工具

根据你使用的AI工具进行配置：

#### 使用 Kiro
```bash
# Skills会自动从 skills/ 目录加载
# 可选：复制到 .kiro/skills/ 以便全局使用
mkdir -p .kiro/skills
cp -r skills/* .kiro/skills/
```

#### 使用 Cursor
```bash
# 创建 .cursorrules 文件
cat > .cursorrules << 'EOF'
# Spec编程工作区规则
- 遵循 workflows/ 中定义的11步工作流
- 使用 skills/ 中的AI能力定义
- 参考 technical-specs/ 中的技术规范
- 检查 knowledge-base/ 避免重复开发
EOF
```

#### 使用 Trae
```bash
# 创建 .trae/config.yml 或在项目设置中配置
cat > .trae/config.yml << 'EOF'
context:
  - workflows/
  - skills/
  - technical-specs/
  - knowledge-base/

rules:
  - 遵循 workflows/ 中定义的11步工作流
  - 使用 skills/ 中的AI能力定义
  - 参考 technical-specs/ 中的技术规范
  - 检查 knowledge-base/ 避免重复开发
EOF
```

#### 使用 Windsurf
```bash
# 创建 .windsurfrules 文件
cat > .windsurfrules << 'EOF'
# Spec编程工作区规则
- 遵循 workflows/ 中定义的11步工作流
- 使用 skills/ 中的AI能力定义
- 参考 technical-specs/ 中的技术规范
- 检查 knowledge-base/ 避免重复开发
EOF
```

#### 使用 Aider
```bash
# 在启动时加载skills目录
aider --read skills/ --read technical-specs/ --read knowledge-base/

# 或创建 .aider.conf.yml
cat > .aider.conf.yml << 'EOF'
read:
  - skills/
  - technical-specs/
  - knowledge-base/
  - workflows/
EOF
```

#### 使用 Codex
```bash
# 通过命令行参数指定上下文目录
codex --context skills/ --context technical-specs/ --context knowledge-base/

# 或在项目根目录创建 .codexrc
cat > .codexrc << 'EOF'
{
  "context": [
    "skills/",
    "technical-specs/",
    "knowledge-base/",
    "workflows/"
  ],
  "rules": [
    "遵循 workflows/ 中定义的11步工作流",
    "使用 skills/ 中的AI能力定义",
    "参考 technical-specs/ 中的技术规范",
    "检查 knowledge-base/ 避免重复开发"
  ]
}
EOF
```

#### 使用 OpenCode
```bash
# 在启动时指定工作区配置
opencode --workspace-config .opencode.json

# 创建 .opencode.json
cat > .opencode.json << 'EOF'
{
  "workspace": {
    "skills": "skills/",
    "workflows": "workflows/",
    "specs": "technical-specs/",
    "knowledge": "knowledge-base/"
  },
  "rules": [
    "遵循 workflows/ 中定义的11步工作流",
    "使用 skills/ 中的AI能力定义",
    "参考 technical-specs/ 中的技术规范",
    "检查 knowledge-base/ 避免重复开发"
  ]
}
EOF
```

#### 使用 Claude Code / OpenHands
```bash
# 通过命令行参数加载
claude-code --read skills/ --read technical-specs/ --read knowledge-base/

# 或在对话中手动引用
# "请阅读 skills/ 目录中的所有SKILL.md文件"
```

### 步骤3: AI自动生成技术规范

让AI分析你的项目并自动生成技术规范：

```
请分析当前项目的技术栈和代码结构，自动生成技术规范文档：

1. 后端技术规范（如果有后端代码）：
   - 分析项目使用的后端框架（Spring Boot、FastAPI、Express等）
   - 分析现有的包结构/目录结构
   - 分析现有的命名规范（类名、方法名、变量名）
   - 分析现有的接口路由规范
   - 根据 technical-specs/backend/_template.md 生成规范文档
   - 保存到 technical-specs/backend/<项目名>-backend.md

2. 前端技术规范（如果有前端代码）：
   - 分析项目使用的前端框架（Vue、React、Angular等）
   - 分析现有的目录结构
   - 分析现有的组件命名规范
   - 分析现有的API调用规范
   - 根据 technical-specs/frontend/_template.md 生成规范文档
   - 保存到 technical-specs/frontend/<项目名>-frontend.md

3. 数据库规范（如果有数据库）：
   - 分析现有的表命名规范
   - 分析现有的字段命名规范
   - 根据 technical-specs/database/naming-conventions.md 补充规范
   - 保存到 technical-specs/database/<项目名>-database.md

4. 删除示例文档：
   - 删除 technical-specs/backend/aiot-cloud-iot.md
   - 删除 technical-specs/frontend/aiot-cloud-ui.md

请生成完整的技术规范文档，我会审核后确认。
```

**AI会自动**:
- 扫描项目代码识别技术栈
- 分析现有代码的命名和结构模式
- 按照模板格式生成规范文档
- 删除不相关的示例文档

**你只需**:
- 审核生成的规范是否准确
- 补充AI可能遗漏的特殊规范
- 确认后提交到Git

### 步骤4: AI自动生成知识库

让AI分析你的项目并自动生成知识库文档：

```
请分析当前项目的代码，自动生成知识库文档：

1. 模块功能清单：
   - 识别项目中的所有模块（通过包名、目录结构、命名空间等）
   - 对每个模块，根据 knowledge-base/modules/_template.md 生成文档
   - 列出每个模块的功能列表（通过分析Controller、Service、API等）
   - 列出每个模块的API接口（路由、方法、参数、响应）
   - 列出每个模块使用的数据表
   - 保存到 knowledge-base/modules/<模块名>.md

2. API文档：
   - 扫描所有API接口定义
   - 按模块分类整理
   - 生成API文档到 knowledge-base/apis/
   - 包含：路由、请求方法、参数、响应格式、示例

3. 数据库文档：
   - 扫描数据库表定义（Entity、Model、Migration等）
   - 生成表结构文档到 knowledge-base/database/
   - 包含：表名、字段、类型、约束、索引、关系

4. 删除示例文档：
   - 删除 knowledge-base/modules/aiot-cloud-*.md

请按照模板格式生成完整的知识库文档，确保信息准确完整。
```

**AI会自动**:
- 扫描代码识别所有模块
- 提取每个模块的功能、API、数据表
- 按照模板格式生成知识库文档
- 删除不相关的示例文档

**你只需**:
- 审核生成的知识库是否完整
- 补充业务逻辑说明
- 补充特殊注意事项
- 确认后提交到Git

### 步骤5: AI检查并调整Workflows和Skills（可选）

如果你的项目有特殊的开发流程，可以让AI调整workflows和skills：

```
请检查当前项目是否需要调整 workflows/ 和 skills/：

1. 检查项目的开发流程：
   - 是否使用特定的分支策略（Git Flow、GitHub Flow等）
   - 是否有特定的代码审查流程
   - 是否有特定的测试要求
   - 是否有特定的部署流程

2. 如果需要调整：
   - 修改 workflows/ 中相关步骤的定义
   - 同步修改 skills/ 中对应的SKILL.md
   - 保持 workflows 和 skills 的一致性

3. 生成调整报告：
   - 列出需要调整的地方
   - 说明调整原因
   - 提供调整建议

如果项目使用标准流程，可以跳过此步骤。
```

**大多数项目可以直接使用默认的11步工作流，无需调整。**

### 步骤6: 配置Git忽略规则

```bash
# 添加到 .gitignore
cat >> .gitignore << 'EOF'

# Spec工作区 - 可选提交的文档
spec-workspace/requirements/
spec-workspace/designs/
spec-workspace/reviews/

# Spec工作区 - 必须提交的文档（使用 ! 强制包含）
!spec-workspace/prds/
!spec-workspace/plans/

# AI工具配置（根据需要选择）
.cursorrules
.windsurfrules
.kiro/
EOF
```

### 步骤7: 审核并提交初始化

```
请生成初始化总结报告，包括：

1. 生成的文件清单
2. 识别的技术栈
3. 识别的模块列表
4. 生成的技术规范文件
5. 生成的知识库文件
6. 需要人工审核的要点

生成报告后，我会审核确认。
```

**审核要点**:
- [ ] 技术规范是否准确反映了项目的实际情况
- [ ] 知识库是否完整覆盖了所有模块
- [ ] API文档是否准确
- [ ] 数据库文档是否完整
- [ ] 是否有遗漏或错误的信息

**确认无误后提交**:
```bash
# 提交Spec工作区到你的项目
git add workflows/ skills/ spec-workspace/ technical-specs/ knowledge-base/
git add .gitignore
git commit -m "chore: 初始化Spec编程研发工作区

- 自动生成技术规范文档
- 自动生成知识库文档
- 配置AI工具和Git规则"
```

## ✅ 验证初始化

完成上述步骤后，验证初始化是否成功：

### 验证1: 目录结构
```bash
# 检查必要的目录和文件是否存在
ls -la workflows/
ls -la skills/
ls -la spec-workspace/
ls -la technical-specs/backend/
ls -la technical-specs/frontend/
ls -la technical-specs/database/
ls -la knowledge-base/modules/
ls -la knowledge-base/apis/
ls -la knowledge-base/database/
```

### 验证2: 技术规范验证
```
请验证技术规范文档：

1. 检查 technical-specs/backend/ 中的规范是否准确
2. 检查 technical-specs/frontend/ 中的规范是否准确
3. 检查 technical-specs/database/ 中的规范是否准确
4. 列出可能需要人工补充的内容
```

### 验证3: 知识库验证
```
请验证知识库文档：

1. 检查 knowledge-base/modules/ 是否覆盖所有模块
2. 检查 knowledge-base/apis/ 是否包含所有API
3. 检查 knowledge-base/database/ 是否包含所有数据表
4. 列出可能遗漏的功能或模块
```

### 验证4: AI工具识别测试
```
请测试Spec工作区是否正常工作：

1. 列出当前项目的11步工作流
2. 列出当前项目的技术栈
3. 列出当前项目的所有模块
4. 如果我要开发一个新功能，你会如何使用这个工作区？
```

**期望输出**: AI应该能够正确识别工作流、技术规范和知识库，并能说明如何使用。

## 🎨 持续完善（可选）

### 完善技术规范

随着项目发展，持续完善技术规范：

```
请根据最新的代码变化，更新技术规范文档：

1. 检查是否有新的编码模式
2. 检查是否有新的命名规范
3. 检查是否有新的架构模式
4. 更新相应的技术规范文档
```

### 完善知识库

每次功能开发完成后，自动更新知识库：

```
请将刚完成的<功能名>归档到知识库：

1. 更新对应模块的功能清单
2. 添加新的API文档
3. 添加新的数据表文档
4. 更新模块间的依赖关系
```

### 自定义工作流（高级）

如果需要调整工作流以适配特殊流程：

```
请根据我们的开发流程调整 workflows/ 和 skills/：

我们的特殊流程：
1. [描述你的特殊流程]
2. [描述需要调整的地方]

请：
1. 修改相关的 workflow 定义
2. 同步修改对应的 skill 实现
3. 保持一致性
4. 生成调整报告
```

## 📚 初始化后的使用

### 开发第一个功能

```bash
# 1. 告诉AI你要开发什么
"我要开发用户登录功能"

# 2. AI会自动执行工作流
# - 检查知识库是否有类似功能
# - 检查技术规范
# - 生成PRD、实施计划
# - 创建分支、实现代码
# - 验证测试、代码审查
# - 归档到知识库

# 3. 在关键节点确认
# - PRD编写完成后
# - 实施计划完成后
# - 创建开发分支前
# - 合并代码前
```

### 修复Bug或小改动

```bash
# 对于Bug修复和小的业务逻辑调整，可以跳过文档阶段

# 1. 直接告诉AI要修复什么
"修复用户登录时密码验证失败的Bug"
"调整订单列表的排序逻辑，改为按创建时间倒序"

# 2. AI会执行简化流程
# - 创建bugfix分支
# - 定位并修改代码
# - 运行相关测试
# - 进行代码审查
# - 合并到主分支

# 3. 无需生成PRD和实施计划
```

### 查看工作流程

```bash
# 查看完整的11步工作流
cat workflows/README.md

# 查看某个具体步骤
cat workflows/04-prd-writing.md
```

### 使用知识库

```bash
# 查看已有功能
cat knowledge-base/modules/user-module.md

# 查看API文档
ls knowledge-base/apis/

# 查看数据库文档
ls knowledge-base/database/
```

## 🔧 常见问题

### Q1: AI生成的技术规范不准确怎么办？

**原因**: AI可能无法识别所有的编码模式

**解决方案**:
```
请重新分析以下文件的技术规范：
- [列出关键文件路径]

重点关注：
- [具体的规范要求]

请更新 technical-specs/ 中的相关文档。
```

### Q2: AI生成的知识库有遗漏怎么办？

**原因**: 某些模块可能没有明显的标识

**解决方案**:
```
请补充以下模块的知识库文档：
- [模块名称和路径]

请分析这些模块的功能、API和数据表，补充到知识库。
```

### Q3: 初始化后AI无法识别Skills怎么办？

**原因**: AI工具配置问题

**解决方案**:
1. 检查步骤2的AI工具配置是否正确
2. 尝试手动加载: `cat skills/prd-writing/SKILL.md`
3. 查看AI工具文档了解如何加载外部文件

### Q4: 可以只使用部分功能吗？

完全可以！你可以：

- 只使用工作流定义（workflows/）作为团队标准
- 只使用技术规范（technical-specs/）统一代码风格
- 只使用知识库（knowledge-base/）避免重复开发
- 只使用某几个步骤的Skills

### Q5: 如何与团队成员共享？

```bash
# 1. 提交到Git
git push origin main

# 2. 团队成员拉取代码
git pull origin main

# 3. 团队成员配置自己的AI工具
# 参考"步骤2: 配置AI工具"

# 4. 团队统一使用相同的工作流和规范
```

### Q6: AI生成的文档太简单怎么办？

可以要求AI补充更多细节：

```
请补充 <文档路径> 的详细信息：

1. 补充业务逻辑说明
2. 补充特殊场景处理
3. 补充依赖关系
4. 补充注意事项

请按照模板格式补充完整。
```

### Q7: 初始化需要多长时间？

- **AI自动分析**: 5-10分钟（取决于项目大小）
- **人工审核**: 10-20分钟
- **配置AI工具**: 2-5分钟
- **总计**: 约20-35分钟

### Q8: 初始化后如何验证是否成功？

参考"验证初始化"章节，让AI回答以下问题：

```
1. 列出当前项目的11步工作流
2. 列出当前项目的技术栈和规范
3. 列出当前项目的所有模块
4. 如果我要开发一个新功能，你会如何使用这个工作区？
```

如果AI能正确回答，说明初始化成功。

## 🎉 初始化完成！

恭喜！你已经成功将Spec编程研发工作区集成到你的项目中。

### 初始化成果

✅ **技术规范**: AI已自动分析并生成适配你项目的技术规范  
✅ **知识库**: AI已自动扫描并归档你项目的所有模块、API、数据表  
✅ **工作流**: 11步标准化工作流已就绪  
✅ **AI Skills**: AI执行能力已配置完成  

### 下一步建议

1. ✅ **验证初始化**: 按照"验证初始化"章节测试AI是否正常工作
2. ✅ **审核文档**: 仔细审核AI生成的技术规范和知识库
3. ✅ **试用功能**: 尝试开发第一个功能，熟悉整个流程
4. ✅ **团队培训**: 向团队成员介绍Spec工作区的使用方法
5. ✅ **持续完善**: 根据使用反馈持续优化工作流和文档

### 开始使用

现在你可以直接告诉AI：

```
"我要开发<功能名>功能"
```

AI会自动：
- 检查知识库是否有类似功能可复用
- 检查技术规范确保代码符合标准
- 执行完整的11步工作流
- 生成所有必要的文档和代码
- 在关键节点请求你的确认

### 快速参考

- **完整工作流**: [workflows/README.md](workflows/README.md)
- **使用指南**: [README.md](README.md)
- **文档管理**: [spec-workspace/WORKSPACE-GUIDE.md](spec-workspace/WORKSPACE-GUIDE.md)
- **技术规范**: [technical-specs/README.md](technical-specs/README.md)
- **知识库**: [knowledge-base/README.md](knowledge-base/README.md)

### 需要帮助？

- 查看 [README.md](README.md) 了解核心概念和使用场景
- 查看各个目录的 README.md 文件了解详细说明
- 在"常见问题"章节查找解决方案

---

**提示**: 初始化是一次性工作，完成后你就可以享受标准化、自动化的开发流程了！AI会成为你的开发助手，帮你处理繁琐的文档工作，让你专注于核心业务逻辑。
