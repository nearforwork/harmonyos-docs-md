# 截屏

在调试过程中，可以通过多种方式截取屏幕截图。

## 通过DevEco Studio截屏

1. 连接真机设备。
2. 点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/Dk9SeMVOQyu46xMiZwnmaA/zh-cn_image_0000002792000896.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A8A410F377D22BF8F5B88C8FCFF112BCBB9A6CCDBF47FA36F304C8F98205F61 "点击放大")图标打开日志面板，选择HiLog。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/IZ_aaIckSR2BpDnbMXq5yQ/zh-cn_image_0000002791840930.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=54D53154FFF2DD11791DB3FE613344EC5BDE78F6D8C0CD7BE0F69981D78DD1D5 "点击放大")，选择保存路径后即可截取屏幕截图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/KLNbu97QSIiVrKW_dGeGIg/zh-cn_image_0000002820720865.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=2123078B6F5F5606E0547F14D297073439A8E1BF2DB8915FEBE2F78F98927BFE)

## 通过命令行方式截屏

hdc是可以用于调试的命令行工具，通过该工具可以实现截屏功能。更多关于命令行工具hdc的说明请参见[hdc工具使用指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc)。

```bash
hdc shell snapshot_display -f /data/local/tmp/0.jpeg  // -f参数指定图片在设备上的存储路径，如不指定，会在命令执行完成后显示图片默认存储路径。
hdc file recv /data/local/tmp/0.jpeg  // 将图片从设备发送到本地目录，本示例将图片发送到当前执行hdc命令的目录。
```

