# 配置开发者信息

如商家涉及开发接入场景（接收关注关系通知、发送模板消息、发布文章等），您需进入管理界面，配置开发者信息。

1、新建服务号项目。

登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)，选择"开发者管理"，进入菜单"ID、证书和Profile"，点击APP ID页面后选择"项目管理"，首次使用不存在项目ID时，需要给服务号创建一个项目，创建成功后可在页面上面获取到项目ID（调用开放能力API时需要用到）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/6Ar23GGfS8KjbPQ42SAxLA/zh-cn_image_0000002793713035.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FDFA80ADAC540106E13E24B2B65FA9DBB849F1F97E9CE36BA26026A0C6A2DDE "单击放大")

2.新建服务号凭证

进入[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/myProject) -"开发者管理"-"ID、证书和Profile"-"凭证"，选择项目级凭证，新建一个凭证。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/OhS6NmFKTEiEG1RKaJfSOA/zh-cn_image_0000002793712327.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC66A84791FF0B6CB850300E5D4708E7135A028189AFD7A704CC8F4BBF0ACFA1 "单击放大")

选择"服务账号凭证"，创建一个用于服务号开放能力的凭证。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/phjaOYJtQSq8VpU6zBjS0g/zh-cn_image_0000002764485492.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE3AB4D70EDC19B8A272F7E0EEC50BD83EBA3BBBFB299B36D15C267F5968ACD0 "单击放大")

输入信息确认后，提示已生成的信息，Json配置文件通过浏览器自动下载保存到计算机本地，请妥善保管配置文件中凭证，请勿随意发给未授权的第三方。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/3jgEYvjzS4ugq0LmBCcF_Q/zh-cn_image_0000002793794177.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F12FE7F37F98A4168EF47325C0280C55427D1642784EB662609BEE3E2262217 "单击放大")

3.设置服务号与项目和凭证的关联

返回商家服务号列表页，进入目标服务号管理页面"装修与设置"-"设置开发者信息"，选择"项目名称"和"凭证ID"，保存成功后，完成服务号与项目、凭证的关联。

需要关注关系通知，需要打开开关，开关关闭则平台不会发送关注关系通知。

服务号消息回调通知用于模板消息发送后，用户阅读结果的回执通知。开关关闭则不会发送通知给开发者。

填写回调接口配置的相关信息，完成后点击"提交"即可成功配置开发者信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/WB0MXRXvT5KfCgvLYkhqsg/zh-cn_image_0000002716263577.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=20CD36962E61E5BD20F75B19ACA8BB4E15E983FF551610BF7C46FF8DC5FCF2F1 "单击放大")

