# [模块名称] 模块知识库

**模块路径**: `aiot-cloud/aiot-cloud-modules/aiot-cloud-[模块名]`  
**最后更新**: YYYY-MM-DD  
**维护人**: [姓名]

---

## 📋 模块概述

### 模块定位
[简要描述该模块的职责和定位]

### 技术栈
- 框架: Spring Boot 3.x
- 数据库: MySQL 8.0
- 缓存: Redis
- 其他: [列出特殊技术栈]

### 端口配置
- 服务端口: [端口号]
- Nacos配置: [配置文件名]

---

## 🎯 已有功能清单

### 功能1: [功能名称]
- **功能描述**: [详细描述]
- **实现位置**: 
  - Controller: `com.neoway.[模块].controller.XxxController`
  - Service: `com.neoway.[模块].service.IXxxService`
  - Mapper: `com.neoway.[模块].mapper.XxxMapper`
- **相关API**: 
  - `GET /[模块]/xxx/list` - 获取列表
  - `POST /[模块]/xxx` - 新增
- **相关表**: `[表名]`
- **备注**: [特殊说明]

### 功能2: [功能名称]
...

---

## 🔌 已有API接口

### 1. [接口名称]

**接口路径**: `GET /[模块]/xxx/list`

**功能说明**: [接口功能描述]

**请求参数**:
```json
{
  "pageNum": 1,
  "pageSize": 10,
  "keyword": "搜索关键词"
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "操作成功",
  "data": {
    "total": 100,
    "rows": [
      {
        "id": 1,
        "name": "示例"
      }
    ]
  }
}
```

**实现位置**: `XxxController.list()`

---

## 🗄️ 已有数据表

### 1. [表名]

**表名**: `[表名]`

**表说明**: [表的用途]

**字段列表**:

| 字段名 | 类型 | 长度 | 允许空 | 默认值 | 说明 |
|--------|------|------|--------|--------|------|
| id | bigint | - | NO | - | 主键ID |
| name | varchar | 100 | NO | - | 名称 |
| status | char | 1 | NO | '0' | 状态(0=正常,1=停用) |
| create_time | datetime | - | YES | NULL | 创建时间 |
| update_time | datetime | - | YES | NULL | 更新时间 |
| del_flag | char | 1 | NO | '0' | 删除标志(0=存在,2=删除) |

**索引**:
- PRIMARY KEY: `id`
- INDEX: `idx_name`

**关联表**:
- [关联表名]: [关联关系说明]

---

## 🔄 可复用组件

### Service层
- `IXxxService` - [功能说明]
- `IYyyService` - [功能说明]

### Mapper层
- `XxxMapper` - [功能说明]
- `YyyMapper` - [功能说明]

### 工具类
- `XxxUtil` - [功能说明]

### 枚举类
- `XxxEnum` - [功能说明]

---

## 📦 依赖关系

### 依赖的模块
- `aiot-cloud-common` - 公共模块
- `aiot-cloud-system` - 系统模块
- [其他依赖模块]

### 被依赖的模块
- [列出依赖本模块的其他模块]

---

## ⚠️ 注意事项

### 开发注意事项
1. [注意事项1]
2. [注意事项2]

### 已知问题
1. [已知问题1]
2. [已知问题2]

### 性能优化建议
1. [优化建议1]
2. [优化建议2]

---

## 📝 变更历史

| 日期 | 版本 | 变更内容 | 变更人 |
|------|------|----------|--------|
| YYYY-MM-DD | 1.0.0 | 初始版本 | [姓名] |
| YYYY-MM-DD | 1.1.0 | 新增XXX功能 | [姓名] |
