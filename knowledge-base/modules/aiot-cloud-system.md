# 系统管理模块知识库

**模块路径**: `aiot-cloud/aiot-cloud-modules/aiot-cloud-system`  
**最后更新**: 2025-01-15  
**维护人**: 系统管理员

---

## 📋 模块概述

### 模块定位
系统管理模块，提供用户管理、角色管理、权限管理、菜单管理、部门管理、岗位管理、字典管理、参数配置、通知公告、日志管理等基础功能。

### 技术栈
- 框架: Spring Boot 3.x + Spring Cloud Alibaba
- 数据库: MySQL 8.0
- 缓存: Redis
- 安全: Spring Security + JWT

### 端口配置
- 服务端口: 9201
- Nacos配置: application-system.yml

---

## 🎯 已有功能清单

### 功能1: 用户管理
- **功能描述**: 系统用户的增删改查、密码重置、状态管理
- **实现位置**: 
  - Controller: `com.neoway.system.controller.SysUserController`
  - Service: `com.neoway.system.service.ISysUserService`
  - Mapper: `com.neoway.system.mapper.SysUserMapper`
- **相关API**: 
  - `GET /system/user/list` - 获取用户列表
  - `POST /system/user` - 新增用户
  - `PUT /system/user` - 修改用户
  - `DELETE /system/user/{userId}` - 删除用户
- **相关表**: `sys_user`, `sys_user_role`
- **备注**: 支持用户导入导出

### 功能2: 角色管理
- **功能描述**: 角色的增删改查、权限分配、数据权限设置
- **实现位置**: 
  - Controller: `com.neoway.system.controller.SysRoleController`
  - Service: `com.neoway.system.service.ISysRoleService`
  - Mapper: `com.neoway.system.mapper.SysRoleMapper`
- **相关API**: 
  - `GET /system/role/list` - 获取角色列表
  - `POST /system/role` - 新增角色
  - `PUT /system/role` - 修改角色
  - `DELETE /system/role/{roleId}` - 删除角色
- **相关表**: `sys_role`, `sys_role_menu`, `sys_role_dept`
- **备注**: 支持数据权限（全部、自定义、本部门、本部门及以下、仅本人）

### 功能3: 菜单管理
- **功能描述**: 菜单的增删改查、菜单树构建
- **实现位置**: 
  - Controller: `com.neoway.system.controller.SysMenuController`
  - Service: `com.neoway.system.service.ISysMenuService`
  - Mapper: `com.neoway.system.mapper.SysMenuMapper`
- **相关API**: 
  - `GET /system/menu/list` - 获取菜单列表
  - `GET /system/menu/treeselect` - 获取菜单树
  - `POST /system/menu` - 新增菜单
- **相关表**: `sys_menu`
- **备注**: 支持目录、菜单、按钮三种类型

### 功能4: 部门管理
- **功能描述**: 部门的增删改查、部门树构建
- **实现位置**: 
  - Controller: `com.neoway.system.controller.SysDeptController`
  - Service: `com.neoway.system.service.ISysDeptService`
  - Mapper: `com.neoway.system.mapper.SysDeptMapper`
- **相关API**: 
  - `GET /system/dept/list` - 获取部门列表
  - `GET /system/dept/treeselect` - 获取部门树
- **相关表**: `sys_dept`

### 功能5: 字典管理
- **功能描述**: 字典类型和字典数据的管理
- **实现位置**: 
  - Controller: `com.neoway.system.controller.SysDictTypeController`, `SysDictDataController`
  - Service: `com.neoway.system.service.ISysDictTypeService`, `ISysDictDataService`
  - Mapper: `com.neoway.system.mapper.SysDictTypeMapper`, `SysDictDataMapper`
- **相关API**: 
  - `GET /system/dict/type/list` - 获取字典类型列表
  - `GET /system/dict/data/type/{dictType}` - 根据字典类型获取字典数据
- **相关表**: `sys_dict_type`, `sys_dict_data`
- **备注**: 支持字典缓存

### 功能6: 参数配置
- **功能描述**: 系统参数的配置管理
- **实现位置**: 
  - Controller: `com.neoway.system.controller.SysConfigController`
  - Service: `com.neoway.system.service.ISysConfigService`
  - Mapper: `com.neoway.system.mapper.SysConfigMapper`
- **相关API**: 
  - `GET /system/config/list` - 获取参数列表
  - `GET /system/config/configKey/{configKey}` - 根据参数键名获取参数值
- **相关表**: `sys_config`
- **备注**: 支持参数缓存

### 功能7: 操作日志
- **功能描述**: 记录用户操作日志
- **实现位置**: 
  - Controller: `com.neoway.system.controller.SysOperLogController`
  - Service: `com.neoway.system.service.ISysOperLogService`
  - Mapper: `com.neoway.system.mapper.SysOperLogMapper`
- **相关API**: 
  - `GET /system/operlog/list` - 获取操作日志列表
- **相关表**: `sys_oper_log`
- **备注**: 通过@Log注解自动记录

### 功能8: 登录日志
- **功能描述**: 记录用户登录日志
- **实现位置**: 
  - Controller: `com.neoway.system.controller.SysLogininforController`
  - Service: `com.neoway.system.service.ISysLogininforService`
  - Mapper: `com.neoway.system.mapper.SysLogininforMapper`
- **相关API**: 
  - `GET /system/logininfor/list` - 获取登录日志列表
- **相关表**: `sys_logininfor`

---

## 🔌 已有API接口

### 用户管理API

#### 1. 获取用户列表
**接口路径**: `GET /system/user/list`  
**功能说明**: 分页查询用户列表

