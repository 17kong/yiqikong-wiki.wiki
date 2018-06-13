# 绑定接口

* [获取多个关注](#user-content-获取多个关注)
* [添加关注](#user-content-添加关注)
* [解除关注](#user-content-解除关注)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者

## 获取多个关注

> 通用获取仪器控多个关注接口

```
GET /user/follow
```

### 参数

``` javascript
{
  "user": 1, // 必填 用户id
  "source_name": "equipment", // 可选 节点标志
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "total": 200,
  "data": [
    {
      "user": 1, // 仪器控用户id
      "source_name": "equipment", // 关注对象名称
      "source_id": "b4cf8f257d55a0cc301696de94ea0b416c7d5b30" // 节点对象id
    },
    ...
  ]
}
```

## 添加关注

通用添加仪器控关注接口

```
POST /user/follow
```

> 添加关注接口

### 参数

``` javascript
{
  "user": 1, // 仪器控用户id
  "source_name": "equipment", // 关注对象名称
  "source_id": "b4cf8f257d55a0cc301696de94ea0b416c7d5b30", // 节点对象id
}
```

### 响应

``` javascript
Status: 200 OK
-
{
    "user": 1, // 仪器控用户id
    "source_name": "equipment", // 关注对象名称
    "source_id": "b4cf8f257d55a0cc301696de94ea0b416c7d5b30" // 节点对象id
}
```

``` javascript
Status: 400
用户ID不能为空!
SOURCE_ID不能为空!
SOURCE_NAME不能为空!

Status: 500 Internal Server Error
```

## 解除绑定

> 通用解除仪器控节点绑定接口
> 此处id为绑定记录的id

```
DELETE /user/follow/:id
```

### 响应

``` javascript
Status: 200 OK
-
true
```

``` javascript
Status: 404 没有找到对应的信息
```