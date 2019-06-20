# 质押借USDT相关接口
| 接口名称 | 请求方法   | 访问方式| 类型  |描述|需要验签
| ---|---| ---- | ---- |---- | ---  |
| 允许质押的币种 | [/v1/api/kushen/loan/variety/list](#允许质押的币种)|API|POST  Content-Type:application-json|允许质押的币种|Y|
| 借币申请初始化 | [/v1/api/kushen/loan/apply/init](#借币申请初始化)|API|POST  Content-Type:application-json|借币申请初始化|Y|
| 质押借贷比例 | [/v1/api/kushen/loan/rate](#质押借贷比例)|API|POST  Content-Type:application-json|质押借贷比例|Y|
| 借币利率 | [/v1/api/kushen/loan/interest](#借币利率)|API|POST  Content-Type:application-json|借币利率|Y|
| 借币申请 | [/v1/api/kushen/loan/apply](#借币申请)|API|POST Content-Type:application-json|借币申请|Y|
| 用户还款 | [/v1/api/kushen/loan/return](#用户还款)|API|POST Content-Type:application-json|用户还款|Y|
| 追加保证金 | [/v1/api/kushen/loan/deposit/add](#追加保证金)|API|POST Content-Type:application-json|追加保证金|Y|
| 取消订单 | [/v1/api/kushen/loan/cancel](#取消订单)|API|POST Content-Type:application-json|取消订单|Y|
| 订单搜索 | [/v1/api/kushen/loan/list](#订单搜索)|API|POST Content-Type:application-json|订单搜索|Y|
| 订单详情 | [/v1/api/kushen/loan/detail](#订单详情)|API|POST Content-Type:application-json|订单详情|Y|



## <a name="允许质押的币种">允许质押的币种</a>

```
POST /v1/api/kushen/loan/variety/list
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|openid|是|string|第三方id|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|list| 消息体 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
|name|string|币种名称:比特币|
|varietyCode|string|币种编码:btc|
|isPledge|boolean|是否允许质押 true有效 false |

### 请求示例:
```
{
    "openid":"xxx"
}
```
### 响应示例:
```
{
    "body":[{
        "name":"比特币",
        "varietyCode":"btc",
        "isPledge":true
    }],
    "code": 200,
    "msg": null
}
```

## <a name="借币申请初始化">借币申请初始化</a>

```
POST /v1/api/kushen/loan/apply/init
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|openid|是|string|第三方id|||
|varietyCode|否|string|币种编码||btc...(为空则返回所有可质押币种数据)|

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|list| 消息体 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
|varietyCode|string|质押币种|
|price|string|质押币种市价|
|loanPrice|string|质押价格(1个币借多少USDT)|
|minLoanDays|string|最小借款天数|
|interestRate|string|利率|
|interestRatePercent|string|利率百分比|
|minLoanInterestPercent|string|最小借款利息百分比|
|pledgeMin|string|最小质押数量|
|pledgeMaxRate|string|质押借贷比例|

### 请求示例:
```
{
    "openid":"xxx",
    "varietyCode":"btc"
}
```
### 响应示例:
```
{
    "body":[{
        "varietyCode":"btc",
        "price":"6.9",
        "loanPrice":"100",
        "minLoanDays":"3",
        "interestRate":"0.03",
        "interestRatePercent":"3",
        "minLoanInterestPercent":"6"
        "pledgeMin":"0.1",
        "pledgeMaxRate":"0.5"
    }],
    "code": 200,
    "msg": null
}
```

## <a name="借币利率">借币利率</a>

```
POST /v1/api/kushen/loan/interest
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|openid|是|string|第三方id|||
|varietyCode|是|string|币种编码||btc...|

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
|interestRate|string|利率|

### 请求示例:
```
{
    "openid":"xxx",
    "varietyCode":"btc"
}
```
### 响应示例:
```
{
    "body":{
        "interestRate":"0.03"
    }
    "code": 200,
    "msg": null
}
```

## <a name="质押借贷比例">质押借贷比例</a>

```
POST /v1/api/kushen/loan/rate
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|openid|是|string|第三方id|||
|varietyCode|是|string|币种编码||btc...|

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
|pledgeMin|string|最小质押数量|
|pledgeMaxRate|string|质押借贷比例|
|pledgeMinCurrency|string|抵押借款最小现金金额|

### 请求示例:
```
{
    "openid":"xxx",
    "varietyCode":"btc"
}
```
### 响应示例:
```
{
    "body":{
        "pledgeMin":"0.1",
        "pledgeMaxRate":"0.5"
    }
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
|openid|是|string|第三方id|||
|mobile|是|string|手机|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|string| 借贷订单号 |
|msg |否|string| 错误信息|


### 请求示例:
```
{   
    "mobile":"17316227689",
    "openid":"1731",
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
|openid|是|string|第三方id|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

### 请求示例:
```
{   
    "openid":"17316227689",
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
|openid|是|string|第三方id|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

### 请求示例:
```
{   
    "openid":"1731",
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
|openid|是|string|第三方id|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

### 请求示例:
```
{   
    "openid":"1731",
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
|openid|是|string|第三方id|||
|depositVarietyCode|否|string|抵押币种|
|status|否|int|订单状态||1-3|
|loanSn|否|string|订单号|||
|pageNumber|否|int|页码|1|大于0|
|pageSize|否|int|每页数量|10|大于0|


**订单状态status**

|参数名称|描述
|---|----|
|1|申请中|
|2|待还款|
|3|已完成（包含已完成 已取消 已平仓 平仓中）|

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
|depositVarietyCode|string|质押币种编码|
|depositAmount|string|质押金额|
|depositVarietyPrice|string|质押价格|
|depositForcePrice|string|强制平仓价格|
|riskRate|string|风险率|
|riskType|int|风险类型 1正常 2预警线之下 3平仓线之下|
|riskRateLevel|int|风险等级1 2 3 4 5|
|riskRateLabel|string|风险比率对应的文字|
|loanDay|int|借款天数|
|createTime|timestamp|申请时间|
|startDate|timestamp|借款开始时间|
|endDate|timestamp|借款到期时间|
|finishDate|timestamp|订单结束时间|
|loanVarietyCode|string|借款币种代码|
|loanAmount|string|借款金额|
|returnInterest|string|应还利息|
|loanInterest|string|借款利率|
|loanInterestPercent|string|借款利率百分比|
|allReturnTotal|string|本息合计|
|returnedTotal|string|已还总额|
|depositAddAmount|string|如果追加保证金，应该追加多少|
|shouldReturnTotal|string|应还总额|
|status|int|订单状态 1申请中 2待还款 3已完成 4已完成取消（用户取消 平台取消）5已完成平仓中 6已完成已平仓|
|cancelType|int|取消类型 1用户取消 2平台取消|
|recordList|List|还款记录|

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
    "openid":"1731",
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
            "cancelType":null,
            "createTime":1547194161,
            "startDate":1547194161,
            "endDate":1547194161,
            "finishDate":1547194161,
            "depositVarietyCode":"btc",
            "loanVarietyCode":"usdt",
            "depositAmount":"1.200",
            "depositVarietyPrice":"6000",
            "depositForcePrice":"3000",
            "loanDay":15,
            "returnInterest":"100",
            "loanInterest":"0.001",
            "loanInterestPercent":"0.1",
            "loanAmount":"53241",
            "allReturnTotal":"53341,
            "returnedTotal":"0",
            "depositAddAmount":"0",
            "shouldReturnTotal":"53341",
            "riskRate":"0.33",
            "riskRateLabel":"中等风险",
            "riskRateLevel":3,
            "riskType":1,
            "recordList":[{
                "createTime":1547261380,
                "amount":"12.02",
                "varietyCode":"usdt"
            }]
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
|openid|是|string|第三方id|||

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
|loanSn|string|订单号|
|depositVarietyCode|string|质押币种编码|
|depositAmount|string|质押金额|
|depositVarietyPrice|string|质押价格|
|depositForcePrice|string|强制平仓价格|
|riskRate|string|风险率|
|riskType|int|风险类型 1正常 2预警线之下 3平仓线之下|
|riskRateLevel|int|风险等级1 2 3 4 5|
|riskRateLabel|string|风险比率对应的文字|
|loanDay|int|借款天数|
|createTime|timestamp|申请时间|
|startDate|timestamp|借款开始时间|
|endDate|timestamp|借款到期时间|
|finishDate|timestamp|订单结束时间|
|loanVarietyCode|string|借款币种代码|
|loanAmount|string|借款金额|
|returnInterest|string|应还利息|
|loanInterest|string|借款利率|
|loanInterestPercent|string|借款利率百分比|
|allReturnTotal|string|本息合计|
|returnedTotal|string|已还总额|
|depositAddAmount|string|如果追加保证金，应该追加多少|
|shouldReturnTotal|string|应还总额|
|status|int|订单状态 1申请中 2待还款 3已完成 4已完成取消（用户取消 平台取消）5已完成平仓中 6已完成已平仓|
|cancelType|int|取消类型 1用户取消 2平台取消|
|recordList|List|还款记录|

**还款记录recordList**

|参数名称|类型|描述
|---|----|----|
|createTime|timestamp|创建时间|
|type|int|1还款 2追加保证金 3取消申请 4系统平仓 5平仓清算 6归还欠款|
|varietyCode|string|币种|
|amount|string|数量|
|amountTyoe|int|数量类型：0其他，1保证金，2借款，3利息|
|forceClearTotal|timestamp|平仓总额|
|forceClearPrice|string|平仓价格|
|forceClearAmount|string|平仓数量|
|forceRemainDepositAmount|string|平仓剩余质押数量|
|forceRemainLoanAmount|string|平仓剩余借款数量|


### 请求示例:
```
{
    "openid":"1731,
    "loanSn":"JC222222"
}
```
### 响应示例:
```
{
    "body":{
        "loanSn":"L00126",
        "status":2,
        "cancelType":null,
        "createTime":1547194161,
        "startDate":1547194161,
        "endDate":1547194161,
        "finishDate":1547194161,
        "depositVarietyCode":"btc",
        "loanVarietyCode":"usdt",
        "depositAmount":"1.200",
        "depositVarietyPrice":"6000",
        "depositForcePrice":"3000",
        "loanDay":15,
        "returnInterest":"100",
        "loanInterest":"0.001",
        "loanInterestPercent":"0.1",
        "loanAmount":"53241",
        "allReturnTotal":"53341,
        "returnedTotal":"0",
        "depositAddAmount":"0",
        "shouldReturnTotal":"53341",
        "riskRate":"0.33",
        "riskRateLabel":"中等风险",
        "riskRateLevel":3,
        "riskType":1,
        "recordList":[{
            "createTime":1547261380,
            "amount":"12.02",
            "amountTyoe":1,
            "type": 1,
            "varietyCode":"usdt"
        }]
    },
    "code": 200,
    "msg": null
}
```


