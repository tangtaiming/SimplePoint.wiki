# 1.实体属性
|参数名称|参数命名|参数类型|数据库类型|是否可空|备注|
|------|-------|-------|-------|---|---|
|ID|ID|Integer|int(15)|否|主键|
|名称|title|String|varchar(300)|否||
|url|url|String|varchar(300)|否||
|图片地址|img|String|varchar(200)|是||
|标识|mark|Integer|int(2)|是|查询时使用这个字段进行排序|
|创建人|creatdId|Integer|int(15)|否||
|创建时间|creatdDate|String|varchar(45)|否||
|模块类型|type|Integer|int(3)|否||