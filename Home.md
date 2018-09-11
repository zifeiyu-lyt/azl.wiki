# 账户controller

<p>
## 查询账户信息
**URL:** http://localhost:8088/app/account/getAccount

**Type:** get

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─money|string|余额（单位:元）
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":895,
	"message":"success",
	"data":{
		"money":"8sh1dn"
	},
	"totalNum":871,
	"isSuccess":true
}
```

## 查询账户明细列表
**URL:** http://localhost:8088/app/account/listAccountLog

**Type:** get

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|流水id
└─userInfo|object|用户信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─userName|string|用户姓名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─headPhoto|string|用户头像
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─sex|int|性别
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─age|int|年龄
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─mobile|string|手机号
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─sexDesc|string|性别描述
└─money|string|现金（元）
└─remark|string|备注
└─createAt|string|时间
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":888,
	"message":"success",
	"data":{
		"id":291,
		"userInfo":{
			"userName":"胤祥.李",
			"headPhoto":"eabrp2",
			"sex":162,
			"age":61,
			"mobile":"15786695835",
			"sexDesc":"2v868p"
		},
		"money":"cy1iy4",
		"remark":"jr7t6f",
		"createAt":"8dlkfj"
	},
	"totalNum":453,
	"isSuccess":true
}
```

## 账户提现申请
**URL:** http://localhost:8088/app/account/createWithdrawCash

**Type:** post

**Content-Type:** application/x-www-form-urlencoded


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
bankCardId|int|银行卡id|true
amount|number|金额|true


**Request-example:**
```
smart-doc currently cannot provide examples of parameters for the RequestParam request mode.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":196,
	"message":"success",
	"data":{
		
	},
	"totalNum":416,
	"isSuccess":true
}
```

## 账户充值
**URL:** http://localhost:8088/app/account/recharge

**Type:** post

**Content-Type:** application/x-www-form-urlencoded


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
amount|number|金额|true
payType|int|支付类型:1; 微信支付;2; 阿里支付;3:余额支付|true


**Request-example:**
```
smart-doc currently cannot provide examples of parameters for the RequestParam request mode.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":636,
	"message":"success",
	"data":{
		
	},
	"totalNum":755,
	"isSuccess":true
}
```

# 区域controller

<p>
## 根据父id查询区域列表
**URL:** http://localhost:8088/app/area/listAreaByPid

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
areaPid|int|区域父id|true


**Request-example:**
```
{
	"areaPid":872
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|区域id
└─areaName|string|区域名称
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":81,
	"message":"success",
	"data":[
		{
			"id":622,
			"areaName":"胤祥.李"
		}
	],
	"totalNum":211,
	"isSuccess":true
}
```

# 银行卡 controller

<p>
## 查询银行卡列表
**URL:** http://localhost:8088/app/bankCard/listBankCard

