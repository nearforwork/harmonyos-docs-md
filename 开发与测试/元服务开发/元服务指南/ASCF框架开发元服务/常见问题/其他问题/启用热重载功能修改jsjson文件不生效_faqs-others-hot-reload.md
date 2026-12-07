# 启用热重载功能修改js/json文件不生效

**问题现象：**

修改js/json文件出现热重载功能不生效，日志报错：

```text
BundleResourceLoader --> request -> fetch bundle resource from ascfDevServer failed, name: undefined, message: It is not allowed to access this domain
```

**可能原因：**

设备没有开启"开发中元服务豁免管控"选项。

**解决措施：**

在[开发者选项](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-developer-mode#section530763213432)中，开启"开发中元服务豁免管控"。

通过HiLog快速查看error日志方法：

1. 点击DevEco Studio底部的Log。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/HMMzqFsCS6WEfZA2yTq4JQ/zh-cn_image_0000002800717190.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=07C268F167E2A84EE3D1256495C8B54272FCB6C79B2E8A5C77D576920A81FDB9 "单击放大")
2. 在搜索栏搜索"fetch bundle resource from ascfDevServer failed, name"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/SyU6-llKRkac7n4lVlX5PA/zh-cn_image_0000002800557256.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=3319AB4A61AEE1620FB617DED2B795C29219B7018E9A35ACEA6567568EDFC8CC "单击放大")

