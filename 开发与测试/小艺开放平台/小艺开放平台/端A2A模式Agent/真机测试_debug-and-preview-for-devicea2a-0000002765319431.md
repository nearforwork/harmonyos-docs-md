# 真机测试

完成配置后先点击页面右上角"保存"，"保存"只更新草稿，端Agent模式不支持云侧调试，要在手机上看到最新配置还需要发布真机测试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/E6RookeaSKegAt4sozHqIw/zh-cn_image_0000002803646689.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE61F55C12ED934AD1DB4F65FD096FA5C5A71CDD8108130212CD913011C81BC9 "点击放大")

**配置真机测试用户组**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/0bj1Nc3PTymXXo5T0k9xng/zh-cn_image_0000002774327264.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=081FBBADF8A07A7B0209737E97913A8B9D7DFF7B5D28F64C65A7FE3940AD3056 "点击放大")

**发起第一次对话**

在测试真机的小艺对话列表中找到刚发布的Agent，真机测试的Agent会带有"开发中"的标志。第一次可只验证一问一答，确保小艺和APP消息已经互通。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/GQFpPY1bQZ-qFj2mxL0AfQ/zh-cn_image_0000002803993581.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B317C84F527F81BC94A9DB076EC3CF7C55C0A7FCADE2B2DA987466A52BAA2F "点击放大")

**错误调试，如果对话中信息无响应，同时查看DevEco Studio HiLog**

手机端不显示详细接入错误，可能对话发出后无任何响应，因此对话失败时，请同时打开DevEco Studio Log/[HiLog](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/hilog)，选择测试真机和APP进程，并按接入层TAG过滤。

正常情况能够看到[onConnect](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-agent-agentextensionability#onconnect)、[onAuth](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-agent-agentextensionability#onauth)、[onData](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-agent-agentextensionability#ondata)和sendData success。出现onData说明消息已经进入APP；出现sendData success说明APP已经回包。

如对话正常，则会显示开发者预设的信息，如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/uuOuA3MyRwmiggflkWB-UA/zh-cn_image_0000002774833762.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=A91E047F504D50EF16BFDD7D1BF1FB32CAE6DF6C8A90D91E1DAAF790A6C44865 "点击放大")