**Type:** get

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|No comments found.
└─bankName|string|银行名
└─cardNo|string|卡号
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":49,
	"message":"success",
	"data":[
		{
			"id":180,
			"bankName":"胤祥.李",
			"cardNo":"lwlhrx"
		}
	],
	"totalNum":939,
	"isSuccess":true
}
```

## 新增银行卡
**URL:** http://localhost:8088/app/bankCard/addBankCard

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
id|int|id|true
name|string|持卡人|true
cardNo|string|卡号|true
bankName|string|银行名|true
establishBankName|string|开户行|true


**Request-example:**
```
{
	"id":959,
	"name":"胤祥.李",
	"cardNo":"utuj3r",
	"bankName":"胤祥.李",
	"establishBankName":"胤祥.李"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":351,
	"message":"success",
	"data":{
		
	},
	"totalNum":92,
	"isSuccess":true
}
```

## 更新银行卡
**URL:** http://localhost:8088/app/bankCard/updateBankCard

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
id|int|id|true
name|string|持卡人|true
cardNo|string|卡号|true
bankName|string|银行名|true
establishBankName|string|开户行|true


**Request-example:**
```
{
	"id":515,
	"name":"胤祥.李",
	"cardNo":"k1dkpj",
	"bankName":"胤祥.李",
	"establishBankName":"胤祥.李"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":120,
	"message":"success",
	"data":{
		
	},
	"totalNum":444,
	"isSuccess":true
}
```

## 删除银行卡
**URL:** http://localhost:8088/app/bankCard/delBankCard

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
id|int|id|true
name|string|持卡人|true
cardNo|string|卡号|true
bankName|string|银行名|true
establishBankName|string|开户行|true


**Request-example:**
```
{
	"id":345,
	"name":"胤祥.李",
	"cardNo":"cc9cxy",
	"bankName":"胤祥.李",
	"establishBankName":"胤祥.李"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":266,
	"message":"success",
	"data":{
		
	},
	"totalNum":510,
	"isSuccess":true
}
```

# banner controller

<p>
## 查询轮播图列表
**URL:** http://localhost:8088/app/banner/listBanner

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
type|int|类型 1:首页轮播，2：用户轮播|true


**Request-example:**
```
{
	"type":889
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


**Response-example:**
```
{
	"code":938,
	"message":"success",
	"data":[
		{
			"id":804,
			"content":"qdz7zb",
			"linkUrl":"www.xn---xn--btv-929mx08m.io",
			"desc":"bsuhcb",
			"imageUrl":"www.xn---xn--btv-929mx08m.io",
			"type":992
		}
	],
	"totalNum":187,
	"isSuccess":true
}
```

# 会诊费率设置controller

Created by zifei on 2018/8/26.
## 获取医生会诊费率信息
**URL:** http://localhost:8088/app/consultFeeSetting/getConsultFeeSetting

**Type:** get

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─basicRate|string|No comments found.
└─additionalRate|string|No comments found.
└─basicTime|int|No comments found.
└─additionalTime|int|No comments found.
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":485,
	"message":"success",
	"data":{
		"basicRate":"luy6lg",
		"additionalRate":"e7z0ir",
		"basicTime":307,
		"additionalTime":335
	},
	"totalNum":211,
	"isSuccess":true
}
```

## 保存或更新医生会诊费率信息
**URL:** http://localhost:8088/app/consultFeeSetting/saveOrUpdateConsultFeeSetting

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
basicRate|string|基础费率|true
additionalRate|string|追加费率|true


**Request-example:**
```
{
	"basicRate":"2xg8bc",
	"additionalRate":"w65nj5"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":672,
	"message":"success",
	"data":{
		
	},
	"totalNum":763,
	"isSuccess":true
}
```

# 医院相关controller

<p>
## 查询医院科室列表
**URL:** http://localhost:8088/app/hospital/listHospitalDepart

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
pageNum|int|第几页 从1开始|false
pageSize|int|每页多少条|false
hot|int|是否热门科室 0为否 1为是 不传查询所有|false
hospitalDepartPid|int|医院科室父id|true


**Request-example:**
```
{
	"pageNum":521,
	"pageSize":353,
	"hot":743,
	"hospitalDepartPid":27
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|科室id
└─departName|string|科室名称
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":649,
	"message":"success",
	"data":[
		{
			"id":916,
			"departName":"胤祥.李"
		}
	],
	"totalNum":137,
	"isSuccess":true
}
```

## 查询医院列表
**URL:** http://localhost:8088/app/hospital/listHospital

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
pageNum|int|第几页 从1开始|false
pageSize|int|每页多少条|false
cityId|int|城市id|false
keyWord|string|关键字|false


**Request-example:**
```
{
	"pageNum":860,
	"pageSize":211,
	"cityId":989,
	"keyWord":"uwk6e1"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|id
└─name|string|医院名称
└─levelName|string|医院等级名称
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":504,
	"message":"success",
	"data":[
		{
			"id":219,
			"name":"胤祥.李",
			"levelName":"胤祥.李"
		}
	],
	"totalNum":423,
	"isSuccess":true
}
```

# 图片上传操作类
## 图片上传
**URL:** http://localhost:8088/app/img/upload

**Type:** post

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─relativePath|string|相对路径
└─absolutePath|string|绝对路径
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":152,
	"message":"success",
	"data":{
		"relativePath":"grmprz",
		"absolutePath":"35zank"
	},
	"totalNum":381,
	"isSuccess":true
}
```

# 消息 controller

Created by zifei on 2018/8/31.
## 查询消息列表
**URL:** http://localhost:8088/app/msg/listMsg

