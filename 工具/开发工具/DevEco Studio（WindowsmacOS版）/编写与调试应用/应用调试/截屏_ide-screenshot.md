# 截屏

在调试过程中，可以通过多种方式截取屏幕截图。

## 通过DevEco Studio截屏

1. 连接真机设备或模拟器。
2. 在DevEco Studio底部切换到**Log**页签。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/9w__z8wjQd-OEVpgKBaLNA/zh-cn_image_0000002793023534.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A48426D0D88767156BBD2B9F525F0F560873EBE27AF15FB3D9D4CA03CD6ECD9)，即可截取屏幕截图。

   截图的图片将直接显示在DevEco Studio中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/hXNApRnHTeWPEiY1lqlCCQ/zh-cn_image_0000002821823475.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA5094C075E48609EF78328C49CD614230DC614946A068A96F03A4FEB7E49CCC)

4. （可选）在图片显示区域右击，选择**Copy Path/Reference...**可以查看截屏的本地存储路径或者在菜单栏下方查看本地存储路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/BG-RBh5rT9uoDV2ubuWdbw/zh-cn_image_0000002792863566.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3F744AE71B0BB6E5FC571286B008946BDCA7E143710C7374E149A332FC82B4E)

## 通过命令行方式截屏

hdc是可以用于调试的命令行工具，通过该工具可以实现截屏功能。更多关于命令行工具hdc的说明请参见[hdc工具使用指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc)。

```bash
hdc shell snapshot_display -f /data/local/tmp/0.jpeg  // -f参数指定图片在设备上的存储路径，如不指定，会在命令执行完成后显示图片默认存储路径。
hdc file recv /data/local/tmp/0.jpeg  // 将图片从设备发送到本地目录，本示例将图片发送到当前执行hdc命令的目录。
```

