# 用户仪器信息

* [获取用户仪器关联](#user-content-获取用户仪器关联)
* [添加用户仪器关联](#user-content-添加用户仪器关联)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者

## 获取用户仪器关联

通用获取用户仪器关联接口

```
GET /user/equipment:id
```

### 参数

``` javascript
{
  "gapperId": "1", // 可选 Gapper ID
  "type": 1, // 可选 类型
  "equipment": ['in', '93724601f8c10f4953face21c4e9a472ef43cc46'], // 可选 仪器
}
```

### 响应

``` javascript
Status: 200 OK
-
[
  {
    "id": 1, // ID
    "user": 1, // 用户ID
    "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器uuid
    "type": "1" // 机主
  }
]
```

## 添加用户仪器关联

通用添加用户仪器关联接口

```
POST /user/equipment
```

### 参数

``` javascript
{
  "user": "1", // 用户ID
  "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器uuid
  "type": "1", // 机主
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "id": 1, // ID
  "user": 1, // 用户ID
  "equipment": "93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器uuid
  "type": "1" // 机主
}
```

``` javascript
Status: 400 Bad Request
-
"用户ID不能为空"
"仪器UUID不能为空"
"没有找到对应的用户"
"Internal Server Error"
```