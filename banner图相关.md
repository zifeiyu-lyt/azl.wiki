
# banner controller
<p>
## 查询轮播图列表
**URL:** http://host:port/app/banner/listBanner

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
type|int|类型 1:首页轮播，2：用户轮播|true


**Request-example:**
```
{
	"type":902
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|id
└─content|string|内容
└─linkUrl|string|链接地址
└─desc|string|描述
└─imageUrl|string|图片地址
└─type|int|类型:(1:首页轮播，2：用户轮播)
totalNum|int|总数
isSuccess|boolean|是否成功
sysTime|string|系统时间


**Response-example:**
```
{
	"code":571,
	"message":"success",
	"data":[
		{
			"id":449,
			"content":"ktcqav",
			"linkUrl":"www.xn---xn--5i5a-kj7qk82p.net",
			"desc":"wen83r",
			"imageUrl":"www.xn---xn--5i5a-kj7qk82p.net",
			"type":582
		}
	],
	"totalNum":667,
	"isSuccess":true,
	"sysTime":"2018-11-17 10:44:59"
}
```

