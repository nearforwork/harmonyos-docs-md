# 设置支付服务端回调

若您的游戏对安全性要求比较高，可以不使用客户端数据，直接通过服务端向华为支付服务器发起校验请求，进一步确认订单的准确性。

## 配置回调地址

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，在左上角筛选需要查询信息的快游戏。
2. 选择"盈利 > 应用内支付服务 > 配置"，在"应用配置"页面打开"订单/订阅关键事件通知"开关，在弹出"开启订单/订阅关键事件通知"的窗口中填写信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/Pe6pKtE0QNiIYF5dzeG_Eg/zh-cn_image_0000002399803489.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=8750D4028DD0FEC342CCCAE7B9035F40606EFEE17C03795EA84427F583CAC77F)

   |信息项|说明|
   |:-----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |通知服务版本|请选择**V2**版本的关键事件通知类别。|
   |通知接收地址|华为应用内支付服务器将发送此接收地址告知V2版本的关键事件，将作为[关键事件通知V2版本](https://developer.huawei.com/consumer/cn/doc/HMSCore-References/api-notifications-about-subscription-events-v2-0000001385268541#section1943932814710)的接口URL。请填写具备商业域名机构颁发证书的**HTTPS**地址。 > 说明 > 建议所有的关键事件均配置在同一个接收地址，以便更好、更及时地为玩家提供服务。|

3. 成功配置回调地址后，通知版本和接收地址均会展示在下方。您可以点击"编辑"修改通知内容。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/JPDc-CH3R5aV3-eUU--OIQ/zh-cn_image_0000002366163696.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=64D5BF18D1649E72A1F312DEF6B598F8CCDC5AEE69EB0239E4CEF407894D31BA)

## 选择签名算法

请根据实际情况指定[关键事件通知版本v2](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-References/api-notifications-about-subscription-events-v2-0000001385268541#section18290165220716)请求体中的签名算法：

* 关闭状态：默认状态，签名**推荐** 使用**SHA256WithRSA**算法。
* 打开状态：签名使用**SHA256WithRSA/PSS**算法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/wBn0OXSWQDaKEvR7cIs8nA/zh-cn_image_0000002399683589.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=24789AFC8065CEAD55957D3DCE3BF0A6086C3326ECE85A78B77D35A7756A43A1)

