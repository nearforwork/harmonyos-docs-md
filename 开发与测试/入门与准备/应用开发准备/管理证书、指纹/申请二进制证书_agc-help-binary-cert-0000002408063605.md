# 申请二进制证书

> 注意
>
> 二进制证书现已不再支持新增申请。如需继续使用，可通过鸿蒙PC的本地安装方式完成，请申请[Developer ID 证书](https://developer.huawei.com/consumer/cn/doc/app/hdc-developerid-cert-0000002794640291)，用于应用签名及鸿蒙 PC 本地分发。已签发的存量二进制证书，在有效期内可继续使用。

二进制程序需使用华为颁发的二进制证书签名，才能在鸿蒙PC上正常运行。
> 说明
>
> 二进制证书仅支持企业开发者使用，且每个账号最多可申请3个二进制证书。

## 准备工作

* 请准备好[证书请求文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual#section1245916381106)。
* 请确保您的账号角色已[获取"访问发布类证书"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002789634982__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > 证书"，进入"证书"页面，点击"新增证书"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/FEprFLVxTLCvsLIAjW3JGQ/zh-cn_image_0000002818835315.png?HW-CC-KV=V1&HW-CC-Date=20261218T081830Z&HW-CC-Expire=31536000000&HW-CC-Sign=81B515B185CE862982A3054A4DB2E25FB55A29414843F9BAD75C329840E22DA8)

3. 在弹出的"新增证书"窗口填写要申请的证书信息，点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/tyv85IZ0QW6jnHmKEDKZqw/zh-cn_image_0000002818955241.png?HW-CC-KV=V1&HW-CC-Date=20261218T081830Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EF960EE4B2E21A85DAB6BEC3530A9660F30E5DCD01B137B4C44D18E5FE17EE5)

   |参数|说明|
   |:------------|:-----------------|
   |证书名称|自定义证书名称，不超过100个字符。|
   |证书类型|选择"二进制证书"。|
   |选取证书请求文件（CSR）|上传准备好的证书请求文件。|

4. 证书申请成功后，"证书"页面展示证书名称等信息。点击"下载"，将生成的证书保存至本地，供后续发布签名使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/Yg2t_KBQRpyGWuttTbVPVg/zh-cn_image_0000002789795852.png?HW-CC-KV=V1&HW-CC-Date=20261218T081830Z&HW-CC-Expire=31536000000&HW-CC-Sign=51DF032594752A3DC31A099E84134EE5F1AB558CE00149E1A407765D48238C84)

   > 注意
   > * 证书申请成功即为"生效"状态。若证书状态变为"失效"或"已吊销"，表示当前证书已不可用，您需要重新申请证书。
   > * 证书一旦废除将不可恢复，请谨慎操作。