**Type:** get

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|id
└─msg|string|消息
└─status|int|状态 0未查看，1已查看
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":911,
	"message":"success",
	"data":[
		{
			"id":245,
			"msg":"oroh4u",
			"status":495
		}
	],
	"totalNum":405,
	"isSuccess":true
}
```

## 修改消息状态
**URL:** http://localhost:8088/app/msg/updateMsgStatus

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
messageId|int|消息id|true


**Request-example:**
```
{
	"messageId":533
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":706,
	"message":"success",
	"data":{
		
	},
	"totalNum":675,
	"isSuccess":true
}
```

# 订单controller

Created by zifei on 2018/8/26.
## 查询订单列表
**URL:** http://localhost:8088/app/order/listOrder

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
status|int|订单状态（1：未完成  2：已完成）|true
orderId|int|订单id|true
keyWord|string|姓名/手机号|false


**Request-example:**
```
{
	"status":116,
	"orderId":911,
	"keyWord":"tmjdgt"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─status|int|状态（状态：，1未开始，3：进行中，4：已完成）
└─statusDesc|string|状态描述
└─doctorSchedulesRegion|string|医生排班区间
└─queueNo|string|排队号
└─disease|string|病情描述
└─suggest|string|医生建议
└─orderStartTime|string|订单开始时间
└─orderEndTime|string|订单结束时间
└─orderConsumeTime|string|订单消耗时间
└─totalFee|string|总费用
└─finishDesc|string|完成描述
└─waitNum|int|等待人数
└─orderComment|object|订单评价信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─id|int|id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─comment|string|订单评价
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─score|number|评分
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─date|string|评论日期
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─commentator|string|评论人
└─orderConditionImgList|array|病情图片列表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─conditionImgUrl|string|病情图片地址
└─sickInfo|object|患者信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─userName|string|用户姓名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─headPhoto|string|用户头像
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─sex|int|性别
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─age|int|年龄
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─mobile|string|手机号
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─sexDesc|string|性别描述
└─doctorInfo|object|医生信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─userName|string|用户姓名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─headPhoto|string|用户头像
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─sex|int|性别
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─age|int|年龄
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─mobile|string|手机号
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─sexDesc|string|性别描述
└─doctorAbsentTips|string|医生缺席提示
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":469,
	"message":"success",
	"data":[
		{
			"status":760,
			"statusDesc":"vbbtgj",
			"doctorSchedulesRegion":"bw5v5n",
			"queueNo":"6wzt73",
			"disease":"pxoy83",
			"suggest":"49mkz7",
			"orderStartTime":"2018-09-11 10:30:53",
			"orderEndTime":"2018-09-11 10:30:53",
			"orderConsumeTime":"2018-09-11 10:30:53",
			"totalFee":"7fh17b",
			"finishDesc":"ohnyib",
			"waitNum":93,
			"orderComment":{
				"id":71,
				"comment":"ctxv3p",
				"score":11.90,
				"date":"pqn0oo",
				"commentator":"0iylts"
			},
			"orderConditionImgList":[
				{
					"conditionImgUrl":"www.xn---xn--btv-929mx08m.io"
				}
			],
			"sickInfo":{
				"userName":"胤祥.李",
				"headPhoto":"9cukfs",
				"sex":577,
				"age":61,
				"mobile":"15786695835",
				"sexDesc":"v6u1uh"
			},
			"doctorInfo":{
				"userName":"胤祥.李",
				"headPhoto":"cgkfcz",
				"sex":842,
				"age":61,
				"mobile":"15786695835",
				"sexDesc":"e9wj9l"
			},
			"doctorAbsentTips":"r4be2d"
		}
	],
	"totalNum":633,
	"isSuccess":true
}
```

## 通过订单id查询订单
**URL:** http://localhost:8088/app/order/getOrderById

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
status|int|订单状态（1：未完成  2：已完成）|true
orderId|int|订单id|true
keyWord|string|姓名/手机号|false


**Request-example:**
```
{
	"status":36,
	"orderId":73,
	"keyWord":"jj7q2x"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─status|int|状态（状态：，1未开始，3：进行中，4：已完成）
└─statusDesc|string|状态描述
└─doctorSchedulesRegion|string|医生排班区间
└─queueNo|string|排队号
└─disease|string|病情描述
└─suggest|string|医生建议
└─orderStartTime|string|订单开始时间
└─orderEndTime|string|订单结束时间
└─orderConsumeTime|string|订单消耗时间
└─totalFee|string|总费用
└─finishDesc|string|完成描述
└─waitNum|int|等待人数
└─orderComment|object|订单评价信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─id|int|id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─comment|string|订单评价
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─score|number|评分
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─date|string|评论日期
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─commentator|string|评论人
└─orderConditionImgList|array|病情图片列表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─conditionImgUrl|string|病情图片地址
└─sickInfo|object|患者信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─userName|string|用户姓名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─headPhoto|string|用户头像
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─sex|int|性别
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─age|int|年龄
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─mobile|string|手机号
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─sexDesc|string|性别描述
└─doctorInfo|object|医生信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─userName|string|用户姓名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─headPhoto|string|用户头像
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─sex|int|性别
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─age|int|年龄
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─mobile|string|手机号
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─sexDesc|string|性别描述
└─doctorAbsentTips|string|医生缺席提示
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":415,
	"message":"success",
	"data":{
		"status":413,
		"statusDesc":"j2t02j",
		"doctorSchedulesRegion":"isjrey",
		"queueNo":"mjm5ox",
		"disease":"r9lyqg",
		"suggest":"wuj9ey",
		"orderStartTime":"2018-09-11 10:30:53",
		"orderEndTime":"2018-09-11 10:30:53",
		"orderConsumeTime":"2018-09-11 10:30:53",
		"totalFee":"7xzq3g",
		"finishDesc":"a39109",
		"waitNum":268,
		"orderComment":{
			"id":52,
			"comment":"s19oe0",
			"score":54.15,
			"date":"27lskn",
			"commentator":"w7vvsb"
		},
		"orderConditionImgList":[
			{
				"conditionImgUrl":"www.xn---xn--btv-929mx08m.io"
			}
		],
		"sickInfo":{
			"userName":"胤祥.李",
			"headPhoto":"7ib1gv",
			"sex":362,
			"age":61,
			"mobile":"15786695835",
			"sexDesc":"own4bl"
		},
		"doctorInfo":{
			"userName":"胤祥.李",
			"headPhoto":"0tu5k4",
			"sex":750,
			"age":61,
			"mobile":"15786695835",
			"sexDesc":"6elba7"
		},
		"doctorAbsentTips":"dkgucx"
	},
	"totalNum":804,
	"isSuccess":true
}
```

## 取消订单
**URL:** http://localhost:8088/app/order/cancelOrder

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
orderId|int|订单id|true
cancelReson|string|取消理由|true


**Request-example:**
```
{
	"orderId":282,
	"cancelReson":"9iw6jc"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":371,
	"message":"success",
	"data":{
		
	},
	"totalNum":999,
	"isSuccess":true
}
```

## 完成订单
**URL:** http://localhost:8088/app/order/finishOrder

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
orderId|int|订单id|true
suggest|string|医生建议|true
action|int|动作（1：完成订单并进行下一个 2：完成订单并结束当前时间段问诊）|true
duration|int|时长（单位：分钟）|false


**Request-example:**
```
{
	"orderId":211,
	"suggest":"ykg66t",
	"action":152,
	"duration":234
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":985,
	"message":"success",
	"data":{
		
	},
	"totalNum":909,
	"isSuccess":true
}
```

## 获取订单进行时长
**URL:** http://localhost:8088/app/order/getOrderDuration

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
status|int|订单状态（1：未完成  2：已完成）|true
orderId|int|订单id|true
keyWord|string|姓名/手机号|false


**Request-example:**
```
{
	"status":321,
	"orderId":442,
	"keyWord":"o35rmf"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":302,
	"message":"success",
	"data":41,
	"totalNum":294,
	"isSuccess":true
}
```

## 订单视频会诊
**URL:** http://localhost:8088/app/order/orderVideoConsult

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
orderId|int|orderId|true
action|int|执行动作（1：开始视频问诊 2：结束视频问诊）|true


**Request-example:**
```
{
	"orderId":726,
	"action":44
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":934,
	"message":"success",
	"data":{
		
	},
	"totalNum":361,
	"isSuccess":true
}
```

## 查询订单评价列表
**URL:** http://localhost:8088/app/order/listOrderComment

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
pageNum|int|第几页 从1开始|false
pageSize|int|每页多少条|false
userId|int|用户id|false
orderId|int|订单id|false


**Request-example:**
```
{
	"pageNum":500,
	"pageSize":359,
	"userId":652,
	"orderId":863
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|id
└─comment|string|订单评价
└─score|number|评分
└─date|string|评论日期
└─commentator|string|评论人
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":117,
	"message":"success",
	"data":[
		{
			"id":837,
			"comment":"9zm59n",
			"score":79.30,
			"date":"o4zh0d",
			"commentator":"ypya6c"
		}
	],
	"totalNum":275,
	"isSuccess":true
}
```

## 订单支付
**URL:** http://localhost:8088/app/order/payOrder

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
orderId|int|订单id|true
payType|int|支付类型:1; 微信支付;2; 阿里支付;3:余额支付|true


**Request-example:**
```
{
	"orderId":124,
	"payType":564
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":674,
	"message":"success",
	"data":{
		
	},
	"totalNum":151,
	"isSuccess":true
}
```

## 用户上传订单资料（病情描述、照片）
**URL:** http://localhost:8088/app/order/uploadOrderMaterial

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
orderId|int|订单id|true
disease|string|病情描述|true
orderConditionImgList|array|病情照片列表|true
└─conditionImgUrl|string|病情图片地址|true


**Request-example:**
```
{
	"orderId":152,
	"disease":"pcxzhe",
	"orderConditionImgList":[
		{
			"conditionImgUrl":"www.xn---xn--btv-929mx08m.io"
		}
	]
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":14,
	"message":"success",
	"data":{
		
	},
	"totalNum":859,
	"isSuccess":true
}
```

# 医生排班controller

Created by zifei on 2018/8/26.
## 查询两周内医生排班列表
**URL:** http://localhost:8088/app/schedule/listTwoWeekSchedule

**Type:** get

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─date|string|日期
└─scheduleList|array|排班列表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─id|int|主键id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─startTime|string|开始时间
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─endTime|string|结束时间
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─timeType|int|时间类型 1：上午 | 2：下午 | 3：晚上
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─num|int|能预约的个数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─hasBespeak|boolean|是否有人预约
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":898,
	"message":"success",
	"data":[
		{
			"date":"es7miv",
			"scheduleList":[
				{
					"id":550,
					"startTime":"2018-09-11 10:30:53",
					"endTime":"2018-09-11 10:30:53",
					"timeType":577,
					"num":40,
					"hasBespeak":true
				}
			]
		}
	],
	"totalNum":917,
	"isSuccess":true
}
```

