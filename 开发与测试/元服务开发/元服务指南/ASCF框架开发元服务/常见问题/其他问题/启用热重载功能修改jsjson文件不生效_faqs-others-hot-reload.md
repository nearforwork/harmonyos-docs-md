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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/v8bvQrpjQhmfRd-MxEgsow/zh-cn_image_0000002797159570.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=564F2C59896A59044B7EE30465E79349DFA9C2B19C7CFABC5D80306DE15C2E26 "点击放大")
2. 在搜索栏搜索"fetch bundle resource from ascfDevServer failed, name"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/DzzfAmpdSwi165VHhtdGwQ/zh-cn_image_0000002796999630.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBFF565DCAF662B83FAD31637F29CE5512322B9DFBAB6BD0D7BE3045AB2F7921 "点击放大")

