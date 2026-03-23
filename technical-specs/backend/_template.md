# [模块名称] 技术规范

**模块路径**: `aiot-cloud/aiot-cloud-modules/aiot-cloud-[模块名]`  
**最后更新**: YYYY-MM-DD  
**维护人**: [姓名]

---

## 📋 模块概述

### 模块职责
[简要描述该模块的职责]

### 技术栈
- 框架: Spring Boot 3.x
- ORM: MyBatis-Plus
- 数据库: MySQL 8.0
- 缓存: Redis

---

## 📦 包结构规范

### 包前缀
```
com.neoway.[模块名]
```

### 目录结构
```
com.neoway.[模块名]/
├── controller/       # 控制器层
├── service/          # 服务层
│   └── impl/        # 服务实现
├── mapper/           # 数据访问层
├── domain/           # 领域模型
│   ├── entity/      # 实体类
│   ├── vo/          # 视图对象
│   └── dto/         # 数据传输对象
├── config/           # 配置类
└── utils/            # 工具类
```

---

## 🏷️ 命名规范

### 类命名

| 类型 | 命名规则 | 示例 |
|------|----------|------|
| Controller | XxxController | DeviceController |
| Service接口 | IXxxService | IDeviceService |
| Service实现 | XxxServiceImpl | DeviceServiceImpl |
| Mapper | XxxMapper | DeviceMapper |
| Entity | Xxx | Device |
| VO | XxxVo | DeviceVo |
| DTO | XxxDto | DeviceDto |

### 方法命名

| 操作 | 命名规则 | 示例 |
|------|----------|------|
| 查询列表 | selectXxxList | selectDeviceList |
| 查询单个 | selectXxxById | selectDeviceById |
| 新增 | insertXxx | insertDevice |
| 修改 | updateXxx | updateDevice |
| 删除 | deleteXxxById | deleteDeviceById |

---

## 🔌 接口规范

### 路由前缀
```
/[模块名]/[功能]
```

示例: `/iot/device`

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

---

## 🗄️ 数据库规范

### 表命名
```
[模块前缀]_[表名]
```

示例: `iot_device`

### 字段命名
- 使用小写字母和下划线
- 主键: `[表名]_id`
- 创建时间: `create_time`
- 更新时间: `update_time`
- 删除标志: `del_flag`

---

## 📝 编码规范

### Controller层
```java
@RestController
@RequestMapping("/[模块]/[功能]")
public class XxxController {
    
    @Autowired
    private IXxxService xxxService;
    
    @GetMapping("/list")
    public AjaxResult list(XxxQuery query) {
        return success(xxxService.selectXxxList(query));
    }
}
```

### Service层
```java
public interface IXxxService {
    List<Xxx> selectXxxList(XxxQuery query);
}

@Service
public class XxxServiceImpl implements IXxxService {
    
    @Autowired
    private XxxMapper xxxMapper;
    
    @Override
    public List<Xxx> selectXxxList(XxxQuery query) {
        return xxxMapper.selectXxxList(query);
    }
}
```

---

## ⚠️ 注意事项

1. 所有代码必须符合本规范
2. 特殊情况需要说明原因
3. 规范变更需要团队评审