## 获取医生排班信息
**URL:** http://localhost:8088/app/schedule/getSchedule

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
id|int|id|true
startTime|string|开始时间|true
endTime|string|结束时间|true
num|int|可预约人数|true
timeType|int|1：上午 | 2：下午 | 3：晚上|true


**Request-example:**
```
{
	"id":675,
	"startTime":"2018-09-11 10:30:53",
	"endTime":"2018-09-11 10:30:53",
	"num":502,
	"timeType":385
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|主键id
└─startTime|string|开始时间
└─endTime|string|结束时间
└─timeType|int|时间类型 1：上午 | 2：下午 | 3：晚上
└─num|int|能预约的个数
└─hasBespeak|boolean|是否有人预约
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":619,
	"message":"success",
	"data":{
		"id":549,
		"startTime":"2018-09-11 10:30:53",
		"endTime":"2018-09-11 10:30:53",
		"timeType":840,
		"num":26,
		"hasBespeak":true
	},
	"totalNum":901,
	"isSuccess":true
}
```

## 新增医生排班信息
**URL:** http://localhost:8088/app/schedule/addSchedule

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
id|int|id|true
startTime|string|开始时间|true
endTime|string|结束时间|true
num|int|可预约人数|true
timeType|int|1：上午 | 2：下午 | 3：晚上|true


