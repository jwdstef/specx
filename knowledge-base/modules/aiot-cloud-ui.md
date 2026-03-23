# 管理前端项目知识库

**项目路径**: `aiot-cloud-ui`  
**最后更新**: 2025-01-15  
**维护人**: 前端团队

---

## 📋 项目概述

### 项目定位
AIoT物联网平台管理端前端项目，基于Vue 2 + Element UI开发。

### 技术栈
- 框架: Vue 2.6.x
- UI组件: Element UI 2.15.x
- 状态管理: Vuex
- 路由: Vue Router
- HTTP: Axios
- 构建工具: Webpack

### 运行端口
- 开发环境: 8080
- 生产环境: 80

---

## 🎯 已有功能清单

### 功能1: 设备管理
- **功能描述**: 设备列表、设备详情、设备新增/编辑
- **实现位置**: 
  - 页面: `src/views/iot/device/index.vue`
  - API: `src/api/iot/device.js`
- **路由**: `/iot/device`
- **权限**: `iot:device:list`

### 功能2: 设备分组
- **功能描述**: 设备分组树、分组管理
- **实现位置**: 
  - 页面: `src/views/iot/group/index.vue`
  - API: `src/api/iot/group.js`
- **路由**: `/iot/group`

### 功能3: 用户管理
- **功能描述**: 用户列表、用户新增/编辑、角色分配
- **实现位置**: 
  - 页面: `src/views/system/user/index.vue`
  - API: `src/api/system/user.js`
- **路由**: `/system/user`

---

## 🔌 已有API封装

### 设备管理API
- `listDevice(query)` - 获取设备列表
- `getDevice(deviceId)` - 获取设备详情
- `addDevice(data)` - 新增设备
- `updateDevice(data)` - 修改设备
- `delDevice(deviceId)` - 删除设备

---

## 🧩 可复用组件

### 业务组件
- `DeviceSelector` - 设备选择器
- `GroupTree` - 分组树组件
- `DataChart` - 数据图表组件

### 通用组件
- `Pagination` - 分页组件
- `RightToolbar` - 右侧工具栏
- `DictTag` - 字典标签

---

## 📝 变更历史

| 日期 | 版本 | 变更内容 | 变更人 |
|------|------|----------|--------|
| 2024-01-01 | 1.0.0 | 初始版本 | 前端团队 |
| 2025-01-15 | 1.1.0 | 更新知识库文档 | 前端团队 |
