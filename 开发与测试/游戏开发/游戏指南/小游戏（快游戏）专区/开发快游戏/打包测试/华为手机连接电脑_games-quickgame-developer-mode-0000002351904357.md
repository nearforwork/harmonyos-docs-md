# 华为手机连接电脑

1. 打开手机的"设置"应用，进入"关于手机"页面。
2. 快速、连续、多次点击"软件版本"，直到提示"您正处于开发者模式！"或"您已处于开发者模式，无需进行此操作"，表示您已进入当前手机的**开发者模式** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/YPRl195lRmqfnzvf9U5cVA/zh-cn_image_0000002399698997.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=C47E90B7FCD23434931CD692F763D7C679640608B5CCF8B35C53FDBCC704584B)
3. 进入"设置"应用的"开发人员选项"页面后，打开"USB调试"、"连接USB时总是弹出提示"2个开关。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/MDIyKYWNTmSBXFfsnQvnuw/zh-cn_image_0000002366179214.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=921C9412ACB182E803025E11365206A92C54583B2A5AB615FCC2FE80BC156024)

4. 在底部弹出的"是否允许USB调试？"窗口上点击"确定"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/giu1HoteTt-3RzGoHBEqrg/zh-cn_image_0000002399818929.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C04B899D5E5826E2AE68E2FAD98DF05CA79374FD7BF4F14357FE7C66EAC86E1)

5. 使用USB数据线连接手机与电脑，并在弹出的"USB连接方式"窗口上选择"传输文件"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/kY4xKPJQRCu6RNGPyahUNQ/zh-cn_image_0000002366339158.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=733C7F77D2CD71B89652F61A5A3D466A4337BD3A262A6CBFA481B3E603EAC920)

6. 继续在"是否允许USB调试？"窗口上点击"确定"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/JUgZ0T-CRs-hYUDs-SF3xg/zh-cn_image_0000002399699081.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=277D74C7855BF8F86F2226F20AE1365621FE5B7FF835033F50A1CE159CE4DDBA)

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