**Request-example:**
```
{
	"id":662,
	"startTime":"2018-09-11 10:30:53",
	"endTime":"2018-09-11 10:30:53",
	"num":114,
	"timeType":966
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":570,
	"message":"success",
	"data":{
		
	},
	"totalNum":723,
	"isSuccess":true
}
```

## 更新医生排班信息
**URL:** http://localhost:8088/app/schedule/updateSchedule

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
id|int|id|true
startTime|string|开始时间|true
endTime|string|结束时间|true
num|int|可预约人数|true
timeType|int|1：上午 | 2：下午 | 3：晚上|true


**Request-example:**
```
{
	"id":569,
	"startTime":"2018-09-11 10:30:53",
	"endTime":"2018-09-11 10:30:53",
	"num":537,
	"timeType":591
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":223,
	"message":"success",
	"data":{
		
	},
	"totalNum":909,
	"isSuccess":true
}
```

## 删除医生排班信息
**URL:** http://localhost:8088/app/schedule/delSchedule

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
id|int|id|true
startTime|string|开始时间|true
endTime|string|结束时间|true
num|int|可预约人数|true
timeType|int|1：上午 | 2：下午 | 3：晚上|true


**Request-example:**
```
{
	"id":931,
	"startTime":"2018-09-11 10:30:53",
	"endTime":"2018-09-11 10:30:53",
	"num":355,
	"timeType":302
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":622,
	"message":"success",
	"data":{
		
	},
	"totalNum":751,
	"isSuccess":true
}
```

