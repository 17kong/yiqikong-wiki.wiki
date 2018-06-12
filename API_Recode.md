# 使用记录
  * [获取单个使用记录](#user-content-获取单个使用记录)
  * [获取多个使用记录](#user-content-获取多个使用记录)

## 获取单个使用记录
通用获取单个使用记录接口
~~~
GET /record/:id
~~~

### 响应
~~~
Status: 200 OK
-
{
  "id":"2", // yiqikong_recode 记录id
  "user":"95057", // gappe_id
  "user_name":"李四", // 用户名称
  "equipment":"93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器控仪器ID
  "equipment_name":"仪器", // 仪器名称
  "start_time":"1528612584", // 开始时间
  "end_time":"0", // 结束时间
  "status":"0",
  "samples":"123", // 样品数
  "feedback":"", // 反馈
  "yiqikong_id":"7065" // 仪器控使用记录id
  "use_type_desc":"", // 备注
  "equipment_base64":"" // 图片base64
}
~~~

# 获取多个使用记录
~~~
GET /record
~~~

### 参数

``` javascript
{
  "equipment": 1, // 仪器控仪器ID
  "user": 1, // gappe_id
  "user_name": 2, // 用户名称
  "start_time": '1528612584', // 测样开始时间
  "end_time": '1528612584', // 测样开始时间
  "status": ["in", 1, 2, 3]
  "feedback":"", // 反馈
  "use_type_desc":"", // 备注
  "equipment_base64":"" // 图片base64
  "sortby": "name", // 排序字段
  "order": "desc", // 排序方式
  "limit": [0, 20], // 分页筛选
}
```

## 响应
~~~
Status: 200 OK
-
{}
  "total": N,
  "data": [
    {
      "id":"2", // yiqikong_recode 记录id
	  "user":"95057", // gappe_id
	  "user_name":"李四", // 用户名称
	  "equipment":"93724601f8c10f4953face21c4e9a472ef43cc46", // 仪器控仪器ID
	  "equipment_name":"仪器", // 仪器名称
	  "start_time":"1528612584", // 开始时间
	  "end_time":"0", // 结束时间
	  "status":"0",
	  "samples":"123", // 样品数
	  "feedback":"", // 反馈
	  "yiqikong_id":"7065" // 仪器控使用记录id
    },
    ...
  ]
}
~~~