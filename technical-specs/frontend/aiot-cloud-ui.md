# 管理前端技术规范

**项目路径**: `aiot-cloud-ui`  
**最后更新**: 2025-01-15  
**维护人**: 前端团队

---

## 📋 项目概述

### 项目定位
AIoT物联网平台管理端前端项目

### 技术栈
- 框架: Vue 2.6.x
- UI组件: Element UI 2.15.x
- 状态管理: Vuex
- 路由: Vue Router
- HTTP: Axios
- 构建工具: Webpack

---

## 📦 目录结构规范

```
src/
├── api/              # API接口
│   ├── iot/         # IoT模块API
│   └── system/      # 系统模块API
├── assets/           # 静态资源
├── components/       # 公共组件
├── layout/           # 布局组件
├── router/           # 路由配置
├── store/            # Vuex状态管理
├── utils/            # 工具类
└── views/            # 页面组件
    ├── iot/         # IoT模块页面
    └── system/      # 系统模块页面
```

---

## 🏷️ 命名规范

### 文件命名
- 组件文件: PascalCase (如 `DeviceList.vue`)
- 工具文件: camelCase (如 `request.js`)
- API文件: camelCase (如 `device.js`)

### 组件命名
```vue
<script>
export default {
  name: 'DeviceList',  // PascalCase
  components: {},
  data() {
    return {}
  }
}
</script>
```

### 方法命名
- 事件处理: `handleXxx` (如 `handleAdd`)
- 获取数据: `getXxx` (如 `getList`)
- 查询: `queryXxx` (如 `queryDevice`)

---

## 🔌 API封装规范

### API文件结构
```javascript
// src/api/iot/device.js
import request from '@/utils/request'

// 查询设备列表
export function listDevice(query) {
  return request({
    url: '/iot/device/list',
    method: 'get',
    params: query
  })
}

// 查询设备详情
export function getDevice(deviceId) {
  return request({
    url: '/iot/device/' + deviceId,
    method: 'get'
  })
}

// 新增设备
export function addDevice(data) {
  return request({
    url: '/iot/device',
    method: 'post',
    data: data
  })
}
```

---

## 📝 组件编码规范

### 页面组件结构
```vue
<template>
  <div class="app-container">
    <!-- 搜索区域 -->
    <el-form :model="queryParams" ref="queryForm" :inline="true">
      <el-form-item label="设备名称" prop="deviceName">
        <el-input v-model="queryParams.deviceName" placeholder="请输入设备名称" />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" icon="el-icon-search" @click="handleQuery">搜索</el-button>
        <el-button icon="el-icon-refresh" @click="resetQuery">重置</el-button>
      </el-form-item>
    </el-form>

    <!-- 操作按钮 -->
    <el-row :gutter="10" class="mb8">
      <el-col :span="1.5">
        <el-button type="primary" icon="el-icon-plus" @click="handleAdd">新增</el-button>
      </el-col>
    </el-row>

    <!-- 数据表格 -->
    <el-table v-loading="loading" :data="deviceList">
      <el-table-column label="设备名称" prop="deviceName" />
      <el-table-column label="操作" align="center">
        <template slot-scope="scope">
          <el-button size="mini" type="text" @click="handleUpdate(scope.row)">修改</el-button>
          <el-button size="mini" type="text" @click="handleDelete(scope.row)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <pagination
      v-show="total>0"
      :total="total"
      :page.sync="queryParams.pageNum"
      :limit.sync="queryParams.pageSize"
      @pagination="getList"
    />
  </div>
</template>

<script>
import { listDevice, getDevice, addDevice, updateDevice, delDevice } from "@/api/iot/device";

export default {
  name: "Device",
  data() {
    return {
      // 遮罩层
      loading: true,
      // 总条数
      total: 0,
      // 设备表格数据
      deviceList: [],
      // 查询参数
      queryParams: {
        pageNum: 1,
        pageSize: 10,
        deviceName: null
      }
    };
  },
  created() {
    this.getList();
  },
  methods: {
    /** 查询设备列表 */
    getList() {
      this.loading = true;
      listDevice(this.queryParams).then(response => {
        this.deviceList = response.rows;
        this.total = response.total;
        this.loading = false;
      });
    },
    /** 搜索按钮操作 */
    handleQuery() {
      this.queryParams.pageNum = 1;
      this.getList();
    },
    /** 重置按钮操作 */
    resetQuery() {
      this.resetForm("queryForm");
      this.handleQuery();
    }
  }
};
</script>
```

---

## ⚠️ 注意事项

1. 所有API调用必须通过封装的request方法
2. 表格数据必须使用v-loading显示加载状态
3. 分页组件统一使用Pagination组件
4. 表单验证使用Element UI的rules
5. 删除操作必须二次确认

---

## 📝 变更历史

| 日期 | 版本 | 变更内容 | 变更人 |
|------|------|----------|--------|
| 2024-01-01 | 1.0.0 | 初始版本 | 前端团队 |
| 2025-01-15 | 1.1.0 | 更新技术规范 | 前端团队 |
