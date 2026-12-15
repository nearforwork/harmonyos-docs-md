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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/AhERFKisQcyXX9M0vPZNlw/zh-cn_image_0000002807303222.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AD8E4BB53E6020873D1DB798BF37526EA29A860A485B904F7D01C0371E0B1B2 "单击放大")
2. 在搜索栏搜索"fetch bundle resource from ascfDevServer failed, name"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/eSemQcIHQP-d8jAAoHC38A/zh-cn_image_0000002835422953.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7A591DCD46FF75D6BAEECA501639B15DD29C51BAD2158DD7D2DF12F74BA59EF "单击放大")

