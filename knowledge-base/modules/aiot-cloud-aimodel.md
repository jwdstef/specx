# AI模型模块知识库

**模块路径**: `aiot-cloud/aiot-cloud-modules/aiot-cloud-aimodel`  
**最后更新**: 2025-01-15  
**维护人**: AI团队

---

## 📋 模块概述

### 模块定位
AI模型管理模块，提供AI模型管理、模型训练、模型推理、模型部署等功能。

### 技术栈
- 框架: Spring Boot 3.x
- 数据库: MySQL 8.0
- AI框架: TensorFlow, PyTorch
- 模型服务: TensorFlow Serving

### 端口配置
- 服务端口: 9203
- Nacos配置: application-aimodel.yml

---

## 🎯 已有功能清单

### 功能1: 模型管理
- **功能描述**: AI模型的增删改查、模型版本管理
- **实现位置**: 
  - Controller: `com.neoway.aimodel.controller.AiModelController`
  - Service: `com.neoway.aimodel.service.IAiModelService`
  - Mapper: `com.neoway.aimodel.mapper.AiModelMapper`
- **相关API**: 
  - `GET /aimodel/model/list` - 获取模型列表
  - `POST /aimodel/model` - 新增模型
- **相关表**: `ai_model`

---

## 📝 变更历史

| 日期 | 版本 | 变更内容 | 变更人 |
|------|------|----------|--------|
| 2024-01-01 | 1.0.0 | 初始版本 | AI团队 |
| 2025-01-15 | 1.1.0 | 更新知识库文档 | AI团队 |
