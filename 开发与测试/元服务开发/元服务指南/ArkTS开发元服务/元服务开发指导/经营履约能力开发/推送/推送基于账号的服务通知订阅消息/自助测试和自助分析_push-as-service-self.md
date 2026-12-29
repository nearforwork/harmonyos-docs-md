# 自助测试和自助分析

## 自助测试

自助测试支持开发者模拟服务器推送基于账号的订阅消息，并且生成请求参数报文用于开发者构造发送请求使用。
> 说明
>
> 每个元服务每日至多可推送1000条测试通知，次日刷新可推送次数；包括元服务未上架前调用接口发送的通知以及在自助测试可视化界面发送成功的测试消息。

1. 登录AGC平台，点击"服务通知"菜单入口，进入"自助测试"页，点击"添加通知测试"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/3oAzLtzxSTabNO7f5u35Jw/zh-cn_image_0000002507978524.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=C61E8DD280ADAF48210DF99D5A44BE887A142AED350EAE7203C4EFB008A31EBF "单击放大")

2. 进入通知测试详情页，输入正确的模板ID，即可查询对应模板消息配置区。填写完对应的信息，点击"发送通知"按钮，即可将消息下发至对应接收用户设备上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/sRyJlwUYSnu2wC7Lfbws6w/zh-cn_image_0000002539818787.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=945B98904D1A16C49DDD1CF283CDA0BBA9BA8BA998402A75BB63213CDF6ADCE5 "单击放大")

3. 点击"生成报文"按钮，弹出报文内容弹窗，点击"复制"按钮，可全文复制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/F9qtn2bKRCKtkZAJhzD7fA/zh-cn_image_0000002539939141.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C89B804A04C7881AE6D6244521BF02BAE12BA7E87DB3564229D4BCD993C72A3 "单击放大")
   1. 基础配置
      * 接收用户openId：接收测试通知消息的用户的openId
      * 模板ID：成功选用模板对应的模板ID
      * 模板标题 ：选用模板对应的模板标题，自动关联模板ID显示
   2. 消息配置
      * 模板副标题：开发者在选用模板时配置的副标题
      * 参数信息：包括参数名，参数类型以及具体值，支持根据格式要求修改不同参数值

4. 点击"查看"按钮跳转至对应详情页，查看通知测试详情及测试结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/0Fvc_KpVS1SnL5VRumaQWA/zh-cn_image_0000002508139484.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B3E9B6A354DFFD32095E7F4403914E9D2C15B364E1F571C12D53DC664FB82A6 "单击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/r54Is6zOS5umqVCHUWGjwg/zh-cn_image_0000002402706357.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8C04B69D4BBE0BA2E0D2B444DF1EBC153FDC215D02E138085C95869EFCE62F2 "单击放大")

5. 如不需要测试记录，可点击"删除"按钮，删除对应的测试记录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/eqs41NT5Tp2sza9DZYGQ0A/zh-cn_image_0000002539941867.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=42810600D4A3D725193944B874A039D233BCAAEC97F997942AF52C4223C948B8 "单击放大")

## 自助分析

自助分析可帮助开发者追踪某通知消息推送情况以及通知模板的用户订阅情况。

### 消息追踪

登录AGC平台，点击"服务通知"菜单入口，进入"自助分析"页面。

输入三天内的有效requestId及正确的openId，点击"查询"按钮即可看到查询结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/ptl9cQqbT4aruNuS5eKOYQ/zh-cn_image_0000002539941981.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A268EB1C02A3E460F344298DD22DC5CE04A1E7FC06211DD2E452D402BF42BBA "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/CDknKA9VR3mF0CfUR36Yow/zh-cn_image_0000002402866209.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9451079242F83CD72A12AAAD6E893B9D4900EDAF7384F28E73B293ACA921CF7 "单击放大")

### 模板订阅状态轨迹

输入成功选用的模板ID和正确的openId，点击"查询"，即可看到指定模板在对应用户多个设备上的订阅状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/u57NMNtMTSuYw6Kyrv-ttg/zh-cn_image_0000002539822181.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=E23F9684B560E411750936F43370E38E81E83FFF074076645910E2D3F69C1424 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/SbDtqeX0Tkibe8Fz8ZvS-w/zh-cn_image_0000002402866221.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA879AA7E47D3DE0092290AB1E2B087D70151D2072762DF512D194B3C80FB04C)

