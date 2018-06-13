# 绑定接口

* [获取多个地址](#user-content-获取多个地址)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者

## 获取多个地址

> 通用获取仪器控多地址接口

```
GET /equipment/address
```

### 参数

``` javascript
{
    "equipment": "hjk2j3nereyeih12ehda", // uuid
    "type": "jarvis", // 地址类型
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
      "type": "jarvis", //地址类型
      "address": "172.17.42.1", // 地址
    },
    ...
  ]
}
```
