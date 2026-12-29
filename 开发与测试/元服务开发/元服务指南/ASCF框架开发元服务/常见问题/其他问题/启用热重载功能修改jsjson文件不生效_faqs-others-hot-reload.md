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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/OSdNAvECTT2fWjvG2YLmPg/zh-cn_image_0000002839125605.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=89B7A6D5BE97A2E3A2284D68841CC6C6D63C8E2403356AE8891F1EEA18EFE7CD "单击放大")
2. 在搜索栏搜索"fetch bundle resource from ascfDevServer failed, name"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/_eAk2IRKS1iXis6ZUxp_vQ/zh-cn_image_0000002839205623.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F29267780C4CCEF0383D206960CA43E9579B3C79BD1865C27892ABA4AB81CD0 "单击放大")

