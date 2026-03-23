# IoT设备管理模块技术规范

**模块路径**: `aiot-cloud/aiot-cloud-modules/aiot-cloud-iot`  
**最后更新**: 2025-01-15  
**维护人**: IoT团队

---

## 📋 模块概述

### 模块职责
IoT设备管理模块，负责设备接入、设备管理、设备分组、设备告警、设备数据采集等功能。

### 技术栈
- 框架: Spring Boot 3.x + Spring Cloud Alibaba
- ORM: MyBatis-Plus 3.5.x
- 数据库: MySQL 8.0
- 缓存: Redis 7.x
- 消息队列: RocketMQ 5.x
- 协议: MQTT (Eclipse Paho)

---

## 📦 包结构规范

### 包前缀
```
com.neoway.iot
```

### 目录结构
```
com.neoway.iot/
├── controller/       # 控制器层
├── service/          # 服务层
│   └── impl/        # 服务实现
├── mapper/           # 数据访问层
├── domain/           # 领域模型
│   ├── entity/      # 实体类
│   ├── vo/          # 视图对象
│   └── dto/         # 数据传输对象
├── config/           # 配置类
├── mqtt/             # MQTT相关
└── utils/            # 工具类
```

---

## 🏷️ 命名规范

### 类命名

| 类型 | 命名规则 | 示例 |
|------|----------|------|
| Controller | IotXxxController | IotDeviceController |
| Service接口 | IIotXxxService | IIotDeviceService |
| Service实现 | IotXxxServiceImpl | IotDeviceServiceImpl |
| Mapper | IotXxxMapper | IotDeviceMapper |
| Entity | IotXxx | IotDevice |
| VO | IotXxxVo | IotDeviceVo |
| DTO | IotXxxDto | IotDeviceDto |

### 方法命名

| 操作 | 命名规则 | 示例 |
|------|----------|------|
| 查询列表 | selectIotXxxList | selectIotDeviceList |
| 查询单个 | selectIotXxxById | selectIotDeviceById |
| 新增 | insertIotXxx | insertIotDevice |
| 修改 | updateIotXxx | updateIotDevice |
| 删除 | deleteIotXxxById | deleteIotDeviceById |

---

## 🔌 接口规范

### 路由前缀
```
/iot/[功能]
```

示例:
- `/iot/device` - 设备管理
- `/iot/group` - 设备分组
- `/iot/alert` - 设备告警
- `/iot/data` - 设备数据

### 请求方法
- GET: 查询操作
- POST: 新增操作
- PUT: 修改操作
- DELETE: 删除操作

### 响应格式
```json
{
  "code": 200,
  "message": "操作成功",
  "data": {}
}
```

### 分页响应
```json
{
  "code": 200,
  "message": "操作成功",
  "data": {
    "total": 100,
    "rows": []
  }
}
```

---

## 🗄️ 数据库规范

### 表命名
```
iot_[表名]
```

示例:
- `iot_device` - 设备表
- `iot_device_group` - 设备分组表
- `iot_alert` - 告警表
- `iot_device_data` - 设备数据表

### 字段命名
- 使用小写字母和下划线
- 主键: `device_id`, `group_id`, `alert_id`
- 创建时间: `create_time`
- 更新时间: `update_time`
- 删除标志: `del_flag`

### 必备字段
```sql
create_time datetime DEFAULT NULL COMMENT '创建时间',
update_time datetime DEFAULT NULL COMMENT '更新时间',
del_flag char(1) DEFAULT '0' COMMENT '删除标志(0=存在,2=删除)'
```

---

## 📝 编码规范

### Controller层
```java
@RestController
@RequestMapping("/iot/device")
public class IotDeviceController extends BaseController {
    
    @Autowired
    private IIotDeviceService iotDeviceService;
    
    /**
     * 查询设备列表
     */
    @GetMapping("/list")
    public TableDataInfo list(IotDevice iotDevice) {
        startPage();
        List<IotDevice> list = iotDeviceService.selectIotDeviceList(iotDevice);
        return getDataTable(list);
    }
    
    /**
     * 获取设备详情
     */
    @GetMapping("/{deviceId}")
    public AjaxResult getInfo(@PathVariable Long deviceId) {
        return success(iotDeviceService.selectIotDeviceById(deviceId));
    }
    
    /**
     * 新增设备
     */
    @PostMapping
    public AjaxResult add(@RequestBody IotDevice iotDevice) {
        return toAjax(iotDeviceService.insertIotDevice(iotDevice));
    }
}
```

### Service层
```java
public interface IIotDeviceService {
    List<IotDevice> selectIotDeviceList(IotDevice iotDevice);
    IotDevice selectIotDeviceById(Long deviceId);
    int insertIotDevice(IotDevice iotDevice);
    int updateIotDevice(IotDevice iotDevice);
    int deleteIotDeviceById(Long deviceId);
}

@Service
public class IotDeviceServiceImpl implements IIotDeviceService {
    
    @Autowired
    private IotDeviceMapper iotDeviceMapper;
    
    @Override
    public List<IotDevice> selectIotDeviceList(IotDevice iotDevice) {
        return iotDeviceMapper.selectIotDeviceList(iotDevice);
    }
}
```

### Mapper层
```java
public interface IotDeviceMapper {
    List<IotDevice> selectIotDeviceList(IotDevice iotDevice);
    IotDevice selectIotDeviceById(Long deviceId);
    int insertIotDevice(IotDevice iotDevice);
    int updateIotDevice(IotDevice iotDevice);
    int deleteIotDeviceById(Long deviceId);
}
```

---

## ⚠️ 注意事项

1. 所有设备相关类名必须以`Iot`开头
2. 设备数据量大，查询时注意分页
3. 设备状态变更需要发送MQTT消息
4. 删除设备使用逻辑删除（del_flag=2）
5. 设备序列号（device_sn）必须唯一

---

## 📝 变更历史

| 日期 | 版本 | 变更内容 | 变更人 |
|------|------|----------|--------|
| 2024-01-01 | 1.0.0 | 初始版本 | IoT团队 |
| 2025-01-15 | 1.1.0 | 更新技术规范 | IoT团队 |
