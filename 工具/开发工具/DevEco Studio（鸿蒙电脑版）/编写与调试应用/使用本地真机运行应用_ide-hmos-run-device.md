# 使用本地真机运行应用

鸿蒙电脑DevEco Studio允许开发者连接本地真机运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。
> 说明
>
> Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 在真机设备上查看**设置** **> 系统** 中**开发者选项** 是否存在，如果不存在，可在**设置 > *具体的设备名称*** 中，连续七次单击**软件** **版本** ，直到提示"开启开发者选项"，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 2in1设备需要确保关闭反向超级快充模式，在该模式下不支持通过USB调试设备。在2in1设备的通知中心查看提示并关闭。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/r9gYVecoQz2PusW93Q7g_w/zh-cn_image_0000002820681163.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F35D1EAA6AA33132D13BF74619941FAC1D0025659C58750ACE7B7C6E92945CC)
* 在设备运行应用/元服务需要根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-signing)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与2in1设备进行连接。
2. 在**设置 > 系统 > 开发者选项** 中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出"允许USB调试"的弹框，单击**允许** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/2mYIpJD1TcOROIZqRxehTQ/zh-cn_image_0000002820681161.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=B722AA77F35EB51144EE17723CDD126E8DB1425DF3E0997913D71C6D73EE6BD1)
4. 在界面上方选择模块后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/9gZmUktsSi20Ve5dyLrh3Q/zh-cn_image_0000002791841226.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=02FF799517B49319864D63CA1607A89ACCEC1B3F16251A381716C42B954507FA)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/P5U3pIGESQGs9P-OPPmkqg/zh-cn_image_0000002820721161.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=418BA884689194EC60D5C555491AD4A47AF88CE3138BBC942CE63BB5D465CBD4)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

> 说明
>
> 如果DevEco Studio无法识别到已连接的设备，可参考[真机设备识别常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/app-debugging-faq-0012)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项** 中，打开**无线调试** 或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/D42cG1UbTVKIGCTrS687Gg/zh-cn_image_0000002791841228.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=78492201675770477A6B86D373BA7BC3349819649B3F41D7C52C7E6761380A44 "点击放大")

3. 连接设备，有两种方式。

   * 通过DevEco Studio连接。 在设备下拉列表单击**无线连接** ，按照IP:port格式输入设备的IP地址和端口号，单击**连接**按钮连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

     开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

     如需退出屏幕常亮，有以下方式：
     * 方式一：在无线连接面板中单击**停止屏幕常亮**。
     * 方式二：断开设备连接。

     退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/w1dv21RbSjOTwDapzuKIxQ/zh-cn_image_0000002792001202.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=19BD46C982FF2416D7E3DE5A8F41C065695FB74BB512E5912C56F78322D594F1)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```

4. 在界面上方选择模块后，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/6806FmnTSUC0qZyjGsgNoQ/zh-cn_image_0000002791841224.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=92B7020F4ACD2C878DB318F252788FB733F56748BBE4C8182CB56B7CC02DC62B)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/FNvtciZ3TgO8ry1ujSQb_A/zh-cn_image_0000002820681159.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=45EFF7886DA44917B0B42DE16D1F2BDC70959307050638080E84A308BC8E9DC7)

5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

