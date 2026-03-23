# 技术规范 (Technical Specifications)

## 📚 目录说明

本目录用于存放项目的技术规范和编码规范，确保代码风格一致，便于团队协作。

## 📁 目录结构

```
technical-specs/
├── backend/          # 后端技术规范
├── frontend/         # 前端技术规范
└── database/         # 数据库规范
```

## 🎯 使用场景

### 1. PRD撰写时检查（步骤4）
在撰写PRD前，必须先检查技术规范，确认：
- 包结构和命名规范
- 接口路由规范
- 响应格式规范

### 2. 代码生成时遵循（步骤7）
在代码生成时，严格遵循技术规范：
- 按照规范的包结构创建文件
- 按照规范的命名方式命名类和方法
- 按照规范的接口格式定义API

### 3. 代码审查时检查（步骤9）
在代码审查时，检查是否符合技术规范：
- 代码风格是否一致
- 命名是否规范
- 结构是否合理

## 📝 规范维护

### 更新时机
- 项目初期制定基础规范
- 发现新的规范需求时
- 技术栈升级时

### 更新原则
- 规范要明确具体
- 规范要易于执行
- 规范要持续优化

### 更新责任
- 技术负责人负责规范制定
- 团队成员共同遵守和完善

## 🔍 快速查找

### 查找后端规范
```bash
# 查看IoT模块规范
cat technical-specs/backend/aiot-cloud-iot.md
```

### 查找前端规范
```bash
# 查看前端规范
cat technical-specs/frontend/aiot-cloud-ui.md
```

## 📌 注意事项

1. **严格遵守** - 所有代码必须符合技术规范
2. **及时更新** - 规范变更后及时通知团队
3. **定期Review** - 每季度Review一次规范合理性
4. **版本管理** - 技术规范提交到Git，便于追溯

## 🚀 快速开始

### 新增模块规范
```bash
# 复制模板
cp technical-specs/backend/_template.md technical-specs/backend/new-module.md

# 编辑内容
# 填写包结构、命名规范、接口规范等
```

### 查询现有规范
```bash
# 查看IoT模块规范
cat technical-specs/backend/aiot-cloud-iot.md
```
