# 整机测试

[RS树可视化展示](#section182307571364)、[多应用内存测试](#section11284462518)和[设备日志查看](#section51161733666)功能，可帮助您进一步进行整机测试，定位图形渲染、内存占用等问题。

## 可视化展示RS树

RS树可视化展示功能，可以帮助您直观地了解渲染树结构以及各节点属性，方便您进行问题定位与应用调试。

1. 在主界面左侧选择"整机测试 > RS树可视化展示"，进入RS树可视化展示页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/g5TQqVXNTaW-A5sVtIKE6g/zh-cn_image_0000002780675870.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=801E2A49EEA0B25687A3037330A418448C4099298C79EA361490FA327F8B493D)

2. 根据可视化展示需要，执行对应操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/XTNh1da3S923kFjkIS9Nsw/zh-cn_image_0000002348294376.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=40FB55E6C77EF6910ECEFD75058AA78C3248F10DF5A8258BA6040383AD177384)

## 采集多应用内存数据

1. 在设备中分别打开对应的应用，同时确保打开的多个应用可以在后台**稳定地运行** 。 说明
   >
   > 建议单次测试内存的手机应用不超过**5**个。
2. 打开性能调优工具，在主界面左侧菜单选择"整机测试 > 多应用内存测试"。
3. 在左侧框中填写手机中已打开的**应用包名** ，完成后点击中间的"开始测试"。测试过程中，您可以有针对性的操作应用的使用场景，例如常用功能模块，典型游戏场景。若想停止测试，点击中间的"停止测试"。 说明
   >
   > 建议内存测试时间不超过**30分钟**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/xf-kTunFT5W4YKcULWUoIg/zh-cn_image_0000002810115459.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BCCCCD1F05B163FD2A49392E675022569064E1C0B487DAC910AA6AA5C2ABB7C)
4. 停止测试后，您可在右侧框中查看应用内存的使用概况。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/YGsXjNODTr-yas4E_Fxc1w/zh-cn_image_0000002348294392.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4C278D654C5B8C3EF91F39CB5B982DF75842A90103BED1552D2D7A9A5936A8E)

## 查看设备日志

您可以在HiSmartPerf-Editor工具中查看到已连接设备的日志信息，包含系统日志、Crash日志以及Anr信息。

1. 在主界面左侧选择"整机测试 > 设备日志"进入日志列表页面，点击右上角"获取最新日志"，获取设备最新日志数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/s0GP6Vx-Q46ecXzkw5xz7g/zh-cn_image_0000002780835836.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FE0E97EAE6347B6E2EC88A33DA095E34BDCD35621F56A1C7134C5E7051AC4AA)
2. 在左侧列表中，您可查看已获取的"系统日志"、"Crash日志"及"Anr信息"相关文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/BAiH_TJzSyeaWOBdTBS9Hw/zh-cn_image_0000002348294380.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B52B48038E6DB1DFCC21DE0F15A118B3521840F38E6A4FFBD139B0665EE119FC)

