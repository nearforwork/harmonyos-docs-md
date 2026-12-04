# 运行工程到本地模拟器，提示"Failed to get the device apiVersion"

**问题现象**

本地模拟器启动后，运行工程到模拟器，提示"Failed to get the device apiVersion"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/BwR9O1NtT32WIrTO4GL7iQ/zh-cn_image_0000002654798111.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=57947FE77C4E968C44A4E8850903A24CA912B47111DEACF51E5D405EFE91ECC3)

**解决措施**

可以通过以下方法重新运行工程：

* 在**Local Emulator**的设备列表窗口，点击"Wipe User Data"清除模拟器数据，然后重新启动模拟器并运行工程。
* 打开命令行工具，进入HarmonyOS SDK安装目录下的 `default/base/toolchains` 路径，执行以下命令重启 hdc server：

  ```powershell
  ./hdc kill -r
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/BLdV_VsDQ7exSsHT_e2pDA/zh-cn_image_0000002624638658.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DB3EDCBE388C6D79E04F745DCEEA572297C74FDE2344DB77368E525B841AFAD)

