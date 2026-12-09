# 申请Developer ID证书

不上架华为应用市场，在本地安装的鸿蒙PC应用程序（含二进制程序），需要使用华为颁发的Developer ID证书签名，才能在鸿蒙PC上正常运行。
> 说明
>
> * 每个开发者账号最多可创建5个Developer ID证书。
> * Developer ID证书仅支持鸿蒙PC使用。

## 申请开通权限

Developer ID证书目前为受限开放，如需体验可向HarmonyOS 开发者中心公邮agconnect@huawei.com发送体验申请，申请格式如下：

邮件标题：【Developer ID证书申请】------应用名称

邮件正文：

1. 开发者ID：
2. 应用包名：
3. APP ID：
4. 业务场景与用途：
5. 公司名称：
6. 承诺声明："我承诺该应用未曾上架过华为应用市场"。

## 准备工作

* 请准备好[证书请求文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual#section1245916381106)。
* 请确保您的账号角色已[获取"访问发布类证书"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002789634982__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > 证书"，进入"证书"页面，点击"新增证书"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/sgQhLPblSzWyZjQkzKLV9Q/zh-cn_image_0000002818956187.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=273D81BE18A347A1425C06181899AA0AFA4CA40581477B99F69D6344A85A760A)

3. 在弹出的"新增证书"窗口填写要申请的证书信息，点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/LUQn7ZjsQ9-Il_5hc0X07w/zh-cn_image_0000002792740748.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFEA535D33D6E6F206CA4BEB7824A8C8BE9D8903CFA2535044B618958E61F842)

   |参数|说明|
   |:------------|:------------------|
   |证书名称|自定义证书名称，不超过100个字符。|
   |证书类型|选择"Developer ID证书"。|
   |选取证书请求文件（CSR）|上传准备好的证书请求文件。|

4. 证书申请成功后，"证书"页面展示证书名称等信息。点击"下载"，将生成的证书保存至本地，供后续发布签名使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/cujdlJ-uSCaQxz8EpCO4vA/zh-cn_image_0000002818836267.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9126FBDC6E9BF19FE5D9661FF6CAD020DB2E3D3A46632D32A034B35FF987148D) 注意
   > * 证书申请成功即为"生效"状态。若证书状态变为"失效"或"已吊销"，表示当前证书已不可用，您需要重新申请证书。
   > * 证书一旦废除将不可恢复，请谨慎操作。

