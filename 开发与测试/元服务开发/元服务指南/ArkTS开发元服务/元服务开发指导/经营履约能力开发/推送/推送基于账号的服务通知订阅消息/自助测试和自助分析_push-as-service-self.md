# 自助测试和自助分析

## 自助测试

自助测试支持开发者模拟服务器推送基于账号的订阅消息，并且生成请求参数报文用于开发者构造发送请求使用。
> 说明
>
> 每个元服务每日至多可推送1000条测试通知，次日刷新可推送次数；包括元服务未上架前调用接口发送的通知以及在自助测试可视化界面发送成功的测试消息。

1. 登录AGC平台，点击"服务通知"菜单入口，进入"自助测试"页，点击"添加通知测试"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/n-lYqhwAQs-2SJR61DZAPQ/zh-cn_image_0000002507978524.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=33EC3F5E734C1C154E5228F1D54157AA711D300B6AEBF4DABD4298D223EE9B33 "单击放大")

2. 进入通知测试详情页，输入正确的模板ID，即可查询对应模板消息配置区。填写完对应的信息，点击"发送通知"按钮，即可将消息下发至对应接收用户设备上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/x-KCYFa-TZ-tv4GEV8fv3g/zh-cn_image_0000002539818787.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A68B780617251D96B4042A75CEB160BD61DD3B532ED19863D36ACD1FFC20502B "单击放大")

3. 点击"生成报文"按钮，弹出报文内容弹窗，点击"复制"按钮，可全文复制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/GLO9-1mcS1SqwwGG-dypTw/zh-cn_image_0000002539939141.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D46D07D0265C2BE39D52B84600F7CFCB18BBD2C839249601AD60A51F270CB27 "单击放大")
   1. 基础配置
      * 接收用户openId：接收测试通知消息的用户的openId
      * 模板ID：成功选用模板对应的模板ID
      * 模板标题 ：选用模板对应的模板标题，自动关联模板ID显示
   2. 消息配置
      * 模板副标题：开发者在选用模板时配置的副标题
      * 参数信息：包括参数名，参数类型以及具体值，支持根据格式要求修改不同参数值

4. 点击"查看"按钮跳转至对应详情页，查看通知测试详情及测试结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/X6pJVutSSyySG4gMYhpjjA/zh-cn_image_0000002508139484.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F2771B10306BBF3418EB9FEB1304BA205F8F92C0925CDF18269FC550A4BDE7E "单击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/ZV1gszACT5uXRJGtXbIHTw/zh-cn_image_0000002402706357.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=77BBFBB266A309E6C084A8FE0E2208282E6A19F1225584F9A9060B48AE578AD0 "单击放大")

5. 如不需要测试记录，可点击"删除"按钮，删除对应的测试记录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/gnHh0_PhSLGkPh9yT6OyoQ/zh-cn_image_0000002539941867.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A10FC5B81963C8443488668E74C60EB7797A28F3477DDF17E4CC66CB64BFAF12 "单击放大")

## 自助分析

自助分析可帮助开发者追踪某通知消息推送情况以及通知模板的用户订阅情况。

### 消息追踪

登录AGC平台，点击"服务通知"菜单入口，进入"自助分析"页面。

输入三天内的有效requestId及正确的openId，点击"查询"按钮即可看到查询结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/XYkHp5rDT9uqXinFMBsMUA/zh-cn_image_0000002539941981.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B354ED24E3BC98F9D45B81AA0CC9E28C4C1D7663EEF31875033BA0AC2D70D9D2 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/ecp0tcDhTgOP-FZ83L56pA/zh-cn_image_0000002402866209.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD851E66E300E4300A371086B7C7655FDB040D0FB3EFA7DC863E6B563191AC22 "单击放大")

### 模板订阅状态轨迹

输入成功选用的模板ID和正确的openId，点击"查询"，即可看到指定模板在对应用户多个设备上的订阅状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/CIcxK-oKTMyOT8NZ1K29WA/zh-cn_image_0000002539822181.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=95071FCB9FA4650904CC9150B9BE25089510E75862668AEE30FB6AD143DE4E02 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/tK4y-O_XTRSqBqov-Vb_UA/zh-cn_image_0000002402866221.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B82C8E0CCD780992C3734DD6E18946F0264D80D76750F3750CEF13DE57525AF0)

