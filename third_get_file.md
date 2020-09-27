# 第三方取文件接口
## url
https://112.26.198.149:19443/anyest/file/anyest/{channelNo}/
## login
username/password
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
## 目录结构
* ../
*  ├── yyyy
*      ├── mm
*         ├── dd
*             └── file
## 文件名
{channelNo}-{stgky}
例：QLLSD-nmjficekxeoexwka 
## 文件内容
* 第一行：总数N
* 第二行：custNo:xxxx,stgkey:xxxxx,time:xxxx,filexx:xxxx,filexx:xxxx
* .....
* 第N行：custNo:xxxx,stgkey:xxxxx,time:xxxx,filexx:xxxx,filexx:xxxx
* 说明：custNo，stgkey，time为固定字段；filexx:xxxx为可拓展字段，file为前缀,如fileUserNum:10

