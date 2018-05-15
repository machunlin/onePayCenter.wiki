# 支付中心接口文档
------

#一、接口介绍
## 1.1 功能介绍
> * 提供统一的支付、退款、查询接口，包括原生支付宝、微信，以及威富通、招行、民生、银联等第三方通道。
> * 支持通道路由（根据权重、费率和接口稳定性自动切换）。
> * 支持服务降级。
> * 所有操作步骤记录日志。

## 1.2 调用方式
使用HTTP协议+POST方式调用， 请求参数为JSON格式，使用UTF-8编码。返回参数也是JSON格式。
建议使用封装的SDK调用。

SDK的POM.xml：
```
<dependency>
    <groupId>net.vipmro.athena</groupId>
    <artifactId>vipmro-athena-pay-client</artifactId>
    <version>${project.version}</version>
</dependency>
```
调用代码示例：
```java
import net.vipmro.athena.common.util.TimeUtil;
import net.vipmro.athena.pay.client.PayServiceClient;
import net.vipmro.athena.pay.constant.Constant;
import net.vipmro.athena.pay.dto.QueryResponse;
import net.vipmro.athena.pay.dto.TradeResponse;
import net.vipmro.athena.pay.enums.PayMode;
import net.vipmro.athena.pay.enums.PayStatus;
import net.vipmro.athena.pay.enums.QueryAction;
import net.vipmro.athena.pay.enums.RefundStatus;
import net.vipmro.athena.pay.util.SignUtil;
import net.vipmro.athena.pay.vo.PayRequestVo;
import net.vipmro.athena.pay.vo.QueryRequestVo;
import net.vipmro.athena.pay.vo.RefundRequestVo;
import net.vipmro.commons.JacksonHelper;
import org.junit.Assert;
import org.junit.BeforeClass;
import org.junit.Test;

public class PayClientTest {

    //订单ID
    private static Long orderId;
    //支付金额
    private static String payAmount;
    //发起请求的应用ID
    private static Long appId;
    //应用秘钥
    private static String appSecret;
    //支付方式
    private static String mode;

    @BeforeClass
    public static void before() {
        orderId = System.currentTimeMillis();
        payAmount = "0.01";//单位元
        mode = PayMode.WechatJs.getCode();
//        mode = PayMode.WechatMobileWeb.getCode();   
//        mode = PayMode.WechatApp.getCode();   
//        mode = PayMode.WechatNative.getCode();

        /**应用Id和秘钥,在支付中心管理后台配置、查看 **/
        appId = 1L;
        appSecret = "287468392878389408";
    }

    @Test
    public void testPay() {
        PayRequestVo payRequest = new PayRequestVo();
        payRequest.setAppId(appId);
        payRequest.setMode(mode);
        payRequest.setOrderId(orderId);
        payRequest.setPayAmount(payAmount);
        payRequest.setOpenId("oEyWOtznqg1LHxPR3NTLJb5pGmFU");
        // 订单来源：1-分销平台，2-商城，3-微信公众号，4-手机wap站，5-APP， 99-其他
        payRequest.setOrderSource(1);
        // 业务类型：1-在线支付，2-线下打款，3-会员充值，4-还款， 99-其他
        payRequest.setBizType(1); 
        // 终端设备类型：PC, ios, android,winPhone， others
        payRequest.setDeviceType("PC"); 
        // 终端设备编码：电脑传IP， 手机、平板等移动设备传sn号
        payRequest.setDeviceCode("127.0.0.1");
        payRequest.setRemark("公众号支付");


        String resp = "";
        try {
             // 系统级参数：签名
            String sign = SignUtil.create(payRequest, appSecret);
            // 系统级参数：请求时间戳
            String t = TimeUtil.get14();
            resp = PayServiceClient.pay(payRequest, t, sign);

        } catch (Exception e) {
            e.printStackTrace();
            Assert.fail(e.getMessage());
        }

        System.out.println("resp : " + resp);

        TradeResponse result = JacksonHelper.parseJson(resp, TradeResponse.class);
        System.out.println("TradeResponse : " + result.toString());

        if (PayStatus.FAIL.getStatus().equals(result.getRetCode()) ||
                PayStatus.UNPAY.getStatus().equals(result.getRetCode())) {
            Assert.fail(result.getRetMsg());
        }

    }

    
    @Test
    public void testQuery() {
        QueryRequestVo queryRequest = new QueryRequestVo();
        queryRequest.setOrderId(orderId);
        queryRequest.setRefundId(1L);
        queryRequest.setAppId(appId);
        queryRequest.setMode(mode);
//      queryRequest.setAction(QueryAction.PayResult.getCode());
        queryRequest.setAction(QueryAction.RefundResult.getCode());


        String resp = "";
        try {
            String sign = SignUtil.create(queryRequest, appSecret);
            resp = PayServiceClient.query(queryRequest, TimeUtil.get14(), sign);
        } catch (Exception e) {
            e.printStackTrace();
            Assert.fail(e.getMessage());
        }

        System.out.println("resp :" + resp);

        QueryResponse result = JacksonHelper.parseJson(resp, QueryResponse.class);
        System.out.println("QueryResponse : " + result.toString());

        if (Constant.QUERY_STATUS_FAIL.equals(result.getRetCode())) {
            Assert.fail(result.getRetMsg());
        }
    }


    @Test
    public void testRefund() {
        RefundRequestVo refundRequest = new RefundRequestVo();
        refundRequest.setAppId(appId);
        refundRequest.setMode(mode);
        refundRequest.setOrderId(orderId);
        refundRequest.setRefundAmount("10.99");//单位元
        refundRequest.setReason("客户买错了，要求退款");

        String resp = "";
        try {
            String sign = SignUtil.create(refundRequest, appSecret);
            resp = PayServiceClient.refund(refundRequest, TimeUtil.get14(), sign);
        } catch (Exception e) {
            e.printStackTrace();
            Assert.fail(e.getMessage());
        }

        System.out.println("resp :" + resp);

        TradeResponse result = JacksonHelper.parseJson(resp, TradeResponse.class);
        System.out.println("TradeResponse : " + result.toString());

        if (!RefundStatus.SUCCESS.getStatus().equals(result.getRetCode())) {
            Assert.fail(result.getRetMsg());
        }
    }
}

```

