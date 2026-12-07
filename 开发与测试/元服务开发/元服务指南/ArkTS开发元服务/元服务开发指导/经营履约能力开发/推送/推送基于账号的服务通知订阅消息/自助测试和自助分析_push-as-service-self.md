# 自助测试和自助分析

## 自助测试

自助测试支持开发者模拟服务器推送基于账号的订阅消息，并且生成请求参数报文用于开发者构造发送请求使用。
> 说明
>
> 每个元服务每日至多可推送1000条测试通知，次日刷新可推送次数；包括元服务未上架前调用接口发送的通知以及在自助测试可视化界面发送成功的测试消息。

1. 登录AGC平台，点击"服务通知"菜单入口，进入"自助测试"页，点击"添加通知测试"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/tCU4MX4lQ4m7HJwlQv7MYQ/zh-cn_image_0000002507978524.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=647EE66B4BF48CDE9B718DAB5373DB5EB5883AF735B528464888F8AE04087826 "单击放大")

2. 进入通知测试详情页，输入正确的模板ID，即可查询对应模板消息配置区。填写完对应的信息，点击"发送通知"按钮，即可将消息下发至对应接收用户设备上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/a8iqqypBTCavLLu6D_0wVA/zh-cn_image_0000002539818787.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FF0768FA445B14B6C32035B0792191D840D2C142A6DE503F88DB348E41F894C "单击放大")

3. 点击"生成报文"按钮，弹出报文内容弹窗，点击"复制"按钮，可全文复制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/t_BxOIGnSm23sI1dr2a-yw/zh-cn_image_0000002539939141.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=75F992E1DC7AC8BDF6B8D19C62D9645D13719B753229546F7B43706E423996B4 "单击放大")
   1. 基础配置
      * 接收用户openId：接收测试通知消息的用户的openId
      * 模板ID：成功选用模板对应的模板ID
      * 模板标题 ：选用模板对应的模板标题，自动关联模板ID显示
   2. 消息配置
      * 模板副标题：开发者在选用模板时配置的副标题
      * 参数信息：包括参数名，参数类型以及具体值，支持根据格式要求修改不同参数值

4. 点击"查看"按钮跳转至对应详情页，查看通知测试详情及测试结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/6ty8BOqJTQaDg1iAwhl8VQ/zh-cn_image_0000002508139484.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=C92DF160B20479D2884380215C91618464E836EDD5FABF639159B5215479F29F "单击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/mGZr7NSFR7qHVFG8MM-gJg/zh-cn_image_0000002402706357.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9DA5D2DCA35D7961EBC7BB885180F5483EFECD5B303C432A404D75604C470B9 "单击放大")

5. 如不需要测试记录，可点击"删除"按钮，删除对应的测试记录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ADrd6ir3RViXO8idXMWUrw/zh-cn_image_0000002539941867.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=522C81AB081100CF09CDB5170D794582C350820C0A753B6526AD61AACEED99E3 "单击放大")

## 自助分析

自助分析可帮助开发者追踪某通知消息推送情况以及通知模板的用户订阅情况。

### 消息追踪

登录AGC平台，点击"服务通知"菜单入口，进入"自助分析"页面。

输入三天内的有效requestId及正确的openId，点击"查询"按钮即可看到查询结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/ouY93vbRR7yF457qzBV85Q/zh-cn_image_0000002539941981.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF527AF3324823B58111289A9EFFD5FEC928DC9AF084F1CFC4D6FD01280F0328 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/dZKa2QKpS76OUDSSBI9LNw/zh-cn_image_0000002402866209.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=5670F07EDA6B7195F4B49E4AB4103EDFC6790A2D77FE85091158A8B839FAC753 "单击放大")

### 模板订阅状态轨迹

输入成功选用的模板ID和正确的openId，点击"查询"，即可看到指定模板在对应用户多个设备上的订阅状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/njlmZQ-8QZ6P-AxcPZcppQ/zh-cn_image_0000002539822181.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=520482D033DDFBA5C50CD638B457EB29CB75166C5BEF30228A63B2D26CE3CEC8 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/3fCaBZOARnGbui0GirK3hg/zh-cn_image_0000002402866221.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=3796685FAB21F792682535E33331246A179B82FCA5CC0E3127C8110479F31D9C)

