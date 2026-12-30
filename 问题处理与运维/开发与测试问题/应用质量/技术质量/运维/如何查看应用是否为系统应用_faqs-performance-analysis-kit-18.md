# 如何查看应用是否为系统应用

1. 连接设备。
2. 执行以下命令打印日志（Bundle Name获取参考：[bundleManager.getBundleInfoForSelf](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-bundlemanager#bundlemanagergetbundleinfoforself)）：

   ```powershell
   hdc shell bm dump -n <Bundle Name>
   ```

3. 当isSystemApp字段返回值为true时，表示当前应用是系统应用。 返回的部分结果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/A_3EzelQSHaojl7d7CWZFw/zh-cn_image_0000002624476468.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9070B1D5B4F7D2EE36C231B58518498BBA0DB87B86F454E82A782ACCEFE4AFCB "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/QQ7C_hwmR8SXyQ8T1U3iag/zh-cn_image_0000002654795827.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D06AD6F45E99F52B9CB9DE89F8B02DFA0F5BE8416AAFB2A387EC6FCB0E1742A "点击放大")

