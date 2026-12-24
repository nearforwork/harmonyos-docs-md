# 版署实名认证申请

按照国家新闻出版署《关于开展网络游戏防沉迷实名认证系统接口对接工作的通知》，各游戏出版运营企业均须在2021年6月1日前完成国家新闻出版署的实名认证系统的接入。

为落实您和华为游戏中心联运的游戏执行通知要求，您需要完成如下2步才能完成国家新闻出版署实名认证系统的接入：

1. 向当地新闻出版局申请接入[网络游戏防沉迷实名认证系统](https://wlc.nppa.gov.cn/fcm_company/index.html#/login?redirect=/)，并获取"bizID（游戏核准（备案）识别码）"。
2. 在华为[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)提交bizID信息，并通过华为运营人员的审核。

华为游戏服务提供了华为账号登录时的实名认证功能，完成上述2步后，您的游戏将自动对接国家新闻出版署的实名认证系统并开启强制实名认证，无需您进行额外的开发。

## 前提条件

在华为HarmonyOS 开发者中心提交bizID信息的前提条件如下：

* 您已在[网络游戏防沉迷实名认证系统](https://wlc.nppa.gov.cn/fcm_company/index.html#/login?redirect=/)上勾选"实名认证"和"数据上报"权限，填写渠道商名称为"华为软件技术有限公司"，并获取"bizID（游戏核准（备案）识别码）"，bizID为6-14位的整数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/HqG9-CUKQzuMMwKvF7_Hyw/zh-cn_image_0000002764121364.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF4BC3DDD3DA81F0185CC01848575AC9EE5CF0A933CCD56B5EE760A52943DBC4)


* 您的游戏处于"准备提交"状态，且已配置应用分类。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/V5MceplVTKybQ3aKrTbRVg/zh-cn_image_0000002763961446.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DBB742514783C13F5A46425450A35E1A6C7BBB1104EA89C0F35451B5AAAB1FD)

## 操作步骤

在华为HarmonyOS 开发者中心提交bizID信息的操作步骤如下：

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/EtPWp3rwRK-ltKQ-Xh57TQ/zh-cn_image_0000002793440191.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=10B35696E1DD36BE46621231FFF6BB0942C7D9330ACB006975208632BBF5B8B3)，在筛选列表选择需要申请版署实名认证的游戏。选择"推广运营 > 产品运营 > 版署实名认证申请"，在页面右侧点击"创建申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/3tK0VTfKTL-0C0uHVlUbFQ/zh-cn_image_0000002793359999.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2910DCDB5A96B2DF2AAAF979878440D8CB27EA5C3F481249E7DE746DF0834330)
2. 在"创建申请"窗口中根据提示填写信息，完成后点击"提交"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/FJYz8KbqSrS5QbKwIrEEAg/zh-cn_image_0000002764121366.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=42E243BD0E9DCC27326BDD8C5EFBD14F88684CEC80C49AD2BE720C57F0F989F8)

   |配置项|说明|
   |:-----|:---------------------------------------------------------------------------------------------------------------|
   |版署实名认证|填写6~14位整数的游戏核准（备案）识别码bizID。 > 说明 > * 若输入小于6位或15到20位的数字，或输入非数字的字符，界面会提示bizID可能错误，但不影响提交申请。 > * 若输入超过20位的字符，则无法提交。|
   |是否开启试玩|根据国家出版署规定不能以任何形式给未成年人提供游戏，所以该配置项目前已**不生效**。|

3. 提交成功后进入运营审核流程。您可以在申请列表查看审核状态和审核意见。 说明
   >
   > 审批通过后可以再次创建申请，但是前一次审批通过的实名认证申请会被新的申请替换。若当前有正在审批的申请，则无法再次创建申请。
   > 注意
   >
   > 游戏在HarmonyOS 开发者中心提交上架前，您需要提交版署实名认证申请并通过审核，否则该游戏的上架申请可能会被驳回。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/4pnXsBLPQ4aWMKbGgcsHxg/zh-cn_image_0000002763961448.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BE40FA6DF95A380A53B6DABE87F7CFE4F62AA41D370406860B4E3C1FD69F6C2)

