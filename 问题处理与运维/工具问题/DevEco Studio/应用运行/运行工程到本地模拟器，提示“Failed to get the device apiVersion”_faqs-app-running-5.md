# 运行工程到本地模拟器，提示"Failed to get the device apiVersion"

**问题现象**

本地模拟器启动后，运行工程到模拟器，提示"Failed to get the device apiVersion"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/BwR9O1NtT32WIrTO4GL7iQ/zh-cn_image_0000002654798111.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=43FA989CCE406411A31628F262CA3AA96A26F077AAB61E56D5C9FFBC5B3F2112)

**解决措施**

可以通过以下方法重新运行工程：

* 在**Local Emulator**的设备列表窗口，点击"Wipe User Data"清除模拟器数据，然后重新启动模拟器并运行工程。
* 打开命令行工具，进入HarmonyOS SDK安装目录下的 `default/base/toolchains` 路径，执行以下命令重启 hdc server：

  ```powershell
  ./hdc kill -r
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/BLdV_VsDQ7exSsHT_e2pDA/zh-cn_image_0000002624638658.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=21012EBA7F65E05C5F57984895F9C7FD1C5D96E4A32C610A01E5FE49E820DA91)

