# 第三方策略调用接口
## url
https://112.26.198.149:19443/anyest/api/{channelNo}
## Format
JSON
## Request Method
POST
## Auth Required
false
## PathVariable
| name      | description  | required |
|-----------|--------------|----------|
| channelNo | 第三方渠道号 | true     |
|           |              |          |
## RequestBody
{
    "stgKey": "addcaqsaeepwwcpy",
    "uuid": "396fb4f5 8f1d4a7ded57865558f1b6c7",
    "xxx": "xxx",
    ...
}

* 说明：
* stgKey：决策key（必输，由我们提供）；
* uuid:app_id@_@use_seq （SM4加密，必输）；
* app_id:三方在银行编号，例：app_id:QUL20402005 全流量时代
## Sample
### request
* POST https://112.26.198.149:19443/anyest/api/{channelNo} 
* Accept: application/json 
* Content-Type: application/json 
* RequestBody: {
     "stgKey": "addcaqsaeepwwcpy",
     "uuid": "396fb4f58f1d4a7ded57865558f1b6c7",
     "eventTime": "20200415141005"
* }
## response
{"status":"SUCCESS",
"data"：{"eventId":"158814700261092436573",
"strategyCode":"EV33726",
"version":1,
"eventConsume":9
},
"consume":18,
"responseTimestamp":1588147002627,
"reason":null}
* 字段解释：
*   eventId：事件ID （标识一个事件）
*   strategyCode：策略CODE （之前ES的索引）
*   version：策略版本 
*   eventConsume：本次事件策略耗时(毫秒)