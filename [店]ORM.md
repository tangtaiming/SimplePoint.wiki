# 1.实体属性
|参数名称|参数命名|参数类型|数据库类型|是否可空|备注|
|------|-------|-------|-------|---|---|
|ID|ID|Integer|int(15)|否|主键|
|店铺ID|sortId|Integer|int(15)|否||
|店名|name|String|varchar(110)|否||
|评分|reviewScores|Double|double(4,2)|否||
|销售量(月)|salesQuantity|Integer|int(8)|否||
|销售量(总)|salesAllQuantity|Integer|int(8)|否||
|起送价格|sendThePrice|Integer|int(3)|否||
|配送费用|distributionCost|Integer|int(3)|否||
|送餐时间|shopHours|String|varchar(3)|否||
|送餐及时率|shopReach|Integer|int(3)|否||
|收藏数量|collectQuantity|Integer|int(8)|否||
|营业时间|businessDate|String|varchar(45)|否||
|地址|address|String|varchar(400)|否||
|电话|phone|String|varchar(100)|否||
|url|url|String|varchar(400)|否||
|店铺状态|status|Integer|int(2)|否||
|类型|sortTypeId|Integer|int(3)|否|店铺属于哪家外面网址 比如美团，百度等|
|创建时间|creatdDate|String|varchar(45)|否||
|学校|schoolId|Integer|int(8)|否||
|创建人|createId|Integer|int(8)|否|创建这条记录的用户|
|首单优惠|firstOrder|String|varchar(250)|是||
|减免|minusExempt|String|varchar(250)|是||
|达到就送|give|String|varchar(250)|是||
|修改时间|updateDate|String|varchar(45)|否||