# 二、接口定义

**系统级请求参数说明：**
支付、查询、退款等请求接口，分为系统级参数和业务级参数。
系统级参数有两个，分别是数字签名signature，和当前请求时间t。

> * signature的生成方式：
  - 将所有业务级请求参数，根据key参数按照字典序排序，并按照"key1=value1&key2=value2..."的格式拼成一个字符串paramsStr：
  <span>appId=1&bizType=1&deviceCode=127.0.0.1&deviceType=PC&mode=40004&openId=oEyWOtznqg1LHxPR3NTLJb5pGmFU&orderId=1526372192666&orderSource=1&payAmount=0.01&remark=公众号支付</span>
  - 将appSecret拼接在paramsStr字符串后面，得到待签名字符串toSignStr：
  <span>appId=1&bizType=1&deviceCode=127.0.0.1&deviceType=PC&mode=40004&openId=oEyWOtznqg1LHxPR3NTLJb5pGmFU&orderId=1526372192666&orderSource=1&payAmount=0.01&remark=公众号支付287468392878389408</span>
  - 使用md5算法加密待加密字符串并转换为十六进制，即为signature：
    6D7C99A2FD280ED394054D8E3C6EFAC6
    
'
> * 请求时间戳 t 的规定 :
  - 必须是当前时间，支付中心根据此参数校验是否，超过规定时间则返回失败。
  - 格式为yyyyMMddHHmmss，24小时制。




## 2.1. 支付接口

### 2.1.1. 请求参数(业务级)：

