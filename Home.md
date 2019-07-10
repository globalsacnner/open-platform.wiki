#  对接文档
**_v1.3版本 最后更新时间 2019-03-27_**

                          特别声明
      在阅读此文档前请仔细阅读以下声明，否则造成的一切后果，本公司概不负责。
      如对本公司造成任何损失，本公司有权追究责任。
       1. 本文档仅限内部使用，未经允许不得泄露。
       2. 本文档中所有内容都有可能做出修改，请保持文档的为最新版本。
       3. 本文档中提供的API使用前请联系技术人员。
       4. 本文档中发现任何错误请及时联系技术人员。
       5. 本公司保留对本文档的所有解释权利。

@toc

## 接入说明

### 接口地址

| 测试环境                                                       | 正式环境                                                  |
| ---------------------------------------------------------- | ----------------------------------------------------- |
| <无> | <http://openplatform.gegejia.com/openPlatform.do> |

### 接口方式

* HTTP POST APPLICATION_JSON格式 UTF8编码
* 第三方提供请求验签方式(保持和[格家]统一)
* 回传系统级别验签方式

### 公共请求参数

| 参数         | 类型     | 必填 |             描述 |                示例值 |
| ---------- | ------ | ---: |  ------------: | -----------------: |
| appKey     | String |    是 |    分配给开发者的应用ID |   2014072300007142 |
| bizContent | String |    是 |      业务参数集合，统一使用json转String放入data | {"data":{"userName":"123"}} |
| charset    | String |    是 | 编码类型 设置为utf-8 |              utf-8 |
| method     | String |    是 |    接口名称 |  ggj.trade.wap.pay |
| nonce      | String |    是 |     随机正整数 |              12345 |
| sign       | String |    是 |  签名(md5) |    查看例子 |
| timeStamp | String |  是 |   时间戳 13位字符串 |      123456789101 |
| version    | String | 是 | 调用的接口版本 默认空字符串 |                “” |
| authToken   | String | 否 | 商户授权token 只有需要授权的API才需要传入 (线下给) | 123123123123 |

### 返回参数

| 字段| 类型| 描述|
| --------- | -------- | --: |
| code|String|开放平台返回码 30000|
|msg|String| 开放平台返回码信息|
| subCode|String|开放平台子返回码|
| subMsg| String|开放平台子返回码信息|
|sign|String|返回签名（用于验签返回确实是对方）|
|data|     String|返回数据|
|requestId|     String|请求标识|
|successful|     String|请求是否成功|

### 请求签名

* 假定appKecret为 d6991e05ad674f7081e521db4d5f27e1
* appKecret为 164d4df68904497296dd2bb79f1f5d82

1. 根据API文档构造bizContent对象 “{“users”:[[{“address”:[{“road”:”古墩路”,”street”:”杭州市西湖区古墩路501-1-1”}],”id”:1,”userName”:”林德相”}]]}”
2. 构造所有的公共请求参数
`{method=openplatform.gatewayadmin.queryuserbyuserlistlist, version=, timeStamp=123456789101, nonce=123, charset=utf-8, appKey=3f3c59d388484da391a318485708b7ff, bizContent={"users":[[{"address":[{"road":"古墩路","street":"杭州市西湖区古墩路501-1-1"}],"id":1,"userName":"林德相"}]]}, authToken=sdasdasdasdasdqweqw123}`
3. 对参数进行排序，按照key的ASCII进行生序排序，得到排序后的参数列表
`[appKey, authToken, bizContent, charset, method, nonce, timeStamp, version]`
4. 按照{appSecret}{key1}{value1}…{keyn}{valuen}{appSecret}的格式组装参数得到如下
`164d4df68904497296dd2bb79f1f5d82appKey3f3c59d388484da391a318485708b7ffauthTokensdasdasdasdasdqweqw123bizContent{"users":[[{"address":[{"road":"古墩路","street":"杭州市西湖区古墩路501-1-1"}],"id":1,"userName":"林德相"}]]}charsetutf-8methodopenplatform.gatewayadmin.queryuserbyuserlistlistnonce123timeStamp123456789101version164d4df68904497296dd2bb79f1f5d82`
5. 将上述的字符串MD5编码得到：c02f29a4d55d5245cb94665f24cb94d9
6. 将签名结果的字符串转化成大写字符串：C02F29A4D55D5245CB94665F24CB94D9
7. 将签名结果赋值给sign

### 返回示例

- 返回示例
```java
{
    "code": "0",
    "code_msg": "SUCCESS",
    "data": "hello! 123",
    "requestId": "adc0ef43-4b40-426e-9f64-ec8000c55f57",
    "sign": "34F35E5837F8CECF99164070FB5F4523",
}
```

- 返回失败
```java
{
    "code": "10000",
    "msg": "isp.service_businedd_error",
    "sign": "34F35E5837F8CECF99164070FB5F4523",
    "requestId": "adc0ef43-4b40-426e-9f64-ec8000c55f57",
    "subCode": "业务自定义异常码",
    "subMsg": "业务自定义异常信息",
    "successful": false
}
```

### 开放平台错误返回码

