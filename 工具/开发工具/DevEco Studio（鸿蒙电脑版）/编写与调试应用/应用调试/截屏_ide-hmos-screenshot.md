# 截屏

在调试过程中，可以通过多种方式截取屏幕截图。

## 通过DevEco Studio截屏

1. 连接真机设备。
2. 点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/jnwuaoDFQBWzdbR7ja_POQ/zh-cn_image_0000002798591418.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=479C05AF7DBBBE2AEDD6409EB7F04F607B80ACB781449D0E3DC6E45112C6DA95 "单击放大")图标打开日志面板，选择HiLog。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/atUB7uPxSTmtBj6jDr7wZA/zh-cn_image_0000002827031311.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=82F3EBD976BDCBD8084A6798046E027B6840FADC9E1EB06A5E1DE2E63C3E138B "单击放大")，选择保存路径后即可截取屏幕截图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/-T_qoGcWSWmsGDbpPICVgA/zh-cn_image_0000002798751336.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A74DD46205BE67BA97E7E12D2CE3E48B466A73E1A04B9454D8B35B9EE8B1171)

## 通过命令行方式截屏

hdc是可以用于调试的命令行工具，通过该工具可以实现截屏功能。更多关于命令行工具hdc的说明请参见[hdc工具使用指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc)。

```bash
hdc shell snapshot_display -f /data/local/tmp/0.jpeg  // -f参数指定图片在设备上的存储路径，如不指定，会在命令执行完成后显示图片默认存储路径。
hdc file recv /data/local/tmp/0.jpeg  // 将图片从设备发送到本地目录，本示例将图片发送到当前执行hdc命令的目录。
```

