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
	"code":462,
	"message":"success",
	"data":{
		"money":"lf9y0c"
	},
	"totalNum":25,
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
	"code":955,
	"message":"success",
	"data":{
		"id":252,
		"userInfo":{
			"userName":"浩.白",
			"headPhoto":"4kvg44",
			"sex":449,
			"age":16,
			"mobile":"17766843614",
			"sexDesc":"x39zwe"
		},
		"money":"vde94k",
		"remark":"uh1a1y",
		"createAt":"mj2m8w"
	},
	"totalNum":620,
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
	"code":649,
	"message":"success",
	"data":{
		
	},
	"totalNum":902,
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
	"code":891,
	"message":"success",
	"data":{
		
	},
	"totalNum":336,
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
	"areaPid":840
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
	"code":619,
	"message":"success",
	"data":[
		{
			"id":814,
			"areaName":"浩.白"
		}
	],
	"totalNum":463,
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
	"code":383,
	"message":"success",
	"data":[
		{
			"id":389,
			"bankName":"浩.白",
			"cardNo":"km4q27"
		}
	],
	"totalNum":439,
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
	"id":899,
	"name":"浩.白",
	"cardNo":"8n9wwb",
	"bankName":"浩.白",
	"establishBankName":"浩.白"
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
	"code":245,
	"message":"success",
	"data":{
		
	},
	"totalNum":604,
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
	"id":154,
	"name":"浩.白",
	"cardNo":"n0i0tt",
	"bankName":"浩.白",
	"establishBankName":"浩.白"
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
	"code":98,
	"message":"success",
	"data":{
		
	},
	"totalNum":809,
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
	"id":893,
	"name":"浩.白",
	"cardNo":"mzop3y",
	"bankName":"浩.白",
	"establishBankName":"浩.白"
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
	"code":467,
	"message":"success",
	"data":{
		
	},
	"totalNum":225,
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
	"type":399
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
	"code":245,
	"message":"success",
	"data":[
		{
			"id":360,
			"content":"5e9heq",
			"linkUrl":"www.xn---xn--uf4a-pv4qs17d.org",
			"desc":"aqmbpb",
			"imageUrl":"www.xn---xn--uf4a-pv4qs17d.org",
			"type":28
		}
	],
	"totalNum":174,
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
	"code":401,
	"message":"success",
	"data":{
		"basicRate":"1v2t1r",
		"additionalRate":"rup1la",
		"basicTime":285,
		"additionalTime":587
	},
	"totalNum":198,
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
	"basicRate":"1pjsjo",
	"additionalRate":"x1eowk"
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
	"code":53,
	"message":"success",
	"data":{
		
	},
	"totalNum":698,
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
	"pageNum":790,
	"pageSize":541,
	"hot":53,
	"hospitalDepartPid":605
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
	"code":29,
	"message":"success",
	"data":[
		{
			"id":788,
			"departName":"浩.白"
		}
	],
	"totalNum":359,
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
	"pageNum":364,
	"pageSize":117,
	"cityId":613,
	"keyWord":"o4xfvl"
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
	"code":229,
	"message":"success",
	"data":[
		{
			"id":179,
			"name":"浩.白",
			"levelName":"浩.白"
		}
	],
	"totalNum":263,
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
	"code":457,
	"message":"success",
	"data":{
		"relativePath":"37r8yt",
		"absolutePath":"ltnks7"
	},
	"totalNum":186,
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
	"code":86,
	"message":"success",
	"data":[
		{
			"id":945,
			"msg":"an5iuy",
			"status":433
		}
	],
	"totalNum":62,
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
	"messageId":879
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
	"code":191,
	"message":"success",
	"data":{
		
	},
	"totalNum":431,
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
	"status":319,
	"orderId":529,
	"keyWord":"p6ywr3"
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
	"code":927,
	"message":"success",
	"data":[
		{
			"status":292,
			"statusDesc":"woqrk6",
			"doctorSchedulesRegion":"gd6hvl",
			"queueNo":"dw62oi",
			"disease":"88g8om",
			"suggest":"cltkk5",
			"orderStartTime":"2018-09-11 15:59:45",
			"orderEndTime":"2018-09-11 15:59:45",
			"orderConsumeTime":"2018-09-11 15:59:45",
			"totalFee":"t1jfuc",
			"finishDesc":"zyvauf",
			"waitNum":48,
			"orderComment":{
				"id":984,
				"comment":"lx6x2y",
				"score":76.20,
				"date":"7awdz3",
				"commentator":"xm2kvl"
			},
			"orderConditionImgList":[
				{
					"conditionImgUrl":"www.xn---xn--uf4a-pv4qs17d.org"
				}
			],
			"sickInfo":{
				"userName":"浩.白",
				"headPhoto":"8io27w",
				"sex":699,
				"age":16,
				"mobile":"17766843614",
				"sexDesc":"dk24zd"
			},
			"doctorInfo":{
				"userName":"浩.白",
				"headPhoto":"yrg289",
				"sex":370,
				"age":16,
				"mobile":"17766843614",
				"sexDesc":"299oub"
			},
			"doctorAbsentTips":"js44n7"
		}
	],
	"totalNum":848,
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
	"status":934,
	"orderId":55,
	"keyWord":"vawn6h"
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
	"code":223,
	"message":"success",
	"data":{
		"status":316,
		"statusDesc":"m06oa3",
		"doctorSchedulesRegion":"0zp14f",
		"queueNo":"4yq600",
		"disease":"59y5ag",
		"suggest":"s2ar1o",
		"orderStartTime":"2018-09-11 15:59:45",
		"orderEndTime":"2018-09-11 15:59:45",
		"orderConsumeTime":"2018-09-11 15:59:45",
		"totalFee":"tw9ddg",
		"finishDesc":"zupt88",
		"waitNum":733,
		"orderComment":{
			"id":272,
			"comment":"0uszn4",
			"score":21.32,
			"date":"bdfias",
			"commentator":"3asqp5"
		},
		"orderConditionImgList":[
			{
				"conditionImgUrl":"www.xn---xn--uf4a-pv4qs17d.org"
			}
		],
		"sickInfo":{
			"userName":"浩.白",
			"headPhoto":"51cxgg",
			"sex":406,
			"age":16,
			"mobile":"17766843614",
			"sexDesc":"c06u7p"
		},
		"doctorInfo":{
			"userName":"浩.白",
			"headPhoto":"qox69i",
			"sex":829,
			"age":16,
			"mobile":"17766843614",
			"sexDesc":"1f8bzr"
		},
		"doctorAbsentTips":"a8c9va"
	},
	"totalNum":93,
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
	"orderId":853,
	"cancelReson":"dd8mkz"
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
	"code":825,
	"message":"success",
	"data":{
		
	},
	"totalNum":762,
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
	"orderId":391,
	"suggest":"gambl7",
	"action":576,
	"duration":333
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
	"code":409,
	"message":"success",
	"data":{
		
	},
	"totalNum":650,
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
	"status":492,
	"orderId":539,
	"keyWord":"5wl7ur"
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
	"code":777,
	"message":"success",
	"data":378,
	"totalNum":920,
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
	"orderId":443,
	"action":519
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
	"code":568,
	"message":"success",
	"data":{
		
	},
	"totalNum":532,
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
	"pageNum":77,
	"pageSize":334,
	"userId":132,
	"orderId":837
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
	"code":357,
	"message":"success",
	"data":[
		{
			"id":740,
			"comment":"dusr1j",
			"score":88.18,
			"date":"ga5baz",
			"commentator":"wcea08"
		}
	],
	"totalNum":501,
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
	"orderId":611,
	"payType":82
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
	"code":755,
	"message":"success",
	"data":{
		
	},
	"totalNum":879,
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
	"orderId":729,
	"disease":"a06juo",
	"orderConditionImgList":[
		{
			"conditionImgUrl":"www.xn---xn--uf4a-pv4qs17d.org"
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
	"code":370,
	"message":"success",
	"data":{
		
	},
	"totalNum":879,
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
	"code":712,
	"message":"success",
	"data":[
		{
			"date":"jd2mon",
			"scheduleList":[
				{
					"id":748,
					"startTime":"2018-09-11 15:59:45",
					"endTime":"2018-09-11 15:59:45",
					"timeType":941,
					"num":654,
					"hasBespeak":true
				}
			]
		}
	],
	"totalNum":368,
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
	"id":629,
	"startTime":"2018-09-11 15:59:45",
	"endTime":"2018-09-11 15:59:45",
	"num":515,
	"timeType":239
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
	"code":721,
	"message":"success",
	"data":{
		"id":815,
		"startTime":"2018-09-11 15:59:45",
		"endTime":"2018-09-11 15:59:45",
		"timeType":854,
		"num":620,
		"hasBespeak":true
	},
	"totalNum":96,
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
	"id":943,
	"startTime":"2018-09-11 15:59:45",
	"endTime":"2018-09-11 15:59:45",
	"num":941,
	"timeType":374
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
	"code":762,
	"message":"success",
	"data":{
		
	},
	"totalNum":973,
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
	"id":735,
	"startTime":"2018-09-11 15:59:45",
	"endTime":"2018-09-11 15:59:45",
	"num":938,
	"timeType":497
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
	"code":470,
	"message":"success",
	"data":{
		
	},
	"totalNum":308,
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
	"id":239,
	"startTime":"2018-09-11 15:59:45",
	"endTime":"2018-09-11 15:59:45",
	"num":670,
	"timeType":292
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
	"code":462,
	"message":"success",
	"data":{
		
	},
	"totalNum":55,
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
	"doctorId":754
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
	"code":328,
	"message":"success",
	"data":[
		{
			"id":273,
			"startTime":"2018-09-11 15:59:45",
			"endTime":"2018-09-11 15:59:45",
			"timeType":850,
			"num":553,
			"hasBespeak":true
		}
	],
	"totalNum":962,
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
	"code":236,
	"message":"success",
	"data":{
		"id":605,
		"technicalTitle":"9dega4"
	},
	"totalNum":388,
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
	"mobile":"17766843614",
	"password":"36foeu",
	"validCode":"38289",
	"type":966,
	"name":"浩.白",
	"idCard":"7byt8a",
	"provinceId":614,
	"cityId":261,
	"hospitalId":705,
	"hospitalDepartId":660,
	"technicalTitleId":384,
	"descr":"sk94cr",
	"qualificationCertificateUrl":"www.xn---xn--uf4a-pv4qs17d.org",
	"titleCertificateUrl":"www.xn---xn--uf4a-pv4qs17d.org",
	"workCertificateUrl":"www.xn---xn--uf4a-pv4qs17d.org",
	"idPhotoFace":"vt7a5c",
	"idPhotoCon":"9aimum"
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
	"code":17,
	"message":"success",
	"data":{
		
	},
	"totalNum":705,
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
	"mobile":"17766843614",
	"password":"pk5rbw",
	"validCode":"38289",
	"type":273,
	"name":"浩.白",
	"idCard":"kimc6g",
	"provinceId":810,
	"cityId":764,
	"hospitalId":801,
	"hospitalDepartId":933,
	"technicalTitleId":684,
	"descr":"9wuzbo",
	"qualificationCertificateUrl":"www.xn---xn--uf4a-pv4qs17d.org",
	"titleCertificateUrl":"www.xn---xn--uf4a-pv4qs17d.org",
	"workCertificateUrl":"www.xn---xn--uf4a-pv4qs17d.org",
	"idPhotoFace":"xhgskg",
	"idPhotoCon":"2waory"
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
	"code":559,
	"message":"success",
	"data":{
		
	},
	"totalNum":20,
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
	"mobile":"17766843614",
	"password":"8hd2u5",
	"deviceId":"das67e"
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
	"code":761,
	"message":"success",
	"data":{
		"userId":5,
		"token":"w3ralm"
	},
	"totalNum":893,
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
	"mobile":"17766843614",
	"type":443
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
	"code":919,
	"message":"success",
	"data":{
		
	},
	"totalNum":118,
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
	"mobile":"17766843614",
	"validCode":"38289"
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
	"code":39,
	"message":"success",
	"data":{
		
	},
	"totalNum":493,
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
	"code":617,
	"message":"success",
	"data":{
		"userName":"浩.白",
		"headPhoto":"0ryge5",
		"sex":503,
		"age":16,
		"mobile":"17766843614",
		"sexDesc":"eu8nsg",
		"hospital":{
			"id":298,
			"name":"浩.白",
			"levelName":"浩.白"
		},
		"hospitalDepart":{
			"id":973,
			"departName":"浩.白"
		},
		"technicaltitle":{
			"id":615,
			"technicalTitle":"3jpt05"
		},
		"descr":"ara1gm",
		"consultNum":926,
		"praiseRate":"62zckz",
		"consultFeeSetting":{
			"basicRate":"3vx23q",
			"additionalRate":"37csck",
			"basicTime":364,
			"additionalTime":559
		}
	},
	"totalNum":547,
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
	"code":381,
	"message":"success",
	"data":"8sd8po",
	"totalNum":3,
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
	"doctorId":"jmyqso"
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
	"code":229,
	"message":"success",
	"data":{
		
	},
	"totalNum":53,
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
	"oldPassword":"jzjlm6",
	"newPassword":"zyq23k"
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
	"code":525,
	"message":"success",
	"data":{
		
	},
	"totalNum":682,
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
	"hospitalDepartId":179,
	"keyWord":"jxycyg",
	"isConcerned":967,
	"userType":467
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
	"code":42,
	"message":"success",
	"data":[
		{
			"userName":"浩.白",
			"headPhoto":"zas8h5",
			"sex":751,
			"age":16,
			"mobile":"17766843614",
			"sexDesc":"ucc99z",
			"hospital":{
				"id":103,
				"name":"浩.白",
				"levelName":"浩.白"
			},
			"hospitalDepart":{
				"id":190,
				"departName":"浩.白"
			},
			"technicaltitle":{
				"id":163,
				"technicalTitle":"3d6ert"
			},
			"descr":"n3i28p",
			"consultNum":585,
			"praiseRate":"5spjqz",
			"consultFeeSetting":{
				"basicRate":"tlyak3",
				"additionalRate":"lc50ae",
				"basicTime":322,
				"additionalTime":538
			}
		}
	],
	"totalNum":836,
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
	"code":801,
	"message":"success",
	"data":{
		"versionName":"浩.白",
		"versionNum":"wtfacn",
		"linkUrl":"www.xn---xn--uf4a-pv4qs17d.org",
		"descr":"1grrct"
	},
	"totalNum":178,
	"isSuccess":true
}
```

