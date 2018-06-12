# 模板邮件

* [发送邮件](#user-content-发送邮件)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者

## 发送邮件

供yiqikong-user使用的相关模板邮件

```
POST /mail
```

> 目前模板名称包含如下:
> * activation 激活
> * regCode 注册验证码
> * resetCode 找回密码

### 参数

``` javascript
{
  "template": "templdate_name", // 模板邮件名称
  "to": "support@17kong.com", // 目标邮件地址
}
```

### 响应

``` javascript
Status: 200 OK
-
true
```

``` javascript
Status: 400 Bad Request
-
"找不到对应的邮件模板"
```