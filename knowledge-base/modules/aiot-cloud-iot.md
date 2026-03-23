# IoT设备管理模块知识库

**模块路径**: `aiot-cloud/aiot-cloud-modules/aiot-cloud-iot`  
**最后更新**: 2025-01-15  
**维护人**: IoT团队

---

## 📋 模块概述

### 模块定位
IoT设备管理模块，提供设备接入、设备管理、设备分组、设备告警、设备数据采集、设备控制等核心功能。

### 技术栈
- 框架: Spring Boot 3.x + Spring Cloud Alibaba
- 数据库: MySQL 8.0
- 缓存: Redis
- 消息队列: RocketMQ
- 协议: MQTT, HTTP, CoAP

### 端口配置
- 服务端口: 9202
- MQTT端口: 1883
- Nacos配置: application-iot.yml

---

## 🎯 已有功能清单

### 功能1: 设备管理
- **功能描述**: 设备的增删改查、设备状态管理、设备激活
- **实现位置**: 
  - Controller: `com.neoway.iot.controller.IotDeviceController`
  - Service: `com.neoway.iot.service.IIotDeviceService`
  - Mapper: `com.neoway.iot.mapper.IotDeviceMapper`
- **相关API**: 
  - `GET /iot/device/list` - 获取设备列表
  - `POST /iot/device` - 新增设备
  - `PUT /iot/device` - 修改设备
  - `DELETE /iot/device/{deviceId}` - 删除设备
- **相关表**: `iot_device`
- **备注**: 支持设备批量导入

### 功能2: 设备分组
- **功能描述**: 设备分组管理，支持树形结构
- **实现位置**: 
  - Controller: `com.neoway.iot.controller.IotDeviceGroupController`
  - Service: `com.neoway.iot.service.IIotDeviceGroupService`
  - Mapper: `com.neoway.iot.mapper.IotDeviceGroupMapper`
- **相关API**: 
  - `GET /iot/group/list` - 获取分组列表
  - `GET /iot/group/tree` - 获取分组树
  - `POST /iot/group` - 新增分组
- **相关表**: `iot_device_group`

### 功能3: 设备告警
- **功能描述**: 设备告警规则配置、告警记录查询
- **实现位置**: 
  - Controller: `com.neoway.iot.controller.IotAlertController`
  - Service: `com.neoway.iot.service.IIotAlertService`
  - Mapper: `com.neoway.iot.mapper.IotAlertMapper`
- **相关API**: 
  - `GET /iot/alert/list` - 获取告警列表
  - `POST /iot/alert/rule` - 新增告警规则
- **相关表**: `iot_alert`, `iot_alert_rule`

### 功能4: 设备数据
- **功能描述**: 设备数据采集、存储、查询
- **实现位置**: 
  - Controller: `com.neoway.iot.controller.IotDeviceDataController`
  - Service: `com.neoway.iot.service.IIotDeviceDataService`
  - Mapper: `com.neoway.iot.mapper.IotDeviceDataMapper`
- **相关API**: 
  - `GET /iot/data/list` - 获取设备数据列表
  - `GET /iot/data/latest/{deviceId}` - 获取设备最新数据
- **相关表**: `iot_device_data`
- **备注**: 数据量大，建议分表存储

---

## 🔌 已有API接口

### 设备管理API

#### 1. 获取设备列表
**接口路径**: `GET /iot/device/list`  
**功能说明**: 分页查询设备列表

**请求参数**:
```json
{
  "pageNum": 1,
  "pageSize": 10,
  "deviceName": "设备名称",
  "deviceSn": "设备序列号",
  "status": "0",
  "groupId": 1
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
        "deviceId": 1,
        "deviceName": "温湿度传感器01",
        "deviceSn": "SN20240101001",
        "status": "0",
        "online": true,
        "groupId": 1,
        "groupName": "一楼设备"
      }
    ]
  }
}
```

---

## 🗄️ 已有数据表

### 1. iot_device (设备表)

**表名**: `iot_device`  
**表说明**: IoT设备信息表

**字段列表**:

| 字段名 | 类型 | 长度 | 允许空 | 默认值 | 说明 |
|--------|------|------|--------|--------|------|
| device_id | bigint | - | NO | - | 设备ID |
| device_name | varchar | 100 | NO | - | 设备名称 |
| device_sn | varchar | 50 | NO | - | 设备序列号 |
| device_type | varchar | 20 | NO | - | 设备类型 |
| group_id | bigint | - | YES | NULL | 分组ID |
| status | char | 1 | NO | '0' | 状态(0=正常,1=停用) |
| online | tinyint | 1 | NO | 0 | 在线状态(0=离线,1=在线) |
| last_online_time | datetime | - | YES | NULL | 最后在线时间 |
| create_time | datetime | - | YES | NULL | 创建时间 |
| update_time | datetime | - | YES | NULL | 更新时间 |
| del_flag | char | 1 | NO | '0' | 删除标志(0=存在,2=删除) |

**索引**:
- PRIMARY KEY: `device_id`
- UNIQUE KEY: `device_sn`
- INDEX: `idx_group_id`, `idx_status`

---

## 🔄 可复用组件

### Service层
- `IIotDeviceService` - 设备管理服务
- `IIotDeviceGroupService` - 设备分组服务
- `IIotAlertService` - 设备告警服务
- `IIotDeviceDataService` - 设备数据服务

### 工具类
- `MqttUtils` - MQTT工具类
- `DeviceUtils` - 设备工具类

---

## 📦 依赖关系

### 依赖的模块
- `aiot-cloud-common` - 公共模块
- `aiot-cloud-system` - 系统模块（用户、权限）

### 被依赖的模块
- `aiot-cloud-app` - 应用模块

---

## 📝 变更历史

| 日期 | 版本 | 变更内容 | 变更人 |
|------|------|----------|--------|
| 2024-01-01 | 1.0.0 | 初始版本 | IoT团队 |
| 2025-01-15 | 1.1.0 | 更新知识库文档 | IoT团队 |