| code(返回码)         | msg(返回码信息)     | subCode(子返回码 |             subMsg(子返回码信息) |
| ---------- | ------ | ---: |  ------------: |
| 0 | SUCCESS |  |  | 
| 10000 | 业务异常 | platform.service_business_error | 对应业务错误码，明细错误码和解决方案请参见具体的API接口文档 | 
| 20000 | 服务暂不可用(网关自身的未知错误) | platform.gateway_unknown_error | 请联系开发解决 | 
| 20001 | 服务暂不可用(业务系统不可用) | isv.service_invoke_system_error | 请联系开发解决 | 
| 30000 | 缺少路由地址参数 | isv.missing_route_method | 检查请求参数，缺少method参数 | 
| 30001 | 缺少appKey参数 | isv.missing_app_key | 检查请求参数，缺少appKey参数 | 
| 30002 | 缺少版本路由版本参数 | isv.missing_route_method_version | 检查请求参数, 缺少version参数 | 
| 30003 | 缺少签名参数 | isv.missing_sign | 检查请求参数, 缺少version参数 | 
| 30004 | 缺少authToken参数 | isv.missing_auth_token | 检查请求参数, 缺少authToken参数 | 
| 30005 | 缺少charset参数 | isv.missing_charset | 检查请求参数, 缺少charset参数 | 
| 30006 | 缺少bizContent参数 | isv.missing_biz_content | 检查请求参数, 缺少bizContent参数 | 
| 40000 | appKey对应的AppSecret无效 | isv.invalid_app_secret | 检查appKey对应的AppSecret | 
| 40001 | 不存在的路由地址 | isv.invalid_route_method | 检查入参method是否正确 | 
| 40002 | 无效签名 | isv.invalid_sign | 签名失败，检查签名算法或者联系开发解决 | 
| 40003 | 无效的appKey参数 | isv.invalid_app_key | 检查入参app_Key，app_Key不存在，或者未上线 | 
| 40004 | biz_content参数格式不符合JSON要求，解析失败 | isv.biz_content_is_not_json | 请检查参数格式 | 
| 40005 | 无效的charset参数 | isv.invalid_charset | 检查入参charset | 
| 40006 | bizContent中的参数解析失败 | isv.biz_content_parse_error | 请根据API文档组装bizContent参数 | 
| 50000 | 商户未授权当前接口 | isv.app_auth_token_no_api | 请重新授权获取新的应用授权令牌 | 
| 50001 | 无效的访问令牌 | isv.invalid_auth_token | 请刷新授权令牌或重新授权获取新的令牌 | 
| 60000 | app应用权限不足 | isv.app_insufficient_permissions | 请检查当前应用是否有当前接口权限 | 
| 70000 | 解析图片出错 | isv.image_io_exception | 请稍后再试 | 
| 70001 | 文件大小超过400KB | isv.image_file_size_max | 文件大小不能超过400KB | 
| 70002 | 文件格式不支持 | isv.image_file_format_header | 仅支持jpg,jpeg,png,bmp | 
| 70003 | 文件不合规 | isv.image_file_risk | 请重新上传 | 

## 商品API文档
###  1.根据叶子类目等信息，查询店铺品牌
#### API路由地址
> ggj.goods.brands.list

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[CategoryParam](#cb4b26f58ee1582fad2f7316027ec779b9505e8eda646252a5434d60386de7f4)|true|类目信息|

#### 返回参数
Array&lt;[BrandErpDTO](#cb4b26f58ee1582fad2f7316027ec77954fef681ae26b966dbda6e711b46c329)&gt;
#### 参数详情

> 品牌列表

**<span id="cb4b26f58ee1582fad2f7316027ec77954fef681ae26b966dbda6e711b46c329">BrandErpDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Long|false|品牌id|
|name|String|false|品牌名称|


> 类目请求参数

**<span id="cb4b26f58ee1582fad2f7316027ec779b9505e8eda646252a5434d60386de7f4">CategoryParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|categoryId|Integer|true|类目id|


---
###  2.查询类目信息
#### API路由地址
> ggj.goods.category.get

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[CategoryParam](#21c15860c090b0b01653d92720458311b9505e8eda646252a5434d60386de7f4)|true|类目信息|

#### 返回参数
[CategoryErpDTO](#21c15860c090b0b01653d92720458311609c927d1b85cc4b8bcf4ed387770abd)
#### 参数详情

> 类目信息

**<span id="21c15860c090b0b01653d92720458311609c927d1b85cc4b8bcf4ed387770abd">CategoryErpDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Integer|false|类目id|
|parentId|Integer|false|父类目ID|
|name|String|false|类目名称|
|sortOrder|Integer|false|排序值（倒序）|
|level|Integer|false|层级，0顶级类目，1一级类目，2二级类目，3三级类目，4四级类目|
|path|String|false|类目路径（eg：/0/1/3/5/7/）|
|pathName|String|false|路径名称（eg：环球美食,休闲零食,膨化食品,方便面）|
|booleanIsLeaf|Boolean|false|是否是叶子节点|


> 类目请求参数

**<span id="21c15860c090b0b01653d92720458311b9505e8eda646252a5434d60386de7f4">CategoryParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|categoryId|Integer|true|类目id|


---
###  3.查询直接子级类目
#### API路由地址
> ggj.goods.category.listByParentId

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[CategoryParam](#066d24150ebee5960014ad8d640c3031b9505e8eda646252a5434d60386de7f4)|true|类目信息|

#### 返回参数
Array&lt;[CategoryErpDTO](#066d24150ebee5960014ad8d640c3031609c927d1b85cc4b8bcf4ed387770abd)&gt;
#### 参数详情

> 类目信息

**<span id="066d24150ebee5960014ad8d640c3031609c927d1b85cc4b8bcf4ed387770abd">CategoryErpDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Integer|false|类目id|
|parentId|Integer|false|父类目ID|
|name|String|false|类目名称|
|sortOrder|Integer|false|排序值（倒序）|
|level|Integer|false|层级，0顶级类目，1一级类目，2二级类目，3三级类目，4四级类目|
|path|String|false|类目路径（eg：/0/1/3/5/7/）|
|pathName|String|false|路径名称（eg：环球美食,休闲零食,膨化食品,方便面）|
|booleanIsLeaf|Boolean|false|是否是叶子节点|


> 类目请求参数

**<span id="066d24150ebee5960014ad8d640c3031b9505e8eda646252a5434d60386de7f4">CategoryParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|categoryId|Integer|true|类目id|


---
###  4.根据叶子类目查询类目属性信息
#### API路由地址
> ggj.goods.categoryProperty.get

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[CategoryParam](#fa04bd299d6ae246b5c2f4b9425a587eb9505e8eda646252a5434d60386de7f4)|true|类目信息|

#### 返回参数
[CategoryPropertyErpDTO](#fa04bd299d6ae246b5c2f4b9425a587e910dbfd12e72e07814a7c5b3cb3ef5af)
#### 参数详情

> 类目属性详细信息

**<span id="fa04bd299d6ae246b5c2f4b9425a587e20b5f0c0ec51045ae0b15356d4d7fe60">CategoryPropertyPairsErpDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|propertyNameId|Integer|false|属性名称id|
|propertyName|String|false|属性名称|
|booleanIsRequired|Boolean|false|是否必填|
|sortOrder|Integer|false|排序（倒序）|
|propertyType|Integer|false|属性类型：2销售属性，3商品属性|
|propertyPairs|Array&lt;[PropertyPairErpDTO](#fa04bd299d6ae246b5c2f4b9425a587e7bae762c133f2c250679733b94cb01a6)&gt;|false|属性值|


> 类目属性

**<span id="fa04bd299d6ae246b5c2f4b9425a587e910dbfd12e72e07814a7c5b3cb3ef5af">CategoryPropertyErpDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|categoryId|Integer|false|类目id|
|goodsProperties|Array&lt;[CategoryPropertyPairsErpDTO](#fa04bd299d6ae246b5c2f4b9425a587e20b5f0c0ec51045ae0b15356d4d7fe60)&gt;|false|商品属性|
|sellProperties|Array&lt;[CategoryPropertyPairsErpDTO](#fa04bd299d6ae246b5c2f4b9425a587e20b5f0c0ec51045ae0b15356d4d7fe60)&gt;|false|销售属性|
|categoryPropertySkuImage|[CategoryPropertySkuImageErpDTO](#fa04bd299d6ae246b5c2f4b9425a587ee8d8f6c475493f534a85ded1adf7f03b)|false|sku主图信息|


> 类目属性SKU主图

**<span id="fa04bd299d6ae246b5c2f4b9425a587ee8d8f6c475493f534a85ded1adf7f03b">CategoryPropertySkuImageErpDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Integer|false|null|
|categoryId|Integer|false|类目id|
|booleanIsRequired|Boolean|false|是否需要上传SKU主图, 0否，1是|
|propertyNameId|Integer|false|主图属性名id|
|propertyName|String|false|主图属性名|


> 属性键值对信息

**<span id="fa04bd299d6ae246b5c2f4b9425a587e7bae762c133f2c250679733b94cb01a6">PropertyPairErpDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Integer|false|键值对id|
|propertyNameId|Integer|false|属性名称id|
|propertyValueId|Integer|false|属性值id|
|pnName|String|false|属性名|
|pvName|String|false|属性值|
|order|Integer|false|排序值|


> 类目请求参数

**<span id="fa04bd299d6ae246b5c2f4b9425a587eb9505e8eda646252a5434d60386de7f4">CategoryParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|categoryId|Integer|true|类目id|


---
###  1.获取视频信息
#### API路由地址
> ggj.goods.video.get

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[MediaParam](#8f380000446b5ed87dab1d5ef7b633d9fd34889fbb09381f8463c97574474859)|true|视频信息|

#### 返回参数
[MediaDTO](#8f380000446b5ed87dab1d5ef7b633d901ca26054d5d1c4b3a90997ba02904f2)
#### 参数详情

> 视频信息

**<span id="8f380000446b5ed87dab1d5ef7b633d901ca26054d5d1c4b3a90997ba02904f2">MediaDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Long|false|id值|
|name|String|false|视频名称|
|mainImgType|String|false|视频封面类型, 1 主图视频封面; 2 详情视频封面|
|mainImgUrl|String|false|封面url地址|
|mainImgWidth|Integer|false|封面 宽度|
|mainImgHeight|Integer|false|封面 高度|
|size|Double|false|视频大小 M|
|videoUrl|String|false|视频url|
|status|Integer|false|转码状态, 0 转码中; 1 转码成功; 2 转码失败|
|createTime|Date|false|上传时间|


> 视频查询参数

**<span id="8f380000446b5ed87dab1d5ef7b633d9fd34889fbb09381f8463c97574474859">MediaParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|mediaId|String|true|媒体ID|
|mediaType|Integer|true|媒体类型,1:主图视频,2:详情视频|


---
###  2.商品图片上传
#### API路由地址
> ggj.goods.image.upload

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[ImageUploadParam](#9ea2ba2fbf4cf4b153ab35d9340c2a69004045d48e9a305bac114e0bd168fd79)|true|图片上传信息|

#### 返回参数
[FileUploadDTO](#9ea2ba2fbf4cf4b153ab35d9340c2a6961e85bfe84aaae88c325f766a887d2d0)
#### 参数详情

> 返回图片信息

**<span id="9ea2ba2fbf4cf4b153ab35d9340c2a6961e85bfe84aaae88c325f766a887d2d0">FileUploadDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|width|Integer|false|宽|
|height|Integer|false|高|
|fileSize|Long|false|大小|
|url|String|false|url|
|riskResult|Integer|false|风控结果(0:通过，1：嫌疑，2:不通过)|
|riskMessage|String|false|风控提示信息|


> 上传图片信息

**<span id="9ea2ba2fbf4cf4b153ab35d9340c2a69004045d48e9a305bac114e0bd168fd79">ImageUploadParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|suffix|String|false|null|
|imageFormat|String|true|图片格式，支持：.jpg .png .jpeg .gif .bmp|
|imageBytes|Array&lt;Byte&gt;|true|上传图片字节信息，大小限制400K|


---
###  1.查询店铺下发货地列表
#### API路由地址
> ggj.goods.shopDelivers.list

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|

#### 返回参数
Array&lt;[ShopDeliverErpDTO](#32899c1480ee6d32f0903b518f8edf355e565eeb7776e1a646c76f9f9c162cd6)&gt;
#### 参数详情

> 店铺发货地信息

**<span id="32899c1480ee6d32f0903b518f8edf355e565eeb7776e1a646c76f9f9c162cd6">ShopDeliverErpDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Long|false|发货地id|
|name|String|false|发货地名称|
|isAutotrophy|Boolean|false|所属店铺是否自营店铺|
|outWMS|Integer|false|仓库类型，0未对接，1笨鸟海淘，2E店宝，3海仓，4心怡，5COE香港，6旺店通杭州，7网易考拉，8旺店通雲原，9COE杭州|


---
###  2.查询店铺下运费模板列表
#### API路由地址
> ggj.goods.shopFreightTemplate.list

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|

#### 返回参数
Array&lt;[FreightTemplateDTO](#575ee24e46645cd50e4914949dc150a1351e30340ba6b56dcac4271e0fedb19b)&gt;
#### 参数详情

> 运费模板列表

**<span id="575ee24e46645cd50e4914949dc150a1351e30340ba6b56dcac4271e0fedb19b">FreightTemplateDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Long|false|模板id|
|name|String|false|模板名称|


---
###  1.商品详情
#### API路由地址
> ggj.goods.detail

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[ItemIdParam](#9d1145fd4b5371f058ef7d20a91ff0c2141c8d6becfc1ea63a2e8fe9bccae24c)|true|商品参数|

#### 返回参数
[ItemErpDTO](#9d1145fd4b5371f058ef7d20a91ff0c2d239ba5654fbc7d9b66855354cbbc70f)
#### 参数详情

> 商品属性对信息

**<span id="9d1145fd4b5371f058ef7d20a91ff0c25722e7f901879d4d8a7df16c3890a6f0">PropertyPairDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|itemId|Long|false|商品id|
|propertyPairId|Long|false|属性名值对id|
|propertyNameId|Long|false|属性名id|
|propertyValueId|Long|false|属性值id|
|type|Integer|false|属性类型：2-销售属性，3-商品属性|
|propertyName|String|false|属性名|
|propertyValue|String|false|属性值|
|extra|String|false|扩展信息|


> sku信息

**<span id="9d1145fd4b5371f058ef7d20a91ff0c2bfc7560bd0584f57ba5f2c009db9337a">SkuDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Long|false|sku id|
|availableCount|Integer|false|可售库存|
|notPayLockCount|Integer|false|待付款锁定库存|
|notDeliverLockCount|Integer|false|待发货锁定库存|
|itemId|Long|false|商品id|
|skuName|String|false|sku名字|
|propertyValues|String|false|sku属性字符串|
|channel|Integer|false|渠道|
|deliverAreaId|Long|false|发货地id|
|deliverCode|String|false|发货编码|
|purchaseGoodsId|Integer|false|关联的采购商品id|
|marketPrice|Integer|false|市场价（单位：分）|
|price|Integer|false|售价（单位：分）|
|firstPropertyPairId|Long|false|第一维销售属性属性对id|
|secondPropertyPairId|Long|false|第二维销售属性对id|
|status|Integer|false|状态，0-停售，1-可售|
|statusDesc|String|false|状态描述|
|skuImage|[SkuPropertyImageDTO](#9d1145fd4b5371f058ef7d20a91ff0c2d77a8f287ff62c6c512efdf4fa79be81)|false|sku属性图|
|skuProperties|Array&lt;[PropertyPairDTO](#9d1145fd4b5371f058ef7d20a91ff0c25722e7f901879d4d8a7df16c3890a6f0)&gt;|false|sku属性|
|restriction|Integer|false|限购数量|
|grossWeight|Integer|false|毛重（单位：克）|
|channelData|String|false|渠道数据(会员价等)|
|extra|String|false|扩展信息|
|memberPrice|Integer|false|会员价|
|commissionRate|BigDecimal|false|总佣金比例|


> sku属性图

**<span id="9d1145fd4b5371f058ef7d20a91ff0c2d77a8f287ff62c6c512efdf4fa79be81">SkuPropertyImageDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|url|String|false|图片url|
|width|Integer|false|宽|
|height|Integer|false|高|
|sortOrder|Integer|false|排序|
|propertyValue|String|false|属性值，如'红色'|


> 商品图

**<span id="9d1145fd4b5371f058ef7d20a91ff0c281893053d82025b0839561dd85943eee">ItemImageDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|url|String|false|图片url|
|width|Integer|false|宽|
|height|Integer|false|高|
|sortOrder|Integer|false|排序|


> 商品参数

**<span id="9d1145fd4b5371f058ef7d20a91ff0c2141c8d6becfc1ea63a2e8fe9bccae24c">ItemIdParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|itemId|Long|true|商品id|


> 商品信息

**<span id="9d1145fd4b5371f058ef7d20a91ff0c2d239ba5654fbc7d9b66855354cbbc70f">ItemErpDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Long|false|商品id|
|longTitle|String|false|长名称|
|shortTitle|String|false|短名称|
|sellingPoint|String|false|卖点文案|
|shopId|Long|false|店铺id|
|categoryId|Integer|false|叶子类目id|
|channel|Integer|false|销售渠道 1-斑马/捕手 3-小区乐 4-买手 5-斑马优选|
|channelDesc|String|false|销售扩展信息|
|brandId|Long|false|品牌id|
|deliverAreaId|Long|false|发货地id|
|supplierId|Long|false|供应商id|
|expressTemplateId|Long|false|运费模板id|
|searchTags|String|false|搜索标签|
|itemClasses|Array&lt;Long&gt;|false|商品分类|
|itemProperties|Array&lt;[PropertyPairDTO](#9d1145fd4b5371f058ef7d20a91ff0c25722e7f901879d4d8a7df16c3890a6f0)&gt;|false|商品属性|
|channelData|String|false|渠道相关数据|
|skus|Array&lt;[SkuDTO](#9d1145fd4b5371f058ef7d20a91ff0c2bfc7560bd0584f57ba5f2c009db9337a)&gt;|false|sku列表|
|itemImages|Array&lt;[ItemImageDTO](#9d1145fd4b5371f058ef7d20a91ff0c281893053d82025b0839561dd85943eee)&gt;|false|商品图片|
|itemDetails|Array&lt;[ItemImageDTO](#9d1145fd4b5371f058ef7d20a91ff0c281893053d82025b0839561dd85943eee)&gt;|false|商品详情|
|skuPropertyImages|Array&lt;[SkuPropertyImageDTO](#9d1145fd4b5371f058ef7d20a91ff0c2d77a8f287ff62c6c512efdf4fa79be81)&gt;|false|sku属性图片|
|shelf|Integer|false|商品上下架：0-下架，1-上架|
|shelfDesc|String|false|上下架补充信息|
|status|Integer|false|商品状态，0-待提交审核，1-审核中，2-审核通过，-1-审核不通过，-2-强制下架|
|statusDesc|String|false|状态补充信息|


---
###  2.商品分类列表
#### API路由地址
> ggj.goods.classes.list

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|

#### 返回参数
Array&lt;[ItemClassesDTO](#8d7fc039137647d546ce7d0fad1c756949772dbdbf3b5565f42927806c30216f)&gt;
#### 参数详情

> 商品分类

**<span id="8d7fc039137647d546ce7d0fad1c756949772dbdbf3b5565f42927806c30216f">ItemClassesDTO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Long|false|id值|
|parentId|Long|false|父分类id|
|name|String|false|分类名称|
|sortOrder|Integer|false|排序值|
|children|Array&lt;[ItemClassesDTO](#8d7fc039137647d546ce7d0fad1c756949772dbdbf3b5565f42927806c30216f)&gt;|false|子分类列表|


---
###  1.商品编辑
#### API路由地址
> ggj.goods.update

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[ItemUpdateParam](#7dca0d2890081a48c283e9a44bf7f15e7c1dee0ac13fe4b19f33d6061d88725b)|true|商品参数|

#### 返回参数
Boolean
#### 参数详情

> 属性项信息

**<span id="7dca0d2890081a48c283e9a44bf7f15e08db72c1874a55b752e1a2f87dd57087">PropertyNameValuesPairSkuErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|propertyName|String|true|属性名，如'颜色'|
|skuImageRequired|Boolean|false|是否需要sku主图（只支持一维）|
|propertyValues|Array&lt;String&gt;|true|属性值列表，如'红色'（属性值不能过128个字符）|


> sku参数

**<span id="7dca0d2890081a48c283e9a44bf7f15eea1b39c239a7dfbbb51eab8c2f1e21a6">SkuUpdateParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Long|false|sku id, 编辑sku时需要|
|deliverCode|String|true|发货编码，在一个发货地下需要唯一|
|price|Integer|true|售价（单位：分）|
|restriction|Integer|true|限购数量|
|grossWeight|Integer|true|毛重（单位：克）|
|stock|Integer|false|可用库存，不可以修改已存在sku库存|
|rate|BigDecimal|true|分佣比例(单位：%)|
|pairs|Array&lt;[PropertyPairSkuErpParam](#7dca0d2890081a48c283e9a44bf7f15e17bea6ccb3abdc9f0fe0a356928155f0)&gt;|true|属性对信息|


> 属性对信息

**<span id="7dca0d2890081a48c283e9a44bf7f15e17bea6ccb3abdc9f0fe0a356928155f0">PropertyPairSkuErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|propertyName|String|true|属性项名称，如'颜色'|
|propertyValue|String|true|属性值名称，如'红色'（属性值不能过128个字符）|


> 商品图参数

**<span id="7dca0d2890081a48c283e9a44bf7f15e59cd22660d70a1bd780ef819c9f824b4">ItemImageErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|url|String|true|图片url|
|sortOrder|Integer|true|排序值（值越小越靠前）|


> 商品修改参数

**<span id="7dca0d2890081a48c283e9a44bf7f15e7c1dee0ac13fe4b19f33d6061d88725b">ItemUpdateParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|id|Long|true|商品id|
|longTitle|String|true|长名称|
|shortTitle|String|true|短名称|
|sellingPoint|String|true|卖点文案|
|brandId|Long|true|品牌id|
|expressTemplateId|Long|true|运费模板id|
|classIds|Array&lt;Long&gt;|false|商品分类，一个商品最多只能加入10个分类|
|searchTags|Array&lt;String&gt;|true|搜索标签|
|itemProperties|Array&lt;[PropertyNameValuesPairErpParam](#7dca0d2890081a48c283e9a44bf7f15e111b2497db2663bd4d61c87c75bde708)&gt;|false|商品属性（商品补充信息），数组属性项顺序决定展示顺序|
|skuProperties|Array&lt;[PropertyNameValuesPairSkuErpParam](#7dca0d2890081a48c283e9a44bf7f15e08db72c1874a55b752e1a2f87dd57087)&gt;|false|商品sku属性（即销售属性，和'sku信息'中属性信息对应，可设置sku主图属性），数组属性项顺序决定展示顺序|
|skus|Array&lt;[SkuUpdateParam](#7dca0d2890081a48c283e9a44bf7f15eea1b39c239a7dfbbb51eab8c2f1e21a6)&gt;|true|sku信息|
|itemImages|Array&lt;[ItemImageErpParam](#7dca0d2890081a48c283e9a44bf7f15e59cd22660d70a1bd780ef819c9f824b4)&gt;|true|商品主图，须1至5张主图|
|itemDetails|Array&lt;[ItemImageErpParam](#7dca0d2890081a48c283e9a44bf7f15e59cd22660d70a1bd780ef819c9f824b4)&gt;|false|商品详情|
|skuPropertyImageParams|Array&lt;[SkuPropertyImageErpParam](#7dca0d2890081a48c283e9a44bf7f15e74f9fb04b139a4aa4c198f5f16e7afad)&gt;|false|sku主图|


> sku属性图参数

**<span id="7dca0d2890081a48c283e9a44bf7f15e74f9fb04b139a4aa4c198f5f16e7afad">SkuPropertyImageErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|url|String|true|图片url|
|propertyValue|String|true|属性值，如'红色'|


> 属性项信息

**<span id="7dca0d2890081a48c283e9a44bf7f15e111b2497db2663bd4d61c87c75bde708">PropertyNameValuesPairErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|propertyName|String|true|属性名，如'颜色'|
|propertyValues|Array&lt;String&gt;|true|属性值列表，如'红色'（属性值不能过128个字符）|



---
###  2.商品创建
#### API路由地址
> ggj.goods.create

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[ItemErpParam](#f5471e4497a4fcfa1c9ae46bcec6ab0211f1367c579ae5cb0b26e63e8d295237)|true|商品参数|

#### 返回参数
Long
#### 参数详情

> 属性项信息

**<span id="f5471e4497a4fcfa1c9ae46bcec6ab0208db72c1874a55b752e1a2f87dd57087">PropertyNameValuesPairSkuErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|propertyName|String|true|属性名，如'颜色'|
|skuImageRequired|Boolean|false|是否需要sku主图（只支持一维）|
|propertyValues|Array&lt;String&gt;|true|属性值列表，如'红色'（属性值不能过128个字符）|


> 商品参数

**<span id="f5471e4497a4fcfa1c9ae46bcec6ab0211f1367c579ae5cb0b26e63e8d295237">ItemErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|longTitle|String|true|长名称|
|shortTitle|String|true|短名称|
|sellingPoint|String|true|卖点文案|
|categoryId|Integer|true|叶子类目|
|brandId|Long|true|品牌id|
|deliverAreaId|Long|true|发货地id|
|expressTemplateId|Long|true|运费模板id|
|classIds|Array&lt;Long&gt;|false|商品分类，一个商品最多只能加入10个分类|
|searchTags|Array&lt;String&gt;|true|搜索标签|
|itemProperties|Array&lt;[PropertyNameValuesPairErpParam](#f5471e4497a4fcfa1c9ae46bcec6ab02111b2497db2663bd4d61c87c75bde708)&gt;|false|商品属性（商品补充信息），数组属性项顺序决定展示顺序|
|skuProperties|Array&lt;[PropertyNameValuesPairSkuErpParam](#f5471e4497a4fcfa1c9ae46bcec6ab0208db72c1874a55b752e1a2f87dd57087)&gt;|false|商品sku属性（即销售属性，和'sku信息'中属性信息对应，可设置sku主图属性），数组属性项顺序决定展示顺序|
|skus|Array&lt;[SkuErpParam](#f5471e4497a4fcfa1c9ae46bcec6ab02971372882d44e5e3620c0fab85e87b0a)&gt;|true|sku信息|
|itemImages|Array&lt;[ItemImageErpParam](#f5471e4497a4fcfa1c9ae46bcec6ab0259cd22660d70a1bd780ef819c9f824b4)&gt;|true|商品主图，须1至5张主图|
|itemDetails|Array&lt;[ItemImageErpParam](#f5471e4497a4fcfa1c9ae46bcec6ab0259cd22660d70a1bd780ef819c9f824b4)&gt;|false|商品详情|
|skuPropertyImageParams|Array&lt;[SkuPropertyImageErpParam](#f5471e4497a4fcfa1c9ae46bcec6ab0274f9fb04b139a4aa4c198f5f16e7afad)&gt;|false|sku主图|


> 属性对信息

**<span id="f5471e4497a4fcfa1c9ae46bcec6ab0217bea6ccb3abdc9f0fe0a356928155f0">PropertyPairSkuErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|propertyName|String|true|属性项名称，如'颜色'|
|propertyValue|String|true|属性值名称，如'红色'（属性值不能过128个字符）|


> 商品图参数

**<span id="f5471e4497a4fcfa1c9ae46bcec6ab0259cd22660d70a1bd780ef819c9f824b4">ItemImageErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|url|String|true|图片url|
|sortOrder|Integer|true|排序值（值越小越靠前）|


> sku属性图参数

**<span id="f5471e4497a4fcfa1c9ae46bcec6ab0274f9fb04b139a4aa4c198f5f16e7afad">SkuPropertyImageErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|url|String|true|图片url|
|propertyValue|String|true|属性值，如'红色'|


> 属性项信息

**<span id="f5471e4497a4fcfa1c9ae46bcec6ab02111b2497db2663bd4d61c87c75bde708">PropertyNameValuesPairErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|propertyName|String|true|属性名，如'颜色'|
|propertyValues|Array&lt;String&gt;|true|属性值列表，如'红色'（属性值不能过128个字符）|



> sku参数

**<span id="f5471e4497a4fcfa1c9ae46bcec6ab02971372882d44e5e3620c0fab85e87b0a">SkuErpParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|deliverCode|String|true|发货编码，在一个发货地下需要唯一|
|price|Integer|true|售价（单位：分）|
|restriction|Integer|true|限购数量|
|grossWeight|Integer|true|毛重（单位：克）|
|stock|Integer|true|可用库存|
|rate|BigDecimal|true|分佣比例(单位：%)|
|pairs|Array&lt;[PropertyPairSkuErpParam](#f5471e4497a4fcfa1c9ae46bcec6ab0217bea6ccb3abdc9f0fe0a356928155f0)&gt;|true|属性对信息，当前sku最多支持两维属性|


---
###  3.商品批量上架
#### API路由地址
> ggj.goods.batchShelfOn

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[ItemIdsParam](#53e48c648ff674a240d17ade3833d9dcf827349f037f321573669380d4f617aa)|true|商品参数|

#### 返回参数
Boolean
#### 参数详情

> 商品参数

**<span id="53e48c648ff674a240d17ade3833d9dcf827349f037f321573669380d4f617aa">ItemIdsParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|itemIds|Array&lt;Long&gt;|true|商品id列表|


---
###  4.商品批量下架
#### API路由地址
> ggj.goods.batchShelfOff

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[ItemIdsParam](#db805313cacbafdaa3ccb664781e378df827349f037f321573669380d4f617aa)|true|商品参数|

#### 返回参数
Boolean
#### 参数详情

> 商品参数

**<span id="db805313cacbafdaa3ccb664781e378df827349f037f321573669380d4f617aa">ItemIdsParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|itemIds|Array&lt;Long&gt;|true|商品id列表|


---
###  1.商品修改价格佣金比例
#### API路由地址
> ggj.goods.priceAndRate.batchUpdate

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[ItemUpdatePriceParam](#a5fdc692c6351ce2a3918cb572c08a1800de5485d85e9f417d8800e3aa6cb246)|true|商品价格参数|

#### 返回参数
Boolean
#### 参数详情

> sku价格更新参数

**<span id="a5fdc692c6351ce2a3918cb572c08a18c20cef8042307e1e0aad1924db394cff">SkuUpdatePriceParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|skuId|Long|true|sku id|
|price|Integer|true|售价（单位：分）|
|rate|BigDecimal|true|分佣比例(单位：%)|


> 商品价格更新参数

**<span id="a5fdc692c6351ce2a3918cb572c08a1800de5485d85e9f417d8800e3aa6cb246">ItemUpdatePriceParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|itemId|Long|true|商品id|
|params|Array&lt;[SkuUpdatePriceParam](#a5fdc692c6351ce2a3918cb572c08a18c20cef8042307e1e0aad1924db394cff)&gt;|true|sku价格更新列表|


---
###  1.商品修改库存
#### API路由地址
> ggj.goods.skuStock.batchUpdate

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|data|[SkuUpdateStockParam](#70a200fa6f797dadf631f81500835eead613f5d2cfe59956024ffe13722c3ac7)|true|商品库存参数|

#### 返回参数
Boolean
#### 参数详情

> sku更新参数

**<span id="70a200fa6f797dadf631f81500835eea50ed0a6962ee4fbd0d9e61f51ae573cc">SkuUpdateStockSubParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|skuId|Long|true|sku id|
|availableStock|Integer|true|操作库存数量|


> sku更新参数

**<span id="70a200fa6f797dadf631f81500835eead613f5d2cfe59956024ffe13722c3ac7">SkuUpdateStockParam</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|itemId|Long|true|商品id|
|skuParams|Array&lt;[SkuUpdateStockSubParam](#70a200fa6f797dadf631f81500835eea50ed0a6962ee4fbd0d9e61f51ae573cc)&gt;|true|sku更新列表|

## 订单API文档
###  1.查询履约单的请求
#### API路由地址
> middle-platform.trade.consign.order.query

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|consignOrderQueryReqDO|[ConsignOrderQueryReqDO](#efede0cdf1225b3a6c1dc141ca9a4fa500d3833cdf68d9047de15858f8a5d8e6)|true|履约单查询请求体|

#### 返回参数
[Page](#efede0cdf1225b3a6c1dc141ca9a4fa5300910433658261483552ee204dd6d16)
#### 参数详情

> 履约单包裹信息

**<span id="efede0cdf1225b3a6c1dc141ca9a4fa507416a3d6c7a7e5c5e1bf43715746726">ConsignPackageDO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|logisticsChannel|String|false|物流公司名称，eg.圆通快递|
|logisticsNumber|String|false|物流单号|
|status|Integer|false|包裹状态，100：初始化；110：首次揽件；120：已签收|
|statusDesc|String|false|包裹状态描述|


> 分页结果体

**<span id="efede0cdf1225b3a6c1dc141ca9a4fa5300910433658261483552ee204dd6d16">Page</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|rows|Array&lt;[ConsignOrderQueryResDO](#efede0cdf1225b3a6c1dc141ca9a4fa5a278114a05d965531c516cdf28b2e670)&gt;|false|当前页的数据列表|
|total|Long|false|数据总条数|


> 履约单商品信息

**<span id="efede0cdf1225b3a6c1dc141ca9a4fa5064bd18d28e1101d759512fd17483ea3">ConsignOrderSkuDO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|skuTitle|String|false|商品名称|
|deliverCode|String|false|商品发货编码|
|quantity|Integer|false|实际需要发货的商品数量，购买的数量 - 退款的数量(申请退款或已经退款)|
|price|Long|false|商品原售价金额，单位：分|
|shipExpenseShare|Long|false|运费金额，分摊到该商品级订单的运费，单位：分|
|shopPromotionAmount|Long|false|店铺优惠金额，商品级订单店铺的优惠总金额(打折、满减、优惠券)，单位：分|
|acrossShopPromotionAmount|Long|false|跨店优惠金额，商品级订单跨店的优惠总金额(满减)，单位：分|
|platformPromotionAmount|Long|false|平台优惠金额，商品级订单平台的优惠总金额(G币、优惠券、活动类优惠)，单位：分|
|payPrice|Long|false|支付金额，单位：分|
|actualIncomePrice|Long|false|实收金额，单位：分|
|realCashAmount|Long|false|实际支付的金额，不包含运费，单位：分|
|skuProperty|String|false|SKU属性，商品规格|
|bondedAreaGoodsPrice|Long|false|商品货款，保税字段，单位：分|
|bondedAreaNonCashDeduct|Long|false|商品非现金抵扣金额，保税字段，单位：分|
|bondedAreaTax|Long|false|商品税款，保税字段，单位：分|


> 履约单查询请求体

**<span id="efede0cdf1225b3a6c1dc141ca9a4fa500d3833cdf68d9047de15858f8a5d8e6">ConsignOrderQueryReqDO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|shopDeliverId|Long|false|店铺发货地ID，选填参数|
|consignCode|String|false|履约单号，选填参数|
|statusList|Array&lt;Integer&gt;|false|履约单状态列表，100：待发货；200：已发货；210：已签收；300：无需发货，选填参数|
|paidStartTime|Date|true|付款开始时间，包含当前时间，格式：yyyy-MM-dd HH:mm:ss|
|paidEndTime|Date|true|付款结束时间，包含当前时间，格式：yyyy-MM-dd HH:mm:ss|
|updateStartTime|Date|false|最后更新开始时间，包含当前时间，格式：yyyy-MM-dd HH:mm:ss|
|updateEndTime|Date|false|最后更新结束时间，包含当前时间，格式：yyyy-MM-dd HH:mm:ss|
|pageNumber|Integer|false|查询页数，默认值为1，查询第1页的数据|
|pageSize|Integer|false|每页的数据条数，默认值为100，按每页100条数据进行分页|
|needPackageInfo|Boolean|false|是否需要查询包裹信息，取值[true|false]，默认值为true，分页查询包裹信息|
|bondedArea|Boolean|false|是否查询保税业务，取值[true|false]，默认值为false，查询非保税业务|


> 实名认证实体

**<span id="efede0cdf1225b3a6c1dc141ca9a4fa55bb89e28d58decff391816e622fa47fb">CertificationDO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|idCardNO|String|false|身份证号码|
|idCardName|String|false|身份证姓名|
|positiveUrl|String|false|身份证正面照片的图片url|
|otherSideUrl|String|false|身份证背面照片的图片url|


> 履约单结果体

**<span id="efede0cdf1225b3a6c1dc141ca9a4fa5a278114a05d965531c516cdf28b2e670">ConsignOrderQueryResDO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|shopOrderId|Long|false|店铺级订单ID|
|consignCode|String|false|履约单号|
|status|Integer|false|履约单状态，100：待发货；200：已发货；300：无需发货|
|statusDesc|String|false|履约单状态描述|
|freezeStatus|Integer|false|冻结状态，1：未冻结；2：已冻结，买家发起退款申请后，该状态变为已冻结，退款完结后，该状态恢复到未冻结|
|freezeStatusDesc|String|false|冻结状态描述|
|payTime|Date|false|支付时间，格式：yyyy-MM-dd HH:mm:ss|
|createTime|Date|false|创建时间，格式：yyyy-MM-dd HH:mm:ss|
|bondedAreaShipExpense|Long|false|履约单总运费金额，保税字段|
|bondedAreaPayCash|Long|false|履约单总实付金额，保税字段|
|bondedAreaGoodsPrice|Long|false|履约单总货款金额(不含税)，保税字段|
|bondedAreaNonCashDeduct|Long|false|履约单总非现金抵扣金额，保税字段|
|bondedAreaTax|Long|false|履约单总税款金额，保税字段|
|shipAddressDO|[ShipAddressDO](#efede0cdf1225b3a6c1dc141ca9a4fa5b888d5acb305b37ec9cca50fe60c1f4c)|false|收货地址信息|
|consignOrderSkuDOList|Array&lt;[ConsignOrderSkuDO](#efede0cdf1225b3a6c1dc141ca9a4fa5064bd18d28e1101d759512fd17483ea3)&gt;|false|履约单下的商品信息列表|
|consignPackageDOList|Array&lt;[ConsignPackageDO](#efede0cdf1225b3a6c1dc141ca9a4fa507416a3d6c7a7e5c5e1bf43715746726)&gt;|false|履约单下的包裹信息列表|
|payChannel|String|false|支付渠道|
|tradeNo|String|false|支付交易号|
|buyerComment|String|false|买家备注|
|sellerComment|String|false|卖家备注|


> 收货地址信息

**<span id="efede0cdf1225b3a6c1dc141ca9a4fa5b888d5acb305b37ec9cca50fe60c1f4c">ShipAddressDO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|shipToName|String|false|收货人姓名|
|shipToMobile|String|false|收货人手机号|
|shipToZip|String|false|收货地址邮编|
|shipToProvince|String|false|收货地址省份，直辖市省市相同|
|shipToCity|String|false|收货地址市，直辖市省市相同|
|shipToDistrict|String|false|收货地址行政区，市/县级行政区|
|shipToTown|String|false|收货地址镇、市级行政区对应街道/县级行政区对应城镇|
|shipToAddress|String|false|收货详细收货地址，街道、小区、门牌号|
|certification|[CertificationDO](#efede0cdf1225b3a6c1dc141ca9a4fa55bb89e28d58decff391816e622fa47fb)|false|实名认证信息|

###  2.发货请求
#### API路由地址
> middle-platform.trade.consign.shipment

#### 请求参数列表

|参数名|参数类型|必填|说明|
|---|---|---|---|
|shipmentReqDO|[ConsignShipmentReqDO](#2f85bb49dd2009523e8437264cbe512790d514c6ca68e6a7ad3c86c09b01a5e2)|true|发货请求体|

#### 返回参数
Void
#### 参数详情

> 发货操作请求体

**<span id="2f85bb49dd2009523e8437264cbe512790d514c6ca68e6a7ad3c86c09b01a5e2">ConsignShipmentReqDO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|consignCode|String|true|履约单号，必填字段|
|logisticsDOList|Array&lt;[LogisticsDO](#2f85bb49dd2009523e8437264cbe5127b5498af05e76ad40dbc42d988d12039f)&gt;|true|物流信息列表|
|type|Integer|false|发货操作类型，0：普通发货；1：重新发货，选填参数，默认值为0|


> 发货操作-物流信息实体

**<span id="2f85bb49dd2009523e8437264cbe5127b5498af05e76ad40dbc42d988d12039f">LogisticsDO</span>**

|字段名|字段类型|必填|说明|
|---|---|---|---|
|logisticsChannel|String|true|物流公司名称, eg.圆通快递|
|logisticsNumber|String|true|物流单号|


---



* * *
_格家网络技术文档_

