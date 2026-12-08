# 使用本地真机运行应用

鸿蒙电脑DevEco Studio允许开发者连接本地真机运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。
> 说明
>
> Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 在真机设备上查看**设置** **> 系统** 中**开发者选项** 是否存在，如果不存在，可在**设置 > *具体的设备名称*** 中，连续七次单击**软件** **版本** ，直到提示"开启开发者选项"，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 2in1设备需要确保关闭反向超级快充模式，在该模式下不支持通过USB调试设备。在2in1设备的通知中心查看提示并关闭。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/xnZhz43fTuGct59MwfuXwA/zh-cn_image_0000002827191067.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CA040192C2BAC4888FA6D59FA15F619F8CAD459163B36B601284511A792C593)
* 在设备运行应用/元服务需要根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-signing)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与2in1设备进行连接。
2. 在**设置 > 系统 > 开发者选项** 中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出"允许USB调试"的弹框，单击**允许** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/RW9Sz_FDSR-yuesYfjkZIA/zh-cn_image_0000002798751142.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=8862223DF57D6368E90E1D80D57132D8500F6341DF14A147DD14EFFA96388E08)
4. 在界面上方选择模块后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/UfC0j2M3Q4ahQ9qOkMudVA/zh-cn_image_0000002827031119.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C8DBCF5651344F5E348E73C8EA9AE69D0B33EA7C578109F1C484C53E3C83BE7)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/vE6DXfHlSj-JNy1WkL1O2w/zh-cn_image_0000002798751146.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=893B6C15DF9F962117495CE489F62344C27E629A6456F71429FEA53ED77B68EF)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

> 说明
>
> 如果DevEco Studio无法识别到已连接的设备，可参考[真机设备识别常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/app-debugging-faq-0012)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项** 中，打开**无线调试** 或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/a_3wdon1SsShjzx9okAwjQ/zh-cn_image_0000002798591222.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B6E8C8D04A83CAC5CC29D80572C885FB6DB3B7E3EF12BF28F94F41CD0069861 "单击放大")

3. 连接设备，有两种方式。

   * 通过DevEco Studio连接。 在设备下拉列表单击**无线连接** ，按照IP:port格式输入设备的IP地址和端口号，单击**连接**按钮连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

     开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

     如需退出屏幕常亮，有以下方式：
     * 方式一：在无线连接面板中单击**停止屏幕常亮**。
     * 方式二：断开设备连接。

     退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/fO-XA0BrSk63a7pMXA5IZg/zh-cn_image_0000002798751144.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB46BD641CF295ACE8918D7F53718A1E84EFB4B01F313F8122D3BDA210A05D08)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```

4. 在界面上方选择模块后，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/Iin1T8vzQpK3_Hua52WdYw/zh-cn_image_0000002827191069.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB62C9731920D3B784445A1F6AFFDB4A881551A1887A5D38C5F6EEA88BEFAA38)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/33QSrey3TaGsdy-lA4tS-g/zh-cn_image_0000002798751140.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BE2D986A8E0D0EF86060607A72CD542356DA4F41B6B6350D0C51A1146E44383)

5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

