# 用户角色

* [获取用户角色](#user-tag-获取用户角色)
* [添加用户角色](#user-tag-添加用户角色)

> 请及时更新文档 任何人发现文档和接口不符请及时通知团队维护者


## 获取用户角色

通用获取仪器控用户角色接口

```
GET: /v2/user/tag
```

##### 参数
``` javascript
{
    "user": '', //用户id
    "sortby": '',//排序字段（tag_name|tag_type|user|ctime）
    "order": ''
}
```
##### Response
``` javascript
Status: 200 OK
{	
	"total":2,
	"data":  [
	  {
	  	"id":"2",
	  	"user":"1",
	 	"tag_name":"admin",
	  	"tag_type":"role",
	  	"ctime":"2019-05-16 01:59:37"
	 },
	 ...
	]
}
```


## 添加用户

通用添加仪器控用户角色接口

POST: /v2/user/tag

##### 参数
``` javascript
{
    "user": '', //用户id
    "tag_name": '',//标签json['superadmin','admin','genne']
    "tag_type": ''//标签类型
}
```
##### Response
``` javascript
Status: 200 OK

{	
	'user': 1,
	'tag_name':{
		'genee','admin'
	},
	'tag_type':'role'
}
```