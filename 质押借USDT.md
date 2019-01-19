# 质押借USDT相关接口
| 接口名称 | 请求方法   | 访问方式| 类型  |描述|需要验签
| ---|---| ---- | ---- |---- | ---  |
| 借币申请初始化 | [/v1/api/kushen/loan/apply/init](#借币申请初始化)|API|POST  Content-Type:application-json|借币申请初始化|Y|
| 借币申请 | [/v1/api/kushen/loan/apply](#借币申请)|API|POST Content-Type:application-json|借币申请|Y|
| 用户还款 | [/v1/api/kushen/loan/return](#用户还款)|API|POST Content-Type:application-json|用户还款|Y|
| 追加保证金 | [/v1/api/kushen/loan/deposit/add](#追加保证金)|API|POST Content-Type:application-json|追加保证金|Y|
| 取消订单 | [/v1/api/kushen/loan/cancel](#取消订单)|API|POST Content-Type:application-json|取消订单|Y|
| 订单搜索 | [/v1/api/kushen/loan/list](#订单搜索)|API|POST Content-Type:application-json|订单搜索|Y|
| 订单详情 | [/v1/api/kushen/loan/detail](#订单详情)|API|POST Content-Type:application-json|订单详情|Y|


## <a name="借币申请初始化">借币申请初始化</a>

```
POST /v1/api/kushen/loan/apply/init
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|varietyCode|是|string|质押币种编码||btc|
|mobile|是|string|手机|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
|interestRate|string|利率小数0.001|
|interestRatePercent|string|百分比 0.1|
|loanPrice|string|质押价格:1个币借多少USDT|
|minLoanDays|int|最小借款天数|
|minLoanInterestPercent|string|最小利息百分比 0.3|
|price|string|1个币对应USDT的市价|
|varietyList|list|允许质押的币种列表|

**允许质押的币种列表**

|参数名称|类型|描述
|---|----|----|
|name|string|币种名称:比特币|
|varietyCode|string|币种编码:btc|

### 请求示例:
```
{
    "varietyCode":"btc",
    "mobile":"1731"
}
```
### 响应示例:
```
{
    "body":{
        "interestRate":"0.001",
        "interestRatePercent":"0.100",
        "loanPrice":"1787.4800000000000000",
        "minLoanDays":3,
        "minLoanInterestPercent":"0.30",
        "price":"3574.9600000000",
        "varietyList":[{
            "name":"比特币",
            "varietyCode":"btc"
        }]
    },
    "code": 200,
    "msg": null
}
```

## <a name="借币申请">借币申请</a>

```
POST /v1/api/kushen/loan/apply
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|depositVarietyCode|是|string|质押币种编码||btc...|
|depositAmount|是|string|质押币种金额||
|loanAmount|是|string|借款金额|||
|mobile|是|string|手机|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
|loanSn|string|利率小数0.001|

### 请求示例:
```
{   
    "mobile":"17316227689",
    "depositVarietyCode":"btc",
    "depositAmount":"0.5",
    "loanAmount":"1000"
}
```
### 响应示例:
```
{
    "body": "JD111111",
    "code": 200,
    "msg": null
}
```


## <a name="用户还款">用户还款</a>

```
POST /v1/api/kushen/loan/return
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|amount|是|string|还款数量||
|loanSn|是|string|订单号|||
|mobile|是|string|手机|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

### 请求示例:
```
{   
    "mobile":"17316227689",
    "loanSn":"L123456",
    "amount":"0.5"
}
```
### 响应示例:
```
{
    "body":null,
    "code": 200,
    "msg": null
}
```

## <a name="追加保证金">追加保证金</a>

```
POST /v1/api/kushen/loan/deposit/add
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|amount|是|string|还款数量||
|loanSn|是|string|订单号|||
|mobile|是|string|手机|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

### 请求示例:
```
{   
    "mobile":"17316227689",
    "loanSn":"L123456",
    "amount":"0.5"
}
```
### 响应示例:
```
{
    "body":null,
    "code": 200,
    "msg": null
}
```

## <a name="取消订单">取消订单</a>

```
POST /v1/api/kushen/loan/cancel
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|loanSn|是|string|订单号|||
|mobile|是|string|手机|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

### 请求示例:
```
{   
    "mobile":"17316227689",
    "loanSn":"L123456"
}
```
### 响应示例:
```
{
    "body":null,
    "code": 200,
    "msg": null
}
```

## <a name="订单搜索">订单搜索</a>

```
POST /v1/api/kushen/loan/list
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|mobile|是|string|手机|||
|depositVarietyCode|string|抵押币种|
|status|否|int|订单状态||1-5|
|loanSn|否|string|订单号|||
|pageNumber|否|int|页码|1|大于0|
|pageSize|否|int|每页数量|10|大于0|


**订单状态status**

|参数名称|描述
|---|----|
|1|待处理|
|2|借币成功|
|3|借币失败|
|4|借币撤销|
|5|借币完成|


### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
|total|int|查询到的总数|
|list|list|数据项|

**数据项list**

|参数名称|类型|描述
|---|----|----|
|loanSn|string|订单号|
|status|int|订单状态|
|riskLevel|int|风险级别|
|riskType|int|风险类型|
|auditStatus|int|审核状态|
|forceStatus|int|风控状态|
|createTime|timestamp|申请时间|
|startDate|timestamp|开始时间|
|endDate|timestamp|借款结束时间|
|finishDate|timestamp|订单完成时间|
|depositVarietyCode|string|抵押币种编码|
|loanVarietyCode|string|借款币种代码|
|depositAmount|string|抵押金额|
|loanAmount|string|借款金额|
|shouldReturnTotal|string|应还总额|
|returnTotal|string|已还总额|
|withoutReturnTotal|string|未还总额|
|riskRate|string|风险比率|
|riskRateLabel|string|风险比率对应的文字|

**风险比率对应的文字**

|风险比率|riskRateLabel
|---|----|
|0.21|风险极低|
|0.42|风险低|
|0.70|中等风险|
|0.80|高风险|
|0.90|风险极高|

### 请求示例:
```
{
    "mobile":"17316227689",
    "pageNumber":"1",
    "pageSize":"20"
}
```
### 响应示例:
```
{
    "body":{
        "total":10,
        "list":[{
            "loanSn":"L00126",
            "status":2,
            "riskType":0,
            "riskLevel":0,
            "auditStatus":1,
            "forceStatus":1,
            "createTime":1547194161,
            "startDate":1547194161,
            "endDate":1547194161,
            "finishDate":1547194161,
            "depositVarietyCode":"btc",
            "loanVarietyCode":"usdt",
            "depositAmount":"1.200",
            "loanAmount":"53241",
            "shouldReturnTotal":"53300",
            "withoutReturnTotal":"59",
            "riskRate":"0.75",
            "riskRateLabel":"中等风险"
        }]
    },
    "code": 200,
    "msg": null
}
```

## <a name="订单详情">订单详情</a>

```
POST /v1/api/kushen/loan/detail
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|loanSn|是|string|订单号|||
|mobile|是|string|手机|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
|loanInfo|json|订单信息|
|addRecords|list|质押物追加记录|
|repayRecords|list|用户还款记录|
|forceRecord|json|平仓信息|

**平仓信息forceRecord**

|参数名称|类型|描述
|---|----|----|
|forceCreateTime|timestamp|系统平仓时间|
|forceClearCreateTime|timestamp|后台平仓清算时间|
|forceClearAmount|string|平仓数量|
|forceClearPrice|string|平仓价格|
|depositResidualAmount|string|抵押币种剩余数量|
|loanResidualAmount|string|借贷币种剩余数量|

**用户还款记录repayRecords**

|参数名称|类型|描述
|---|----|----|
|createTime|timestamp|追加时间|
|amount|string|金额|

**质押物追加记录addRecords**

|参数名称|类型|描述
|---|----|----|
|createTime|timestamp|追加时间|
|amount|string|金额|

**订单信息loanInfo**

|参数名称|类型|描述
|---|----|----|
|loanSn|string|订单号|
|status|int|订单状态|
|riskLevel|int|风险级别|
|riskType|int|风险类型|
|auditStatus|int|审核状态|
|forceStatus|int|风控状态|
|createTime|timestamp|申请时间|
|startDate|timestamp|开始时间|
|endDate|timestamp|借款结束时间|
|finishDate|timestamp|订单完成时间|
|depositVarietyCode|string|抵押币种编码|
|loanVarietyCode|string|借款币种代码|
|depositAmount|string|抵押金额|
|loanAmount|string|借款金额|
|shouldReturnTotal|string|应还总额|
|returnInterest|string|应还利息|
|withoutReturnTotal|string|未还总额|
|riskRate|string|风险比率|
|riskRateLabel|string|风险比率对应的文字|

### 请求示例:
```
{
    "mobile":"17316227689",
    "depositVarietyCode":"btc",
    "depositAmount":"0.5",
    "loanAmount":"1000"
}
```
### 响应示例:
```
{
    "body":{
        "loanInfo":{
            "loanSn":"L00126",
            "status":2,
            "riskType":0,
            "riskLevel":0,
            "auditStatus":1,
            "forceStatus":1,
            "createTime":1547194161,
            "startDate":1547194161,
            "endDate":1547194161,
            "finishDate":1547194161,
            "depositVarietyCode":"btc",
            "loanVarietyCode":"usdt",
            "depositAmount":"1.200",
            "loanAmount":"53241",
            "shouldReturnTotal":"53300",
            "withoutReturnTotal":"59",
            "riskRate":"0.75",
            "riskRateLabel":"中等风险"
        },
        "addRecords":[{
            "createTime":1547261380,
            "amount":"12.02"
        }],
        "repayRecords":[{
            "createTime":1547261380,
            "amount":"12.02"
        }],
        "repayRecords":{
            "forceCreateTime":1547261380,
            "forceClearCreateTime":1547261380,
            "forceClearAmount":"0.75",
            "forceClearPrice":"0.75",
            "depositResidualAmount":"0.75",
            "loanResidualAmount":"0.75"
        }
    },
    "code": 200,
    "msg": null
}
```


