# 如何查看应用是否为系统应用

1. 连接设备。
2. 执行以下命令打印日志（Bundle Name获取参考：[bundleManager.getBundleInfoForSelf](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-bundlemanager#bundlemanagergetbundleinfoforself)）：

   ```powershell
   hdc shell bm dump -n <Bundle Name>
   ```

3. 当isSystemApp字段返回值为true时，表示当前应用是系统应用。 返回的部分结果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/A_3EzelQSHaojl7d7CWZFw/zh-cn_image_0000002624476468.png?HW-CC-KV=V1&HW-CC-Date=20261211T092734Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4E985B87BA486153BBDD84A9025411F523F77528E39FE3B19D92AFD07EE59E4 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/QQ7C_hwmR8SXyQ8T1U3iag/zh-cn_image_0000002654795827.png?HW-CC-KV=V1&HW-CC-Date=20261211T092734Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BFB0763A6FD0AF3E19F562C1CB0A8FC39A941CFEA855352CC074CE280CE7BEC "点击放大")

