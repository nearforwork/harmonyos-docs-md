# 申请二进制证书

二进制程序需使用华为颁发的二进制证书签名，才能在鸿蒙PC上正常运行。
> 说明
>
> 二进制证书仅支持企业开发者使用，且每个账号最多可申请3个二进制证书。

## 申请开通权限

二进制证书目前为受限开放，如需体验可通过[在线工单系统](https://developer.huawei.com/consumer/cn/support/feedback/#/)与我们联系。

工单"问题分类"请选择"开发者中心 > 开发者管理 > 证书、APP ID和Profile"，并在"问题描述"中提供如下信息：

* 企业名称及开发者ID
* 应用名称及APP ID
* 应用的业务场景与用途
* 申请的证书类型：二进制证书

## 准备工作

* 请准备好[证书请求文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual#section1245916381106)。
* 请确保您的账号角色已[获取"访问发布类证书"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002789634982__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > 证书"，进入"证书"页面，点击"新增证书"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/S3xxUjl6S9aVvA1kwM_QHA/zh-cn_image_0000002818835315.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=842AC26864CE91A4D9DE585786CD15C1C6DBE3BBBD54BADF53302C5A5AE45EF3)

3. 在弹出的"新增证书"窗口填写要申请的证书信息，点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/47IyJS6ERuu6gb7B4FmAJw/zh-cn_image_0000002818955241.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DE02664F3C37F0D89426DD3D6A55D22BE6081183CC016CAAA9BA7F2DDE71D3C)

   |参数|说明|
   |:------------|:-----------------|
   |证书名称|自定义证书名称，不超过100个字符。|
   |证书类型|选择"二进制证书"。|
   |选取证书请求文件（CSR）|上传准备好的证书请求文件。|

4. 证书申请成功后，"证书"页面展示证书名称等信息。点击"下载"，将生成的证书保存至本地，供后续发布签名使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/0VEHqZ7lRtqVarstVDgZHw/zh-cn_image_0000002789795852.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EB4B7C8F3B0E9EB4EE5D93980241C9299E2EC5A92C01EEE14B64E124121C8CE)

   > 注意
   > * 证书申请成功即为"生效"状态。若证书状态变为"失效"或"已吊销"，表示当前证书已不可用，您需要重新申请证书。
   > * 证书一旦废除将不可恢复，请谨慎操作。

