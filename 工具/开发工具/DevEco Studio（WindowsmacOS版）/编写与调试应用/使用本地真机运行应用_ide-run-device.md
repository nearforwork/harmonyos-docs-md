# 使用本地真机运行应用

在本地真机中运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。
> 说明
>
> Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 确保设备系统版本升级到[HarmonyOS NEXT Developer Beta1](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-500#section849861583816)或以上。
* 在真机设备上查看**设置 > 系统** 中开发者选项是否存在，如果不存在，可在**设置 > *具体的设备名称*** 中，连续七次单击**软件版本** ，直到提示"开启开发者选项"，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 在设备运行应用/元服务需要根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与PC端进行连接。
2. 在**设置 > 系统 > 开发者选项** 中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出"允许USB调试"的弹框，单击**允许**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/sHkwzrZ7TMybQtmjItZtOQ/zh-cn_image_0000002792864006.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6F23790338E0F3C575E660BEC54FA09B71C23DC91A39F944990E982EE2DDACA)

4. 在菜单栏中，单击**Run>Run '模块名称'** 或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/-CSDuFo-S9u8G-S3crgZfQ/zh-cn_image_0000002793023966.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A9BE94DFB2EC71365ABE749CA544645464707D8F3166C018023422C4672F715)，或使用默认快捷键**Shift+F10** （macOS为**Control+R**）运行应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/XQcmyrbGSEK_evV3G6EDvw/zh-cn_image_0000002821823917.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DE81428CD33184FEE82039E7B7F0A3ED2EB1C275679AF7D56630EE02FE2A8F0)

5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

### 使用设备连接助手排查问题

从DevEco Studio 5.1.1 Beta1版本开始，设备连接后，如果DevEco Studio无法识别到设备，显示**No Devices** 或**No Available Devices**，可使用设备连接助手来排查问题。

**DevEco Studio 6.1.1 Release及以上版本**

单击运行或调试按钮可直接打开设备连接助手，也可以单击设备下拉框，并单击**Troubleshoot Device Connections**打开该功能。

开发者可以查看到设备的状态，根据界面提示初步排查问题，也可以尝试单击**Restart hdc**重启hdc服务，重新识别设备。

如果重启后仍识别不到设备，请参考[真机设备识别常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/app-debugging-faq-0012)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/6VgKmVD-RP-w7zaS12TMWw/zh-cn_image_0000002793023970.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=439B739988A4DCB88EA91AFB58BC047B2B9186032F78D14EB7062594708D0C18)

**DevEco Studio 6.1.1 Release** **以下版本**

单击设备下拉框，并单击**Troubleshoot Device Connections** 打开该功能，分为三个步骤，每个步骤排查完后单击**Next**排查下一个。

1. **通过USB连接设备：** 根据界面提示，使用USB连接设备后，点击**Rescan Devices**按钮，扫描已连接的设备，确保扫描结果中包含待调试的设备。
2. **启用USB调试：**根据界面提示，确保设备系统版本正确，并且启用开发者选项和USB调试。
3. **重启hdc服务：** 如果DevEco Studio仍然无法识别设备，单击**Restart hdc Service** 按钮重启hdc服务，重启后hdc会重新识别设备。如果重启后仍识别不到设备，请参考[真机设备识别常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/app-debugging-faq-0012)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项** 中，打开**无线调试** 或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/-nu5AZT0RgGczUzvX636qQ/zh-cn_image_0000002821823915.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=398EF54182A52BC98198DE62ECF1C1EA1315F1F60A4171E4FA985F4F35D594C7 "点击放大")

3. 连接设备，有两种方式。

   * 通过DevEco Studio连接。
     * **6.1.1 Release及以上版本：** 单击菜单栏**Tools > IP Connection** ，或者在设备下拉列表单击**IP Connection** ，按照IP:port格式输入设备的IP地址和端口号，单击**Connect** 连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

       开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

       如需退出屏幕常亮，有以下方式：
       * 方式一：在IP Connection面板中单击**Disable Screen Always-On**。
       * 方式二：断开设备连接。

       退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Rr0PgVsySVG-ZWHjPV37Mw/zh-cn_image_0000002821743915.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D0EB855653709177CE76F22FA7369B3DC44A79D5CFAF7E00848FF613AAFEB24)
     * **6.1.1 Release以下版本：** 单击菜单栏**Tools > IP Connection** ，输入连接设备的IP地址和端口号，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/8nLNd7GzRQ2p4WbFjiThuQ/zh-cn_image_0000002821743911.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE968548C9432F6C8522351892DE4CD6D08BECD92AB955815A759B33D1BEB3B8)，连接正常后，设备状态为**online** 。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/_u4A_lNWQ1uky0hg4WIHsQ/zh-cn_image_0000002821823913.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=46E133B2A1CFCFC713ED5751C0A50DA792FAA6780764808FB631A1EBC6E01E8E)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```

4. 在菜单栏中，单击**Run>Run'模块名称'** 或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/gpBG6rXcQwOJrF8i4n_ILA/zh-cn_image_0000002821743913.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=773C26BB1AEA419310C31CF32410BCD9272D5F06AEF8E545662A6A0432CDF77D)，或使用默认快捷键**Shift+F10** （macOS为**Control+R**）运行应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/NOZ4WF2YQbaNZGeoqV2oDQ/zh-cn_image_0000002793023968.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=58F2A7646D2EC05C07256FD3CB69BF4DD01F2F8EF1613AFC4B4C257050FFA78E)

5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

### 使用Wearable设备运行Lite Wearable应用

从26.0.1版本开始，DevEco Studio支持将Lite Wearable应用推包到支持双模式（全能模式和省电模式，在**设置 > 双模式管理**中查看）的Wearable设备上运行，但不支持调试。

在Wearable设备上运行时，仅支持手动签名。在获取签名需要的调试Profile时，可通过命令hdc shell hidumper -s 4606 -a "-b hybrid mcuUdid"获取设备的UDID。

