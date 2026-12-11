# 申请发布证书

在发布阶段，您需要使用发布证书和发布Profile重新手动签名后，才能编译构建正式发布包。请参考本文档申请并下载发布证书，手动签名的完整操作请参考[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)。
> 说明
>
> 每个账号最多可申请3个发布证书。

## 前提条件

* 您已准备好[证书请求文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual#section1245916381106)。
* 您的账号角色已[获取"访问发布类证书"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002752529227__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > 证书"，进入"证书"页面，点击"新增证书"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/OGUpyD9dRiOCnFYmO_teog/zh-cn_image_0000002723940160.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D1C68B7E417BFF98C335502F346A355D820D6915EFE4BAE1E2AAA85E29919C5)

3. 在弹出的"新增证书"窗口填写要申请的证书信息，点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/BNSV4OZjQkSykeDcqaIZOw/zh-cn_image_0000002719089796.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=17642122CFD7AA71C405B4EE2DFF622B529AA9BCB151D5D23FEFB95AA6EA975A)

   |参数|说明|
   |:------------|:-----------------|
   |证书名称|自定义证书名称，不超过100个字符。|
   |证书类型|选择"发布证书"。|
   |选取证书请求文件（CSR）|上传准备好的证书请求文件。|

4. 证书申请成功后，"证书"页面展示证书名称、状态、失效日期等信息。 说明
   >
   > 证书申请成功即为"生效"状态。目前实名认证开发者的发布证书有效期为3年。证书到期目前暂不影响在架应用，但更新版本时若上传过期证书签名的软件包会失败，建议您及时更换证书与Profile。
   >
   > 若证书状态变为"失效"或"已吊销"，表示当前证书已不可用，且通过此证书申请的Profile也会全部失效或吊销。您需要重新申请证书与Profile。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/JnrjLXOPS9aFoHljKpeeew/zh-cn_image_0000002748609777.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2169596CE1AC709E80C817C1558F5BAACB6780C4A7D442FBB0D4CFDC715A3603)

   * 点击"下载"，可将生成的证书保存至本地，供后续发布签名使用。 说明
     > * 在发布阶段，如果您更新发布证书，则需要[同步更新发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)。
     > * 更新版本时您需要使用同一个CSR文件生成的证书，并使用新证书更新Profile文件。
   * 点击"废除"，可删除证书。**证书一旦废除将不可恢复，且通过此证书申请的Profile也会全部失效，请谨慎操作。废除证书目前暂不影响在架应用。**
   * 点击"备案信息"，可获取证书的公钥和指纹，方便您完成备案。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/8Lksnk05SAiZyyAp7me0-w/zh-cn_image_0000002719089800.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2304A54A97F0D4E7C6FA7BA4DC1D57156B69B9D9A7267B5ADC2B8653CBDA8E3)

5. （可选）如您之前使用调试证书配置过公钥指纹，上架前需要将调试证书指纹更新为发布证书指纹。申请发布Profile时，HarmonyOS 开发者中心会自动将Profile关联的发布证书对应的指纹添加到应用/元服务，无需您再手动配置，建议您在上架前确认指纹已更新。

