# 使用本地真机运行应用

鸿蒙电脑DevEco Studio允许开发者连接本地真机运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。
> 说明
>
> Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 在真机设备上查看**设置** **> 系统** 中**开发者选项** 是否存在，如果不存在，可在**设置 > *具体的设备名称*** 中，连续七次单击**软件** **版本** ，直到提示"开启开发者选项"，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 2in1设备需要确保关闭反向超级快充模式，在该模式下不支持通过USB调试设备。在2in1设备的通知中心查看提示并关闭。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/7amuh2U7SD20nTTeKSIzIg/zh-cn_image_0000002838366973.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FDEAB4F21EA5A15B59E2BA928A801C6F09682E9908C6739B0989C98B6DF5A12)
* 在设备运行应用/元服务需要根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-signing)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与2in1设备进行连接。
2. 在**设置 > 系统 > 开发者选项** 中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出"允许USB调试"的弹框，单击**允许** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/S5E0dIukSGSrfk7VVIQkhQ/zh-cn_image_0000002810167052.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BED04B195A00D748D485EAFAF2A92878248A2862D62000622AD4779CA6F36E32)
4. 在界面上方选择模块后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/9xYfifRHQHmAN3CjIL0RZg/zh-cn_image_0000002810327042.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=47777C453C1F891F5713CA45FD78027465C5AE97BD6BD3210250D1DA96B6A499)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/5XFfvqJ0QAyGzFGpURMlpg/zh-cn_image_0000002838366975.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9238ED7BF092E7279C9731B52D9337F19B16D9458423DA4997A95B2AEE5BDE0C)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

> 说明
>
> 如果DevEco Studio无法识别到已连接的设备，可参考[真机设备识别常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/app-debugging-faq-0012)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项** 中，打开**无线调试** 或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/0NNpQoTOTmSAqmLtZWiFmw/zh-cn_image_0000002838366971.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=898CD0854D1DCCEF2AFE1A083196472BA1D25D5AD4A02AC47E4D27F814D61F36 "单击放大")

3. 连接设备，有两种方式。

   * 通过DevEco Studio连接。 在设备下拉列表单击**无线连接** ，按照IP:port格式输入设备的IP地址和端口号，单击**连接**按钮连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

     开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

     如需退出屏幕常亮，有以下方式：
     * 方式一：在无线连接面板中单击**停止屏幕常亮**。
     * 方式二：断开设备连接。

     退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/kwamsKgXR9WL0EqIyrbudQ/zh-cn_image_0000002810167056.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2113BDE3D9A328A99EE34B688BBDAC9628EEE373CECEE72DCE4A035D67FFFF8E)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```

4. 在界面上方选择模块后，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/DspzCs59SjucGhakaF4sXg/zh-cn_image_0000002810327040.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6584CBAF6F342308DC3C390FC208F71DCC979307B527333047D8CAFCCF85DC9)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/fTj7kCXcRRmBZyZfwsLaTQ/zh-cn_image_0000002838446985.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=097F1C10C569793A3ECE607DB1691253812E738932CDD28767990C857BC57A11)

5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

