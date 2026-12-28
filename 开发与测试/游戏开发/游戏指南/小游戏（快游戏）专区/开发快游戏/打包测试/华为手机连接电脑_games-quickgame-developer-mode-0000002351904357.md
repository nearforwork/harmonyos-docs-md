# 华为手机连接电脑

1. 打开手机的"设置"应用，进入"关于手机"页面。
2. 快速、连续、多次点击"软件版本"，直到提示"您正处于开发者模式！"或"您已处于开发者模式，无需进行此操作"，表示您已进入当前手机的**开发者模式** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/YPRl195lRmqfnzvf9U5cVA/zh-cn_image_0000002399698997.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A614E112E2536CFC703162FE17FE40FBDA75A71D6CBAEA3F122C40818F03BB4)
3. 进入"设置"应用的"开发人员选项"页面后，打开"USB调试"、"连接USB时总是弹出提示"2个开关。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/MDIyKYWNTmSBXFfsnQvnuw/zh-cn_image_0000002366179214.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7DCFDA7FEA528ADF41D9A3CC8BEFA14554BC8E2A9B7A479D54B164A7D97675C)

4. 在底部弹出的"是否允许USB调试？"窗口上点击"确定"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/giu1HoteTt-3RzGoHBEqrg/zh-cn_image_0000002399818929.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=307030D465278E4F45B772831ED71855AF4700A159D870AE9DF1D530B842E63C)

5. 使用USB数据线连接手机与电脑，并在弹出的"USB连接方式"窗口上选择"传输文件"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/kY4xKPJQRCu6RNGPyahUNQ/zh-cn_image_0000002366339158.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CDCD444F58DD8F1EF935CE7A563C287FE43F83601B8BD35ADA2399E93AECA63)

6. 继续在"是否允许USB调试？"窗口上点击"确定"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/JUgZ0T-CRs-hYUDs-SF3xg/zh-cn_image_0000002399699081.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE6C8C1317B55838042FD583DF81E2C297FB58BB2694868227516BFF3C322897)

7. 在Windows命令行窗口输入命令，查看设备序列号。

   若设备的系统版本为HarmonyOS 5.0及以上，请使用以下命令：

   ```screen
   hdc list targets
   ```

   其他系统版本请使用以下命令：

   ```screen
   adb devices
   ```

   若打印出设备序列号，表示手机已成功连接电脑。

   ```screen
   List of devices attached
   MDX***58        device
   ```

