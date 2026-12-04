# 位置推荐开发指导

如果您需要将多个第三方服务商的Beacon信标设备信息同步至HarmonyOS 开发者中心，为提高录入效率，您可以直接调用设备管理API接口注册信标设备。

基本开发流程如下：

* [获取服务端API授权](#section111031455161510)：通过API客户端方式获取HarmonyOS 开发者中心服务端授权。
* [调用位置服务的"关键字搜索"接口查询设备位置信息](#section4797182615615)：基于您传入的关键字和可选的地理范围参数，查询Beacon设备所处位置的详细信息。
* [同步设备信息](#section545341041615)：Beacon设备准备就绪或采购完成后，您即可调用同步设备信息接口注册一个或多个信标设备。
* [（可选）更新设备信息](#section163571054104919)：信标设备注册完成后，若您需要修改信标设备的某些信息，您可以调用同步设备信息接口进行修改。

## 获取服务端API授权

要发起一个基本的近场管理API调用，您需要先获得HarmonyOS 开发者中心服务端的授权。目前您可以通过以下两种方式获得授权：

* **[（推荐）Service Account方式](#section144411716143212)**

  使用Service Account（服务账号），您可以实现服务器与服务器之间接口的鉴权，相比API客户端方式更安全。
  > 说明
  >
  > Service Account即将替代API客户端，新创建凭据请您选择Service Account，并请尽快将您使用的API客户端切换到Service Account。
* **[API客户端方式](#section112481434183417)**

  使用API客户端，您可以以应用的身份进行API操作，API访问权限由API客户端的角色来确定。此方式适合开发者自己的IT系统对接HarmonyOS 开发者中心时使用。

### （推荐）Service Account方式

要发起一个基本的Service Account方式的API调用，您需要在HarmonyOS 开发者中心中管理您的Service Account。

基本流程如下：

1. [创建服务账号凭证](#ZH-CN_TOPIC_0000002764135158__zh-cn_topic_0000002382856321_p61931394220)
2. [获取鉴权令牌](#ZH-CN_TOPIC_0000002764135158__zh-cn_topic_0000002382856321_p469213591528)
3. [访问API](#ZH-CN_TOPIC_0000002764135158__zh-cn_topic_0000002382856321_p387913419143)

**创建服务账号凭证**

服务账号凭证是用于管理使用Service Account鉴权方式访问API的身份凭据，您可以给不同角色创建不同的服务账号凭证，使不同角色可以访问对应权限的API。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > 凭证"，选择"项目级凭证"页签，在"服务账号凭证"栏点击"创建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/q4EAF50vSYq19rVsyXMsZQ/zh-cn_image_0000002735784398.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=55CF2F205BCE0303ED8872BB0B778C2D7574A58A1CE08159190C971B3434AAD2)

3. 在"创建服务账号凭证"页面，配置相关信息后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/kN7KVuA_SMmTCHjdhf8cUA/zh-cn_image_0000002735944264.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=98C13AD5E7FE9B82094AA473D6F5BB6D8D408A3C3AA030757A05A0DA3F756509)

   |参数|说明|
   |:---|:------------------------------------------------------------------------------------------------------------------------------------|
   |凭证名称|输入自定义的服务账号名称。|
   |凭证级别|默认为"项目级凭证"，不可更改。|
   |项目|选择你希望通过创建的项目级凭据访问的项目。|
   |角色|选择的角色决定了该服务账号密钥具有的权限，具体角色对应的权限请参考[角色与权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-rolepermission-admin-0000002732287028)。|
   |描述|填写服务账号描述。|
   |公钥|点击下方"生成公私钥"，平台会为您生成公私钥。公钥信息会填充至"公钥"文本框，私钥将包含在凭证文件中。 > 注意 > 如果不点击"生成公私钥"，后续下载的凭证文件中将不包含私钥信息。|


4. 服务账号创建成功，平台将自动下载对应的"******private.json"格式的凭证文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/LH3xkivMS6iSmDG8neflZQ/zh-cn_image_0000002735784638.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AE61583F5140FC587BD33F49D485A85A68D2CE8F5E41E9A7E398DBBE08C6E66)

   凭证文件信息如下，请妥善保存。

   ```screen
   {
       "project_id": "244********17868",
       "key_id": "79******b9",
       "private_key": "-----BEGIN PRIVATE KEY-----\n******\n-----END PRIVATE KEY-----\n",
       "sub_account": "10*****19",
       "auth_uri": "https://******",
       "token_uri": "https://oauth-login.cloud.huawei.com/oauth2/v3/token",
       "auth_provider_cert_uri": "https://******",
       "client_cert_uri": "https://******"
   }
   ```

5. （可选）每个服务账号凭证最多可以添加10对公私钥，可点击服务账号凭证所在行的"添加"增加新的公私钥。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/Vfb5BczQT6a9y9lhvDcfiA/zh-cn_image_0000002735945978.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E00480A5F5CE315682D20FCA89D43F59E225AE8155F0079499B32BC0C2121425)

**获取鉴权令牌**

创建服务账号凭证后，您可以使用凭据文件中返回的key_id和private_key来获取鉴权令牌，从而访问API。

Service Account鉴权令牌为JWT（JSON Web Token）格式字符串，JWT数据格式包括Header（头部）、Payload（负载）和Signature（签名），示例：eyJraWQiOiIx******.eyJhdWQiOiJodHR******.QRodgXa2xeXSt4Gp******

1. 生成JWT Header数据。 根据文件中的key_id字段拼接JSON体，对JSON体进行BASE64编码，生成Header数据，示例：eyJraWQiOiIx******。

   ```screen
   {
     "kid": "79******b9",
     "typ": "JWT",
     "alg": "PS256"
   }
   ```

   |参数|说明|
   |:--|:----------------------|
   |kid|填写JSON凭据文件中的key_id字段的值。|
   |typ|数据类型，固定为：JWT。|
   |alg|算法类型，固定为：PS256。|

2. 生成JWT Payload数据。 根据文件中的sub_account字段拼接JSON体，对JSON体进行BASE64编码，生成Payload数据，示例：eyJhdWQiOiJodHR******。

   ```screen
   {
     "aud": "https://oauth-login.cloud.huawei.com/oauth2/v3/token",
     "iss": "10*****19",
     "exp": 1581410664,
     "iat": 1581407064
   }
   ```

   |参数|说明|
   |:--|:------------------------------------------------------------|
   |aud|固定为：https://oauth-login.cloud.huawei.com/oauth2/v3/token。|
   |iss|JSON凭据文件中sub_account字段的值，标识数据生成者。|
   |exp|JWT到期时间，UTC时间戳，比iat晚3600秒。|
   |iat|JWT签发时间，UTC时间戳，为自UTC时间1970年1月1日00:00:00的秒数（您的服务器时间需要校准为标准时间）。|

3. 生成JWT Signature数据。 将完成BASE64编码后的Header字符串与Payload字符串，通过"."进行连接，并在业务应用中，通过密钥JSON文件中的private_key（华为不进行存储，请您妥善保管），使用SHA256withRSA/PSS算法对拼接的字符串签名，生成Signature数据，示例：QRodgXa2xeXSt4Gp******。

您可以在应用程序中参考如下代码来获取鉴权令牌，完整Demo请参见[服务端示例代码](https://developer.huawei.com/consumer/cn/doc/HMSCore-Examples/server-sample-code-0000001057110387)。

```screen
public class JWTGenerateDemo {
    // please replace it with the private_key in your json file
    // this is the plain text in this demo, please encrypt the private key in your code, only get the string between
    // '-----BEGIN PRIVATE KEY-----\n' and '\n-----END PRIVATE KEY-----\n'
    private static final String PRIVATE_KEY = "******";

    // please replace it with the sub_account in your json file
    private static final String ISS = "10*****19";

    // please replace it with the key_id in your json file
    private static final String KID = "79******b9";

    private static final String AUD = "https://oauth-login.cloud.huawei.com/oauth2/v3/token";

    private static final String ALG_PS256 = "PS256";

    private static final String DOT = ".";

    private static PrivateKey getPrivateKey(String key) throws NoSuchAlgorithmException, InvalidKeySpecException {
        PKCS8EncodedKeySpec keySpec = new PKCS8EncodedKeySpec(decodeBase64(key));
        KeyFactory keyFactory = KeyFactory.getInstance("RSA");
        return keyFactory.generatePrivate(keySpec);
    }

    private static byte[] decodeBase64(String Base64Str) {
        return Base64.decodeBase64(Base64Str.getBytes(StandardCharsets.UTF_8));
    }

    private String createJwt()
        throws NoSuchAlgorithmException, InvalidKeySpecException, InvalidKeyException, SignatureException {
        long iat = System.currentTimeMillis() / 1000;
        long exp = iat + 3600;

        // jwt header
        JSONObject header = new JSONObject();
        header.put("alg", ALG_PS256);
        header.put("kid", KID);
        header.put("typ", "JWT");

        // jwt payload
        JSONObject payload = new JSONObject();
        payload.put("aud", AUD);
        payload.put("iss", ISS);
        payload.put("exp", exp);
        payload.put("iat", iat);

        // jwt signature
        byte[] encodeHeaderBytes = Base64.encodeBase64URLSafe(header.toString().getBytes(StandardCharsets.UTF_8));
        byte[] encodePayloadBytes = Base64.encodeBase64URLSafe(payload.toString().getBytes(StandardCharsets.UTF_8));
        String encodeHeader = new String(encodeHeaderBytes, StandardCharsets.UTF_8);
        String encodePayload = new String(encodePayloadBytes, StandardCharsets.UTF_8);
        String jwtHeaderAndPayload = encodeHeader + DOT + encodePayload;
        Signature signatureInstance = Signature.getInstance("SHA256withRSA/PSS", new BouncyCastleProvider());
        signatureInstance.initSign(getPrivateKey(PRIVATE_KEY));
        signatureInstance.update(jwtHeaderAndPayload.getBytes(StandardCharsets.UTF_8));
        String signature =
            new String(Objects.requireNonNull(Base64.encodeBase64URLSafe(signatureInstance.sign())), StandardCharsets.UTF_8);

        return jwtHeaderAndPayload + DOT + signature;
    }

    public static void main(String args[])
        throws InvalidKeySpecException, NoSuchAlgorithmException, SignatureException, InvalidKeyException {
        JWTGenerateDemo JWTGenerateDemo = new JWTGenerateDemo();
        System.out.println(JWTGenerateDemo.createJwt());
    }
}
```

**访问API**

在调用API时，把已获取的鉴权令牌置于Authorization头部以完成鉴权。

```screen
GET /v1/demo/indexes HTTP/1.1
Authorization: Bearer eyJraWQiOiIx******.eyJhdWQiOiJodHR******.QRodgXa2xeXSt4Gp******
Host: connect-api.cloud.huawei.com
```

### API客户端方式

要发起一个基本的API客户端方式的API调用，您需要在HarmonyOS 开发者中心管理您的API客户端。

基本流程如下：

1. [创建API客户端](#ZH-CN_TOPIC_0000002764135158__zh-cn_topic_0000002382856321_p19414930171812)
2. [获取访问API的Token](#ZH-CN_TOPIC_0000002764135158__zh-cn_topic_0000002382856321_p1521319438253)
3. [访问API](#ZH-CN_TOPIC_0000002764135158__zh-cn_topic_0000002382856321_p1352615289274)

**创建API客户端** **凭证**

API客户端凭证是用于管理使用API客户端鉴权方式访问API的身份凭据，您可以给不同角色创建不同的API客户端凭证，使不同角色可以访问对应权限的API。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > 凭证"，选择"项目级凭证"页签，在"API客户端凭证"栏点击"创建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/nkx5yxt9R4-PhzOyJ1n0zQ/zh-cn_image_0000002765467031.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A5F7B5AF2AE3453B28035861DF3A07D8C4C117D6C6BEA0ED0834559BCA16AA3)

3. 在"创建API客户端凭证"页面，配置相关信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/H5FRYqBaRySGMnocKNJjxg/zh-cn_image_0000002735947612.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B147F02DD9905F90300B912C75FA240C47190C8A72BBFB39408526C359090819)

   |参数|说明|
   |:---|:------------------------------------------------------------------------------------------------------------------------------------|
   |凭证名称|输入自定义的API客户端名称。|
   |项目|选择服务所属的项目。|
   |角色|选择的角色决定了该API客户端具有的权限，具体角色对应的权限请参考[角色与权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-rolepermission-admin-0000002732287028)。|

4. API客户端凭证创建成功后，可获取"凭证ID"和"密钥"。后续需要使用凭证ID和密钥获取访问API的Token。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/6VDSiAzjThidlsLQ-ysOcA/zh-cn_image_0000002765467255.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=070EE3E0D5DE84693ADF14D598B879D2FEEF925ABE22A4BDBDB7E934FD9CF049)

**获取访问API的Token**

创建完API客户端后需要到华为HarmonyOS 开发者中心进行鉴权，鉴权通过后将获得用于访问API的Access Token。用户凭借该Access Token即可访问设备管理API。

您需要在您的应用程序中编写一段调用[获取Token](https://developer.huawei.com/consumer/cn/doc/app/agc-help-connect-api-obtain-server-auth-0000002271134661#section12242154616187)接口的代码来获取Access Token。

获取Access Token后，您在访问设备管理相关API接口时可携带该Access Token进行身份验证。该Access Token的有效期由返回参数expires_in指定，如果Access Token失效，则需要重新调用获取Token接口获取。

**访问API**

获取到鉴权通过后的Access Token，您即可以调用对应的设备管理API来完成相应的功能开发，详细的调用方法请参见[API定义](https://developer.huawei.com/consumer/cn/doc/app/agc-help-beacon-regist-api-0000002348998430)。
> 注意
>
> 访问设备管理API的API客户端，必须具有该API对应的权限。

## 调用位置服务的"关键字搜索"接口查询设备位置信息

同步Beacon设备信息之前，您首先需要调用位置服务的"关键字搜索"接口查询出设备所处位置的详细信息。

### 开启位置服务

使用位置服务前，需要您先在HarmonyOS 开发者中心打开位置服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"开发者管理"页面。
2. 在左侧导航栏选择"ID、证书和Profile > APP ID "，点击"开放能力管理"页签下的"API管理"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/I_d4zkPRQqGdJIkRzlOYjA/zh-cn_image_0000002793375713.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E74758652FB204B51E6C2C6945FE9E05160EA77D09B502D6C304138DB29D237 "点击放大")

3. 在页面顶端选择需要开通位置服务的应用，在搜索框输入"位置服务"，打开"位置服务"右侧的开关即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/DovuDXh3SEaWTwXkzTWDIQ/zh-cn_image_0000002764137086.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3D58751C7DF13DA665AD28219AE48BE16A3BFB10F3F489C855C70B9CCFD2217)

### 调用"关键字搜索"接口查询设备位置

基于您传入的关键字和一些可选的地理范围参数，查询出Beacon设备所处位置的详细信息。

"关键字搜索"接口具体实现和调用示例请参见[关键字搜索](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-References/webapi-keyword-search-0000001050161916)。

## 同步设备信息

Beacon设备准备就绪或采购完成后，您即可调用[同步设备信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-beacon-regist-api-0000002348998430)接口注册一个或多个Beacon信标设备至HarmonyOS 开发者中心。

接口调用成功后，您可以通过如下方法查询当前已经同步的信标设备数据：

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 在左上角的应用列表中选择您的应用/元服务。
3. 若应用类型是HarmonyOS应用，则在左侧菜单栏选择"推广运营 > 增长运营 > 近场服务 > 设备管理"；若应用类型是元服务，则选择"基础服务 > 近场服务 > 设备管理"。
4. 在设备管理主界面，即可查看已注册的信标设备信息。

## （可选）更新设备信息

信标设备注册完成后，若您需要修改信标设备的某些信息，可以调用[同步设备信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-beacon-regist-api-0000002348998430)接口进行修改，系统根据您传入的locationDeviceId确定要修改的目标信标设备。
> 注意
>
> uuid、major、minor、deviceModel、deviceRole和mac不允许修改，须与首次创建信标设备的传值保持一致。
