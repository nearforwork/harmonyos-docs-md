# 使用本地真机运行应用

鸿蒙电脑DevEco Studio允许开发者连接本地真机运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。
> 说明
>
> Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 在真机设备上查看**设置** **> 系统** 中**开发者选项** 是否存在，如果不存在，可在**设置 > *具体的设备名称*** 中，连续七次单击**软件** **版本** ，直到提示"开启开发者选项"，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 2in1设备需要确保关闭反向超级快充模式，在该模式下不支持通过USB调试设备。在2in1设备的通知中心查看提示并关闭。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/wbs9MrO9T4WNHMxYEMmBMw/zh-cn_image_0000002827191067.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=54AF52F79101C9F723A2345DD1BA24D6225288A9C2C71935BB937361DB47133D)
* 在设备运行应用/元服务需要根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-signing)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与2in1设备进行连接。
2. 在**设置 > 系统 > 开发者选项** 中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出"允许USB调试"的弹框，单击**允许** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/bCxmr0ykQz6Xg1pigEpfkw/zh-cn_image_0000002798751142.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=E88E2BBFDF5F82D49CA235614BDAE06F713A0DC65FCF52A20023C0E50790CF91)
4. 在界面上方选择模块后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/sMkJsMcoRleeCLvnZjdoaQ/zh-cn_image_0000002827031119.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1B6EA7A9C6853B6B302F2C44B3918939B36CB655B6A8EABD87D68B1B67E74C4)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/kRKud1LdSnKi55fJeV9OOQ/zh-cn_image_0000002798751146.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B071B1329366F1F1744B7ABE2ADAAE3BCC3B953695A3370ED8186F47D095CCD)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

> 说明
>
> 如果DevEco Studio无法识别到已连接的设备，可参考[真机设备识别常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/app-debugging-faq-0012)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项** 中，打开**无线调试** 或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/xGpoenoYQp6K4iFWLYCZyw/zh-cn_image_0000002798591222.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C46F566560B7D74BDA456B0D1B00009979E37D82A57D5D4D70A08D5A0909717 "单击放大")

3. 连接设备，有两种方式。

   * 通过DevEco Studio连接。 在设备下拉列表单击**无线连接** ，按照IP:port格式输入设备的IP地址和端口号，单击**连接**按钮连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

     开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

     如需退出屏幕常亮，有以下方式：
     * 方式一：在无线连接面板中单击**停止屏幕常亮**。
     * 方式二：断开设备连接。

     退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/RT-IapldTN2j7NEIueRkpw/zh-cn_image_0000002798751144.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=008676054A8CD4F67B983628817AE517282A5A5939821D304B19C3EFC9412D56)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```

4. 在界面上方选择模块后，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/DM_k0Tu0SkujKX-k1qxqaw/zh-cn_image_0000002827191069.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A0FD4856F8D3858E77F198090A31054D58BB6CA470387C8ED8EAD4412B7D74A)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/PH6EWbIbSYO_uGU5cm1d-w/zh-cn_image_0000002798751140.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=55052105E5500532CFBC7254BF5D9E3F346E63E95A75A5739A2E3A719D321229)

5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

