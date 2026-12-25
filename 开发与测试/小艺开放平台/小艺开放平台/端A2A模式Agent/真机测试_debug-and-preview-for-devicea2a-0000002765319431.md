# 真机测试

完成配置后先点击页面右上角"保存"，"保存"只更新草稿，端Agent模式不支持云侧调试，要在手机上看到最新配置还需要发布真机测试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/E6RookeaSKegAt4sozHqIw/zh-cn_image_0000002803646689.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ECCD563399E41B0C535026E26065251C81C60895BA1C7B6F3644A3A4A360B60 "点击放大")

**配置真机测试用户组**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/0bj1Nc3PTymXXo5T0k9xng/zh-cn_image_0000002774327264.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=348B928FD1B61A71724E712DAE20C3856190E595490B846D5827D496C3E6789B "点击放大")

**发起第一次对话**

在测试真机的小艺对话列表中找到刚发布的Agent，真机测试的Agent会带有"开发中"的标志。第一次可只验证一问一答，确保小艺和APP消息已经互通。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/GQFpPY1bQZ-qFj2mxL0AfQ/zh-cn_image_0000002803993581.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF654FCE05731E9AEC13CF4A2A51F67C88179AD14A00EC4941560648D3FEFAAB "点击放大")

**错误调试，如果对话中信息无响应，同时查看DevEco Studio HiLog**

手机端不显示详细接入错误，可能对话发出后无任何响应，因此对话失败时，请同时打开DevEco Studio Log/[HiLog](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/hilog)，选择测试真机和APP进程，并按接入层TAG过滤。

正常情况能够看到[onConnect](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-agent-agentextensionability#onconnect)、[onAuth](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-agent-agentextensionability#onauth)、[onData](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-agent-agentextensionability#ondata)和sendData success。出现onData说明消息已经进入APP；出现sendData success说明APP已经回包。

如对话正常，则会显示开发者预设的信息，如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/uuOuA3MyRwmiggflkWB-UA/zh-cn_image_0000002774833762.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=42CF27FD073486DBACA1D93F3672BCA06C9030E9D60991E357D23B1E9F7EE426 "点击放大")

