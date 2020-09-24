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

说明：stgKey：决策key（由我们提供）；uuid:app_id@_@use_seq SM4加密；app_id:三方在银行编号，例：app_id:QUL20402005 全流量时代



