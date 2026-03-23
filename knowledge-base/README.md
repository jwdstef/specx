# 知识库 (Knowledge Base)

## 📚 目录说明

本目录用于沉淀项目知识，记录已有功能、API、数据表等信息，避免重复开发，支持功能复用。

## 📁 目录结构

```
knowledge-base/
├── modules/          # 模块知识（各模块的功能清单）
├── apis/             # API文档（接口说明）
└── database/         # 数据库文档（表结构、ER图）
```

## 🎯 使用场景

### 1. PRD撰写时检查（步骤4）
在撰写PRD前，必须先检查知识库，确认：
- 是否有类似功能可以复用
- 是否有现成的API可以调用
- 是否有相关的数据表可以扩展

### 2. 代码实现时参考（步骤7）
在代码实现时，参考知识库：
- 了解现有模块的实现方式
- 复用现有的Service和Mapper
- 避免重复创建数据表

### 3. 功能完成后归档（步骤11）
功能开发完成后，必须更新知识库：
- 记录新增的功能
- 记录新增的API
- 记录新增的数据表

## 📝 文档维护规范

### 更新时机
- 新功能开发完成后
- API接口变更后
- 数据库表结构变更后

### 更新内容
- 功能描述要清晰
- API要包含完整的请求/响应示例
- 数据表要包含字段说明

### 更新责任
- 开发者负责更新自己开发的模块
- 定期Review确保文档准确性

## 🔍 快速查找

### 查找已有功能
```bash
# 搜索设备相关功能
grep -r "设备" knowledge-base/modules/
```

### 查找API接口
```bash
# 搜索告警相关API
grep -r "/alert" knowledge-base/apis/
```

### 查找数据表
```bash
# 搜索设备表
grep -r "device" knowledge-base/database/
```

## 📌 注意事项

1. **及时更新** - 功能开发完成后立即更新知识库
2. **准确描述** - 确保文档与实际代码一致
3. **定期Review** - 每月Review一次，清理过期内容
4. **版本管理** - 知识库文档提交到Git，便于追溯

## 🚀 快速开始

### 新增模块知识
```bash
# 复制模板
cp knowledge-base/modules/_template.md knowledge-base/modules/new-module.md

# 编辑内容
# 填写模块功能、API、数据表等信息
```

### 查询现有功能
```bash
# 查看IoT模块有哪些功能
cat knowledge-base/modules/aiot-cloud-iot.md
```
