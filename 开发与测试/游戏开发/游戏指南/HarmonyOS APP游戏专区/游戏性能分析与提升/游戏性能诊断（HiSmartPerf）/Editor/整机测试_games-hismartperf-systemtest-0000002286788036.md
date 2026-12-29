# 整机测试

[RS树可视化展示](#section182307571364)、[多应用内存测试](#section11284462518)和[设备日志查看](#section51161733666)功能，可帮助您进一步进行整机测试，定位图形渲染、内存占用等问题。

## 可视化展示RS树

RS树可视化展示功能，可以帮助您直观地了解渲染树结构以及各节点属性，方便您进行问题定位与应用调试。

1. 在主界面左侧选择"整机测试 > RS树可视化展示"，进入RS树可视化展示页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/g5TQqVXNTaW-A5sVtIKE6g/zh-cn_image_0000002780675870.png?HW-CC-KV=V1&HW-CC-Date=20261229T054030Z&HW-CC-Expire=31536000000&HW-CC-Sign=62F1E8208893E19F471B640D6C3D33AC47E38E52A634F92EAD98E9D4A55383DD)

2. 根据可视化展示需要，执行对应操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/XTNh1da3S923kFjkIS9Nsw/zh-cn_image_0000002348294376.png?HW-CC-KV=V1&HW-CC-Date=20261229T054030Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FADF179C65816A97A4DE71ABEEF5293425C85C672ED48A786490FF6BA32003C)

## 采集多应用内存数据

1. 在设备中分别打开对应的应用，同时确保打开的多个应用可以在后台**稳定地运行** 。 说明
   >
   > 建议单次测试内存的手机应用不超过**5**个。
2. 打开性能调优工具，在主界面左侧菜单选择"整机测试 > 多应用内存测试"。
3. 在左侧框中填写手机中已打开的**应用包名** ，完成后点击中间的"开始测试"。测试过程中，您可以有针对性的操作应用的使用场景，例如常用功能模块，典型游戏场景。若想停止测试，点击中间的"停止测试"。 说明
   >
   > 建议内存测试时间不超过**30分钟**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/xf-kTunFT5W4YKcULWUoIg/zh-cn_image_0000002810115459.png?HW-CC-KV=V1&HW-CC-Date=20261229T054030Z&HW-CC-Expire=31536000000&HW-CC-Sign=13F67A9883C025769759C13730194DC7AA8C6587C708B41294173D9B17A629E4)
4. 停止测试后，您可在右侧框中查看应用内存的使用概况。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/YGsXjNODTr-yas4E_Fxc1w/zh-cn_image_0000002348294392.png?HW-CC-KV=V1&HW-CC-Date=20261229T054030Z&HW-CC-Expire=31536000000&HW-CC-Sign=191877C2C9D1F7D0BFD4DD9654543633A5E7646393ED40172EAD730A309D6CC8)

## 查看设备日志

您可以在HiSmartPerf-Editor工具中查看到已连接设备的日志信息，包含系统日志、Crash日志以及Anr信息。

1. 在主界面左侧选择"整机测试 > 设备日志"进入日志列表页面，点击右上角"获取最新日志"，获取设备最新日志数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/s0GP6Vx-Q46ecXzkw5xz7g/zh-cn_image_0000002780835836.png?HW-CC-KV=V1&HW-CC-Date=20261229T054030Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F7584A27ACF08F9103177CAC307F90F40518ED8021E9F0FA63BE4C19E3841D2)
2. 在左侧列表中，您可查看已获取的"系统日志"、"Crash日志"及"Anr信息"相关文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/BAiH_TJzSyeaWOBdTBS9Hw/zh-cn_image_0000002348294380.png?HW-CC-KV=V1&HW-CC-Date=20261229T054030Z&HW-CC-Expire=31536000000&HW-CC-Sign=20C129E9496D62A675D6FA55AA172E9A189A6D0F037C1EBBE0B13D6579050FDF)

