# 预约接口

* [获取单个预约](#user-content-获取单个预约)
* [获取多个预约](#user-content-获取多个预约)
* [添加预约](#user-content-添加预约)
* [修改预约](#user-content-修改预约)
* [修改预约](#user-content-删除预约)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者

## 获取单个预约

通用获取仪器预约接口

```
GET /reserve/:id
```

> 此处id为仪器控-预约id

### 响应

``` javascript
Status: 200 OK
-
{
  "id": "仪器控预约id",
  "equipment": "仪器控仪器id",
  "user": "仪器控用户id",
  "start_time": "开始时间",
  "end_time": "结束时间",
  "title": "预约标题",
  "description": "描述",
  "type": "预约类型（预约、非预约）",
  "approval": "审批状态",
  "state": "订单状态",
  "is_send": "（1未发送、3已发送、4不发送）",
  "ctime": "创建时间",
}
```

## 获取多个预约

通用获取仪器控多预约接口

```
fetch /reserve
```

### 参数

``` javascript
{
  "equipment": "仪器控仪器id",
  "user": "仪器控用户id",
  "start_time": "开始时间",
  "end_time": "结束时间",
  "ctime": "开始时间",
  "type": "预约类型（预约、非预约）",
  "is_send": "（1未发送、3已发送、4不发送）",
  "sortby": "排序，可传入上述任一字段"
}
```

### 响应

``` javascript
Status: 200 OK
-
[
  {
  "id": "仪器控预约id",
  "equipment": "仪器控仪器id",
  "user": "仪器控用户id",
  "start_time": "开始时间",
  "end_time": "结束时间",
  "title": "预约标题",
  "description": "描述",
  "type": "预约类型（预约、非预约）",
  "approval": "审批状态",
  "state": "订单状态",
  "is_send": "（1未发送、3已发送、4不发送）",
  "ctime": "创建时间",
  }
]
```

## 添加预约

通用添加仪器控用户接口

```
POST /reserv
```

### 参数

``` javascript
{
  "equipment": "仪器控仪器id", // 必须
  "user": "仪器控用户id", // 必须
  "start_time": "开始时间", // 必须
  "end_time": "结束时间", // 必须
  "title": "预约标题",
  "description": "描述",
  "type": "预约类型（预约、非预约）",
  "is_send": "（1未发送、3已发送、4不发送）",
  "state": "订单状态",
  "ctime": "创建时间",
}
```

### 响应


``` javascript
Status: 200 OK
-
{
  "id": "仪器控预约id",
  "equipment": "仪器控仪器id",
  "user": "仪器控用户id",
  "start_time": "开始时间",
  "end_time": "结束时间",
  "title": "预约标题",
  "description": "描述",
  "type": "预约类型（预约、非预约）",
  "approval": "审批状态",
  "state": "订单状态",
  "is_send": "（1未发送、3已发送、4不发送）",
  "ctime": "创建时间",
}
```

``` javascript
Status: 400 Bad Request
Status: 403 Forbbiden
```

