# 身份认证

* [进行认证](#user-content-进行认证)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者

## 进行认证

通过用户名密码进行身份认证

```
POST /auth
```

### 参数

``` javascript
{
  "username": "support@17kong.com", // 用户名
  "password": "password", // 用户密码
}
```

### 响应

``` javascript
Status: 200 OK
-
{
  "id": 1, // 用户ID
  "gapper_id": 1, // GapperID
  "email": "support@17kong.com", // 邮箱
  "name": "仪器控" // 用户昵称
}
```

``` javascript
Status: 400 Bad Request
-
"用户名密码错误"
```