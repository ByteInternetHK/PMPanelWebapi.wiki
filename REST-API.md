> 全部接口均以json格式传输
<br>参数均以小驼峰方式命名
<br>对接的节点key需携带在header中的key字段

---

### 获取节点信息接口
此接口需根据具体后端节点类型去请求对应类型的接口

> GET /api/node

|参数名称|参数类型|是否必须|备注|
|:----:|:----:|:----:|:----:|
|type|string|true|节点类型,类型见下方|
|nodeId|number|true|节点id|

type为以下值
- ss
- v2ray
- trojan

返回值根据具体的节点类型有不同字段返回值

### 获取用户接口
> GET /api/users

|参数名称|参数类型|是否必须|备注|
|:----:|:----:|:----:|:----:|
|type|string|true|节点类型|
|nodeId|number|true|节点id|
|all|boolean|false|是否请求所有用户数据|

返回参数格式参考如下
```json
{
    "ret": 1,
    "data": {
        "addOrUpdate": [
            {
                "passwd": "N4NLCNR4",
                "speedlimit": 0,
                "id": 1,
                "uuid": "f82e2d2b-d31f-3d23-85d2-dfd6ac964581"
            }
        ],
        "delete": [
            {
                "id": 1
            }
        ]
    }
}
```

---

### 获取节点审计规则接口
> GET /api/rules

|参数名称|参数类型|是否必须|备注|
|:----:|:----:|:----:|:----:|
|type|string|true|节点类型|
|nodeId|number|true|节点id|

---

### 上报节点流量接口
此接口需根据具体后端去请求对应类型的接口

> POST /api/traffic

|参数名称|参数类型|是否必须|备注|
|:----:|:----:|:----:|:----:|
|type|string|true|节点类型,类型见下方|
|nodeId|number|true|节点id|
|up|number|true|本次上传流量|
|down|number|true|本次下载流量|
|users|list|true|本次用户流量,类型见下方|

type为以下值
- ss
- v2ray
- trojan

users为以下类型

|参数名称|参数类型|是否必须|备注|
|:----:|:----:|:----:|:----:|
|id|number|true|用户id|
|up|number|true|本次上传流量|
|down|number|true|本次下载流量|