**请求参数**:
```json
{
  "pageNum": 1,
  "pageSize": 10,
  "userName": "用户名",
  "phonenumber": "手机号",
  "status": "0",
  "deptId": 100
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
        "userId": 1,
        "userName": "admin",
        "nickName": "管理员",
        "email": "admin@example.com",
        "phonenumber": "13800138000",
        "sex": "0",
        "status": "0",
        "deptId": 100,
        "deptName": "总公司"
      }
    ]
  }
}
```

#### 2. 新增用户
**接口路径**: `POST /system/user`  
**功能说明**: 新增系统用户

**请求参数**:
```json
{
  "userName": "testuser",
  "nickName": "测试用户",
  "password": "123456",
  "email": "test@example.com",
  "phonenumber": "13800138001",
  "sex": "0",
  "status": "0",
  "deptId": 100,
  "roleIds": [2, 3]
}
```

---

## 🗄️ 已有数据表

### 1. sys_user (用户表)

**表名**: `sys_user`  
**表说明**: 系统用户信息表

**字段列表**:

| 字段名 | 类型 | 长度 | 允许空 | 默认值 | 说明 |
|--------|------|------|--------|--------|------|
| user_id | bigint | - | NO | - | 用户ID |
| dept_id | bigint | - | YES | NULL | 部门ID |
| user_name | varchar | 30 | NO | - | 用户账号 |
| nick_name | varchar | 30 | NO | - | 用户昵称 |
| user_type | varchar | 2 | NO | '00' | 用户类型(00=系统用户) |
| email | varchar | 50 | YES | '' | 邮箱 |
| phonenumber | varchar | 11 | YES | '' | 手机号 |
| sex | char | 1 | YES | '0' | 性别(0=男,1=女,2=未知) |
| avatar | varchar | 100 | YES | '' | 头像路径 |
| password | varchar | 100 | NO | '' | 密码 |
| status | char | 1 | NO | '0' | 状态(0=正常,1=停用) |
| del_flag | char | 1 | NO | '0' | 删除标志(0=存在,2=删除) |
| login_ip | varchar | 128 | YES | '' | 最后登录IP |
| login_date | datetime | - | YES | NULL | 最后登录时间 |
| create_by | varchar | 64 | YES | '' | 创建者 |
| create_time | datetime | - | YES | NULL | 创建时间 |
| update_by | varchar | 64 | YES | '' | 更新者 |
| update_time | datetime | - | YES | NULL | 更新时间 |
| remark | varchar | 500 | YES | NULL | 备注 |

**索引**:
- PRIMARY KEY: `user_id`
- UNIQUE KEY: `user_name`

### 2. sys_role (角色表)

**表名**: `sys_role`  
**表说明**: 角色信息表

**字段列表**:

| 字段名 | 类型 | 长度 | 允许空 | 默认值 | 说明 |
|--------|------|------|--------|--------|------|
| role_id | bigint | - | NO | - | 角色ID |
| role_name | varchar | 30 | NO | - | 角色名称 |
| role_key | varchar | 100 | NO | - | 角色权限字符串 |
| role_sort | int | - | NO | - | 显示顺序 |
| data_scope | char | 1 | NO | '1' | 数据范围(1=全部,2=自定义,3=本部门,4=本部门及以下,5=仅本人) |
| status | char | 1 | NO | '0' | 状态(0=正常,1=停用) |
| del_flag | char | 1 | NO | '0' | 删除标志(0=存在,2=删除) |
| create_by | varchar | 64 | YES | '' | 创建者 |
| create_time | datetime | - | YES | NULL | 创建时间 |
| update_by | varchar | 64 | YES | '' | 更新者 |
| update_time | datetime | - | YES | NULL | 更新时间 |
| remark | varchar | 500 | YES | NULL | 备注 |

---

## 🔄 可复用组件

### Service层
- `ISysUserService` - 用户管理服务
- `ISysRoleService` - 角色管理服务
- `ISysMenuService` - 菜单管理服务
- `ISysDeptService` - 部门管理服务
- `ISysDictTypeService` - 字典类型服务
- `ISysDictDataService` - 字典数据服务
- `ISysConfigService` - 参数配置服务

### 工具类
- `SecurityUtils` - 安全工具类（获取当前用户、加密密码等）
- `DictUtils` - 字典工具类
- `PermissionUtils` - 权限工具类

### 枚举类
- `UserStatus` - 用户状态枚举
- `DataScopeType` - 数据权限枚举

---

## 📦 依赖关系

### 依赖的模块
- `aiot-cloud-common` - 公共模块

### 被依赖的模块
- `aiot-cloud-iot` - IoT模块（使用用户、角色等）
- `aiot-cloud-app` - 应用模块
- 其他所有业务模块

---

## ⚠️ 注意事项

### 开发注意事项
1. 用户密码使用BCrypt加密，不可逆
2. 删除用户/角色时使用逻辑删除（del_flag=2）
3. 数据权限通过data_scope字段控制
4. 字典和参数配置有Redis缓存，修改后需清除缓存

### 已知问题
1. 用户导入功能暂不支持批量分配角色
2. 部门树最多支持5级

### 性能优化建议
1. 用户列表查询建议添加部门ID索引
2. 字典数据建议使用Redis缓存
3. 菜单树构建建议使用缓存

---

## 📝 变更历史

| 日期 | 版本 | 变更内容 | 变更人 |
|------|------|----------|--------|
| 2024-01-01 | 1.0.0 | 初始版本 | 系统管理员 |
| 2024-06-01 | 1.1.0 | 新增岗位管理功能 | 系统管理员 |
| 2025-01-15 | 1.2.0 | 更新知识库文档 | 系统管理员 |
