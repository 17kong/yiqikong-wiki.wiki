# 绑定接口

* [获取多个地址](#user-content-获取多个地址)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者

## 获取多个地址

> 通用获取仪器控多地址接口

```
GET /address
```

### 参数

``` javascript
{
    "site": "geneegroup", // uuid
    "type": "jarvis", // 地址类型
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "total": 1,
  "data": {
      "jarvis": {
      "site": "geneegroup",
      "type": "jarvis",
      "url": "10.1.10.139",
      "port": "80",
      "path": "/jarvis"
    }
  }
}
```