## 查询可用的医生排班列表
**URL:** http://localhost:8088/app/schedule/listValidSchedule

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
doctorId|int|医生id|true


**Request-example:**
```
{
	"doctorId":103
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|主键id
└─startTime|string|开始时间
└─endTime|string|结束时间
└─timeType|int|时间类型 1：上午 | 2：下午 | 3：晚上
└─num|int|能预约的个数
└─hasBespeak|boolean|是否有人预约
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":479,
	"message":"success",
	"data":[
		{
			"id":768,
			"startTime":"2018-09-11 10:30:53",
			"endTime":"2018-09-11 10:30:53",
			"timeType":33,
			"num":672,
			"hasBespeak":true
		}
	],
	"totalNum":177,
	"isSuccess":true
}
```

# 职称controller

<p>
## 查询职称列表
**URL:** http://localhost:8088/app/technicalTitle/listTechnicalTitle

**Type:** get

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─id|int|id
└─technicalTitle|string|职称
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":381,
	"message":"success",
	"data":{
		"id":982,
		"technicalTitle":"040k12"
	},
	"totalNum":861,
	"isSuccess":true
}
```

# 用户相关controller

<p>
## App用户注册
**URL:** http://localhost:8088/app/user/regAppUser

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
mobile|string|手机号|true
password|string|密码|true
validCode|string|校验码|true
type|int|客户类型（1：医生  2：app用户）|true
name|string|姓名|true
idCard|string|身份证号|true
provinceId|int|省份id|true
cityId|int|城市id|true
hospitalId|int|医院id|true
hospitalDepartId|int|医院科室id|true
technicalTitleId|int|职称id|true
descr|string|擅长描述|true
qualificationCertificateUrl|string|从业资格证书|true
titleCertificateUrl|string|职称资格证书|true
workCertificateUrl|string|工作证书|false
idPhotoFace|string|个人证件照正面|false
idPhotoCon|string|个人证件照反面|false


**Request-example:**
```
{
	"mobile":"15786695835",
	"password":"awysgs",
	"validCode":"26116",
	"type":462,
	"name":"胤祥.李",
	"idCard":"al8leo",
	"provinceId":139,
	"cityId":763,
	"hospitalId":681,
	"hospitalDepartId":490,
	"technicalTitleId":660,
	"descr":"50escj",
	"qualificationCertificateUrl":"www.xn---xn--btv-929mx08m.io",
	"titleCertificateUrl":"www.xn---xn--btv-929mx08m.io",
	"workCertificateUrl":"www.xn---xn--btv-929mx08m.io",
	"idPhotoFace":"ck6ibe",
	"idPhotoCon":"qyboh8"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":253,
	"message":"success",
	"data":{
		
	},
	"totalNum":260,
	"isSuccess":true
}
```

## 医生注册
**URL:** http://localhost:8088/app/user/regDoctor

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
mobile|string|手机号|true
password|string|密码|true
validCode|string|校验码|true
type|int|客户类型（1：医生  2：app用户）|true
name|string|姓名|true
idCard|string|身份证号|true
provinceId|int|省份id|true
cityId|int|城市id|true
hospitalId|int|医院id|true
hospitalDepartId|int|医院科室id|true
technicalTitleId|int|职称id|true
descr|string|擅长描述|true
qualificationCertificateUrl|string|从业资格证书|true
titleCertificateUrl|string|职称资格证书|true
workCertificateUrl|string|工作证书|false
idPhotoFace|string|个人证件照正面|false
idPhotoCon|string|个人证件照反面|false


**Request-example:**
```
{
	"mobile":"15786695835",
	"password":"8wccil",
	"validCode":"26116",
	"type":994,
	"name":"胤祥.李",
	"idCard":"nk5ztn",
	"provinceId":741,
	"cityId":193,
	"hospitalId":169,
	"hospitalDepartId":706,
	"technicalTitleId":341,
	"descr":"5t7fsj",
	"qualificationCertificateUrl":"www.xn---xn--btv-929mx08m.io",
	"titleCertificateUrl":"www.xn---xn--btv-929mx08m.io",
	"workCertificateUrl":"www.xn---xn--btv-929mx08m.io",
	"idPhotoFace":"dti33g",
	"idPhotoCon":"ldo3aw"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":518,
	"message":"success",
	"data":{
		
	},
	"totalNum":186,
	"isSuccess":true
}
```

## app用户登录
**URL:** http://localhost:8088/app/user/login

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
mobile|string|手机号|true
password|string|密码|true
deviceId|string|设备id|true


**Request-example:**
```
{
	"mobile":"15786695835",
	"password":"bk4ag6",
	"deviceId":"m8wh6f"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─userId|int|用户id
└─token|string|用户token
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":755,
	"message":"success",
	"data":{
		"userId":78,
		"token":"zir9zg"
	},
	"totalNum":227,
	"isSuccess":true
}
```

## 发送手机验证码到用户手机
**URL:** http://localhost:8088/app/user/sendUserMobileValidCode

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
mobile|string|手机号|true
type|int|类型（1：注册时发送验证码，找回密码发送验证码）|true


**Request-example:**
```
{
	"mobile":"15786695835",
	"type":739
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":847,
	"message":"success",
	"data":{
		
	},
	"totalNum":281,
	"isSuccess":true
}
```

## 重置密码
**URL:** http://localhost:8088/app/user/resetPassword

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
mobile|string|手机号|true
validCode|string|校验码|true


**Request-example:**
```
{
	"mobile":"15786695835",
	"validCode":"26116"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":265,
	"message":"success",
	"data":{
		
	},
	"totalNum":109,
	"isSuccess":true
}
```

## 获取用户信息
**URL:** http://localhost:8088/app/user/getUserInfo

**Type:** get

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─userName|string|用户姓名
└─headPhoto|string|用户头像
└─sex|int|性别
└─age|int|年龄
└─mobile|string|手机号
└─sexDesc|string|性别描述
└─hospital|object|医院信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─id|int|id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─name|string|医院名称
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─levelName|string|医院等级名称
└─hospitalDepart|object|医院科室信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─id|int|科室id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─departName|string|科室名称
└─technicaltitle|object|职称信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─id|int|id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─technicalTitle|string|职称
└─descr|string|擅长
└─consultNum|int|咨询人数
└─praiseRate|string|好评率
└─consultFeeSetting|object|会诊收费信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─basicRate|string|No comments found.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─additionalRate|string|No comments found.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─basicTime|int|No comments found.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─additionalTime|int|No comments found.
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":571,
	"message":"success",
	"data":{
		"userName":"胤祥.李",
		"headPhoto":"4zwn4s",
		"sex":154,
		"age":61,
		"mobile":"15786695835",
		"sexDesc":"yy1fou",
		"hospital":{
			"id":733,
			"name":"胤祥.李",
			"levelName":"胤祥.李"
		},
		"hospitalDepart":{
			"id":360,
			"departName":"胤祥.李"
		},
		"technicaltitle":{
			"id":596,
			"technicalTitle":"aqu2o1"
		},
		"descr":"c1x2qg",
		"consultNum":367,
		"praiseRate":"opygdl",
		"consultFeeSetting":{
			"basicRate":"z0cy55",
			"additionalRate":"kl4qb7",
			"basicTime":676,
			"additionalTime":924
		}
	},
	"totalNum":23,
	"isSuccess":true
}
```