|参数名  	 |类型   	|是否必须|	说明                                                      |
| --------   | -----:  |  :----                  |  :----                                     |
| appId      | Long    | Y                       | 应用ID                                     |
| mode       | String  | Y                       | [支付方式编码](#jump_mode)                 |
| orderId    | Long    | Y                       | 订单ID                                     |
| payAmount  | String  | Y                       | 支付总金额：单位元，可精确到两位小数       |
| goodsId    | List< String>|  C (微信扫码支付时必传) | 商品ID                                |
| openId     | String  | C (微信公众号支付时必传)| 公众号openId                               |
| ip         | String  | C (微信支付时必传)      | Ip                                         |
| wapUrl     | String  | C (微信H5支付时必传)    | WAP网站URL地址(域名)                       |
| orderSource| Integer | N                       |  [订单来源](#jump_source)                  |
| bizType    | Integer | N                       |  [业务类型](#jump_jump_bizType)            |
| deviceType | Integer | N                       |  [终端设备类型](#jump_jump_deviceType)     |
| deviceCode | Integer | N               | 终端设备编码: 电脑传IP,手机、平板等移动设备传sn号  |
| remark     | String  | N                       | 支付备注                                   |

请求报文示例:
```json
{"appId":1,"orderId":1526374918125,"mode":"40004","payAmount":"0.01","openId":"oEyWOtznqg1LHxPR3NTLJb5pGmFU","orderSource":1,"bizType":1,"deviceType":"PC","deviceCode":"127.0.0.1","remark":"公众号支付"}
```

### 2.1.2. 返回参数：
|参数名  	  |类型   	|是否必须       |	说明                                            |
| --------    | -----:  |  :----        |  :----                                            |
| retCode     | Integer | Y             | [返回状态码](#jump_tradeRetCode)                  |
| retMsg      | String  | Y             | 返回消息说明                                      |
| orderId     | String  | Y             | 订单号                                            |
| appId       | String  | Y             | 支付请求方的APPID                                 |
| tradeId     | String  | Y             | 交易流水号（支付时为支付流水号，退款时为退款单号）|
| content     | String  | Y             | 第三方支付网关返回消息                            |
| thirdTradeNo| String  | Y             | 第三方支付流水号                                  |
| totalAmount | String  | Y             | 顾客实际支付金额(单位：元)                        |
| signature   | String  | Y             | 签名                                              |
| payPageUrl  | String  | N             | 支付页面链接地址                                  |
| payCodeImgUrl| String |N              | 支付二维码图片的地址                              |
| extras       | Map    |N              | 附加参数。第三方网关返回的，客户端发起支付时必需的参数。                                                   比如微信预下单信息等                      |

返回报文示例：
```json
{"retCode":1,"retMsg":"SUCCESS","orderId":"1526374918125","appId":"1","tradeId":"206","content":"{nonce_str=OzMoqhLUj9tsnupn, device_info=WEB, appid=wx11759c4629607995, sign=F9CF1429B6EF192DCBD6FAB5F499A40C247DE4828CBA596E2EEE7033BC14A7B1, trade_type=JSAPI, return_msg=OK, result_code=SUCCESS, mch_id=10027007, return_code=SUCCESS, prepay_id=wx15170500058241175ebde7620433165709}","thirdTradeNo":null,"totalAmount":"1","signature":"F9CF1429B6EF192DCBD6FA","payPageUrl":"","payCodeImgUrl":"","extras":{"trade_type":"JSAPI","prepay_id":"wx15170500058241175ebde7620433165709"}}
```

## 2.2. 退款接口
### 2.2.1. 请求参数(业务级)：

|参数名  	  |类型   	|是否必须|	说明                                                       |
| --------    | -----:  |  :----                  |  :----                                     |
| appId       | Long    | Y                       | 应用ID                                     |
| mode        | String  | Y                       | [支付方式编码](#jump_mode)                 |
| orderId     | Long    | Y                       | 订单ID                                     |
| refundAmount| String  | Y                       | 退款总金额：单位元，可精确到两位小数       |
| reason      | String  | Y                       | 退款原因                                   |

请求报文示例:
```json
{"appId":1,"orderId":1525410789232,"mode":"40004","refundAmount":"10.99","reason":"客户买错了，要求退款"}
```

### 2.2.2. 返回参数：
|参数名  	  |类型   	|是否必须       |	说明                                            |
| --------    | -----:  |  :----        |  :----                                            |
| retCode     | Integer | Y             | [返回状态码](#jump_tradeRetCode)                  |
| retMsg      | String  | Y             | 返回消息说明                                      |
| orderId     | String  | Y             | 订单号                                            |
| appId       | String  | Y             | 支付请求方的APPID                                 |
| tradeId     | String  | Y             | 交易流水号（支付时为支付流水号，退款时为退款单号）|
| content     | String  | Y             | 第三方支付网关返回消息                            |
| thirdTradeNo| String  | Y             | 第三方支付流水号                                  |
| totalAmount | String  | Y             | 顾客实际退款金额(单位：元)                        |
| signature   | String  | Y             | 签名                                              |
| userId      | String  | N             | 支付用户ID（支付宝userId或者微信openId）          |

返回报文示例：
```json
{"retCode":5,"retMsg":"订单支付中,请稍后再试","orderId":"1525410789232","appId":"1","tradeId":null,"content":null,"thirdTradeNo":null,"totalAmount":null,"signature":"F9CF1429B6EF192DCBD6FA","payPageUrl":null,"payCodeImgUrl":null,"extras":{}}
```


## 2.3. 查询接口
### 2.3.1. 请求参数(业务级)：

|参数名  	  |类型   	|是否必须|	说明                                                       |
| --------    | -----:  |  :----                  |  :----                                     |
| appId       | Long    | Y                       | 应用ID                                     |
| mode        | String  | Y                       | [支付方式编码](#jump_mode)                 |
| orderId     | Long    | Y                       | 订单ID                                     |
| action      | Integer | Y                       | 查询类型。1：查询支付结果，2：查询退款结果 |
| refundId    | String  | N                       | 退款单号。    查询退款结果时: 可以传订单号或者退款单号，推荐传退款单号。                                                     |

请求报文示例:
```json
{"appId":1,"orderId":1525410789232,"mode":"40004","refundId":582545684,"action":1}
```

### 2.3.2. 返回参数：
|参数名  	  |类型   	|是否必须       |	说明                                            |
| --------    | -----:  |  :----        |  :----                                            |
| retCode     | Integer | Y             | [返回状态码](#jump_tradeRetCode)                  |
| retMsg      | String  | Y             | 返回消息说明                                     |
| action      | Integer | Y             | 查询类型。1：查询支付结果，2：查询退款结果        |
| orderId     | String  | Y             | 订单号                                           |
| appId       | String  | Y             | 支付请求方的APPID                                |
| tradeId     | String  | Y             | 交易流水号（支付时为支付流水号，退款时为退款单号） |
| content     | String  | Y             | 第三方支付网关返回消息                             |
| thirdTradeNo| String  | Y             | 第三方支付流水号                                  |
| amount      | String  | Y             | 支付总金额（退款时，为实际退款金额），单位是元    |
| signature   | String  | Y             | 签名                                              |

返回报文示例：
```json
{"retCode":-99,"retMsg":"没有查询到该订单的支付流水","action":null,"amount":null,"content":"","orderId":null,"userId":null,"thirdTradeNo":null,"signature":"F9CF1429B6EF192DCBD6FA"}
```


#附录：

<span id="jump_mode">
### 1、支付方式编码(mode)：

|支付方式编码 	|  支付方式名称  	|
| --------      |   --------       |
| 10001         | 银行直连（个人银行卡），中国银行 |
|10002          | 银行直连（个人银行卡），中国农业银行|
|10003          | 银行直连（个人银行卡），中国工商银行 |
|10004          | 银行直连（个人银行卡），中国建设银行|
|10005          | 银行直连（个人银行卡），交通银行|
|10006          | 银行直连（个人银行卡），中国民生银行|
|10007          | 银行直连（个人银行卡），中信银行|
|10008          | 银行直连（个人银行卡），招商银行|
|10009          |银行直连（个人银行卡），中国邮政储蓄银行|
|10010          |银行直连（个人银行卡），兴业银行|
|10011          |银行直连（个人银行卡），中国光大银行|
|10012          |银行直连（个人银行卡），浦发银行|
|10013          |银行直连（个人银行卡），华夏银行|
|10014          |银行直连（个人银行卡），南京银行|
|10015          |银行直连（个人银行卡），渤海银行|
|10016          |银行直连（个人银行卡），杭州银行|
|10017          |银行直连（个人银行卡），北京农商银行|
|10018          |银行直连（个人银行卡），广发银行|
|10019          |银行直连（个人银行卡），平安银行|
|10020          |银行直连（个人银行卡），上海银行|
|10021          |银行直连（个人银行卡），宁波银行|
|10022          |银行直连（个人银行卡），北京银行|
|20001          |银联（个人）|
|20002          |银联（企业B2B）|
|30001          |支付宝扫码（PC端）|
|30002          |支付宝H5(手机网站)|
|30003          |支付宝APP(ios/android)|
|40001          |微信二维码（PC端）|
|40002          |微信H5（手机网站）|
|40003          |微信APP（ios/android）|
|40004          |微信公众号|
|50001          |线下转账|
|90001          |白条|

</span>

 
 <span id="jump_source">
### 2、订单来源(orderSource)：

|订单来源编码 	|  订单来源名称  	|
| --------      |   --------        |
| 1             |分销平台           |
| 2             |商城               |
| 3             |微信公众号         |
| 4             |手机wap站          |
| 5             |APP                |
| 99            |其他               |

</span>

<span id="jump_bizType">
### 3、业务类型(bizType)：

| 业务类型编码 	|  业务类型名称  	|
| --------      |   --------        |
| 1             | 在线支付          |
| 2             | 线下打款          |
| 3             | 会员充值          |
| 4             | 还款              |
| 99            | 其他              |

</span>

<span id="jump_deviceType">
### 4、终端设备类型(deviceType)：

| 终端设备编码 	|  终端设备名称  	|
| --------      |   --------        |
| PC            | 电脑              |
| ios           | iOS               |
| android       | android           |
| winPhone      | windowsPhone      |
| others        | 其他              |

</span>

 
<span id="jump_deviceCode">
###  5、终端设备编码(deviceCode)：

| 终端设备编码 	|  终端编码名称  	|
| --------      |   --------        |
| PC            | 电脑              |
| ios           | iOS               |
| android       | android           |
| winPhone      | windowsPhone      |
| others        | 其他              |

</span>




<span id="jump_tradeRetCode">
###  6、返回状态码(retCode)：

| 状态码 	    |  状态码名称  	|
| --------      |   --------    |
| 0             | 待支付        |
| 1             | 支付中        |
| 2             | 支付失败      |
| 3             | 支付成功      |
| 4             | 退款中        |
| 5             | 退款失败      |
| 6             | 退款成功      |
| -99           | 查询失败      |
</span>