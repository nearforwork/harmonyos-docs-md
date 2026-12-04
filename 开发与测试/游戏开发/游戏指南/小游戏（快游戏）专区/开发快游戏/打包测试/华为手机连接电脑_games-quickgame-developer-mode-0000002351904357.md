# 华为手机连接电脑

1. 打开手机的"设置"应用，进入"关于手机"页面。
2. 快速、连续、多次点击"软件版本"，直到提示"您正处于开发者模式！"或"您已处于开发者模式，无需进行此操作"，表示您已进入当前手机的**开发者模式** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/YPRl195lRmqfnzvf9U5cVA/zh-cn_image_0000002399698997.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=876F7F4C25AE3CED095F56BB8923283AC0DDFF722AAADCAFB0C457339163EDDE)
3. 进入"设置"应用的"开发人员选项"页面后，打开"USB调试"、"连接USB时总是弹出提示"2个开关。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/MDIyKYWNTmSBXFfsnQvnuw/zh-cn_image_0000002366179214.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED8FDD810E6666FD1E04EFCA6F5B56D4CB4D100CB35E179B8B6DDCCC61C914A0)

4. 在底部弹出的"是否允许USB调试？"窗口上点击"确定"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/giu1HoteTt-3RzGoHBEqrg/zh-cn_image_0000002399818929.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6FA70C1B1E6C1BB15B3491DB8556495AF36875927361E8EB8C5C52CE762E2FA)

5. 使用USB数据线连接手机与电脑，并在弹出的"USB连接方式"窗口上选择"传输文件"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/kY4xKPJQRCu6RNGPyahUNQ/zh-cn_image_0000002366339158.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=289B7F746143B938108595B908D64931DB1C9B4971AC5AA8E6F7C121B97CA4D8)

6. 继续在"是否允许USB调试？"窗口上点击"确定"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/JUgZ0T-CRs-hYUDs-SF3xg/zh-cn_image_0000002399699081.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7473A7D0F5114DF2333BEF5008412A91C762539E0D2BEB22EA93EEDA563835B)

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

