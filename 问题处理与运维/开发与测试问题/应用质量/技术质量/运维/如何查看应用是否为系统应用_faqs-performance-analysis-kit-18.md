# 如何查看应用是否为系统应用

1. 连接设备。
2. 执行以下命令打印日志（Bundle Name获取参考：[bundleManager.getBundleInfoForSelf](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-bundlemanager#bundlemanagergetbundleinfoforself)）：

   ```powershell
   hdc shell bm dump -n <Bundle Name>
   ```

3. 当isSystemApp字段返回值为true时，表示当前应用是系统应用。 返回的部分结果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/A_3EzelQSHaojl7d7CWZFw/zh-cn_image_0000002624476468.png?HW-CC-KV=V1&HW-CC-Date=20261224T071150Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D1CC32538E06F00C3596FF19DE4CABB22FCDE880B1BD134BED1C4E09E42E828 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/QQ7C_hwmR8SXyQ8T1U3iag/zh-cn_image_0000002654795827.png?HW-CC-KV=V1&HW-CC-Date=20261224T071150Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D717DE76E86DA7BDD895BBA424C584A06CE56EC5FC27BD24A2D692F765A71C2 "点击放大")