## 获取医生二维码路径
**URL:** http://localhost:8088/app/user/getDoctorQrCodeUrl

**Type:** get

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":116,
	"message":"success",
	"data":"o0lz7j",
	"totalNum":104,
	"isSuccess":true
}
```

## 用户扫描二维码关注医生
**URL:** http://localhost:8088/app/user/concernedDoctor

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
doctorId|string|加密后的医生id|true


**Request-example:**
```
{
	"doctorId":"7qfsmc"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":895,
	"message":"success",
	"data":{
		
	},
	"totalNum":432,
	"isSuccess":true
}
```

## 修改密码
**URL:** http://localhost:8088/app/user/updatePassword

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
oldPassword|string|旧密码|true
newPassword|string|新密码|true


**Request-example:**
```
{
	"oldPassword":"94pdci",
	"newPassword":"i7hub8"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":78,
	"message":"success",
	"data":{
		
	},
	"totalNum":905,
	"isSuccess":true
}
```

## 查询用户/医生列表
**URL:** http://localhost:8088/app/user/listUser

**Type:** post

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
hospitalDepartId|int|医院科室id|false
keyWord|string|关键字(医院/医生/科室/擅长/疾病/地区)|false
isConcerned|int|是否关注（0：否，1：是  不传查询所有）|false
userType|int|用户类型(1：医生  2：app用户）|false


**Request-example:**
```
{
	"hospitalDepartId":804,
	"keyWord":"qsdyf3",
	"isConcerned":706,
	"userType":884
}
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─userName|string|用户姓名
└─headPhoto|string|用户头像
└─sex|int|性别
└─age|int|年龄
└─mobile|string|手机号
└─sexDesc|string|性别描述
└─hospital|object|医院信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─id|int|id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─name|string|医院名称
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─levelName|string|医院等级名称
└─hospitalDepart|object|医院科室信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─id|int|科室id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─departName|string|科室名称
└─technicaltitle|object|职称信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─id|int|id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─technicalTitle|string|职称
└─descr|string|擅长
└─consultNum|int|咨询人数
└─praiseRate|string|好评率
└─consultFeeSetting|object|会诊收费信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─basicRate|string|No comments found.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─additionalRate|string|No comments found.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─basicTime|int|No comments found.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─additionalTime|int|No comments found.
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":951,
	"message":"success",
	"data":[
		{
			"userName":"胤祥.李",
			"headPhoto":"ipo003",
			"sex":510,
			"age":61,
			"mobile":"15786695835",
			"sexDesc":"g9n6tb",
			"hospital":{
				"id":226,
				"name":"胤祥.李",
				"levelName":"胤祥.李"
			},
			"hospitalDepart":{
				"id":309,
				"departName":"胤祥.李"
			},
			"technicaltitle":{
				"id":316,
				"technicalTitle":"ludvdw"
			},
			"descr":"54cpzs",
			"consultNum":533,
			"praiseRate":"cdfhnp",
			"consultFeeSetting":{
				"basicRate":"esyg12",
				"additionalRate":"ug7ugu",
				"basicTime":181,
				"additionalTime":325
			}
		}
	],
	"totalNum":230,
	"isSuccess":true
}
```

# 版本相关controller

<p>
## 获取最新的版本信息
**URL:** http://localhost:8088/app/version/getLatestVersion

**Type:** get

**Content-Type:** application/x-www-form-urlencoded



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
code|int|返回编码,默认是请求失败的
message|string|返回消息
data|object|返回结果集,resp
└─versionName|string|No comments found.
└─versionNum|string|No comments found.
└─linkUrl|string|No comments found.
└─descr|string|No comments found.
totalNum|int|总数
isSuccess|boolean|是否成功


**Response-example:**
```
{
	"code":103,
	"message":"success",
	"data":{
		"versionName":"胤祥.李",
		"versionNum":"j52che",
		"linkUrl":"www.xn---xn--btv-929mx08m.io",
		"descr":"g2flwy"
	},
	"totalNum":961,
	"isSuccess":true
}
```

