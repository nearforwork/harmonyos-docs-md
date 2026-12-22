# 使用HWASan检测内存错误

HWASan（Hardware-Assisted Address Sanitizer）是一款类似于[ASan](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-asan)的内存错误检测工具。与ASan相比，HWASan使用的内存减少很多，因而更适合用于整个系统的清理。关于HWASan的检测原理请参考[HWASan检测原理](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-address-sanitizer-principle#hwasan检测原理)。

在适配过程中，若遇到应用崩溃等问题，可参考[适配常见问题](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-address-sanitizer-faq)。

## 约束与限制

* HWASan检测仅适用于AArch64架构的硬件。
* ASan、TSan、UBSan、HWASan不能同时开启，四个只能开启其中一个。

## 开启HWASan

### 方式一

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/9bKdrvOVScKirip9RGbXKg/zh-cn_image_0000002810327258.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=16D4C2D7D6839D6747E3A2B05617D3F59ACE31F137E2BABF512A2087DBB8EC26)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/T-th8v4jTR6Tw7LIvP3mbg/zh-cn_image_0000002838367193.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8F960475BE83497D1F87E485AEF238D8C3405FCB61CDC5C4D048521081FF775 "单击放大")按钮打开配置界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/XoyKsXcMSaKc1YgiQEACFA/zh-cn_image_0000002810167274.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=24006685E609B9D1EA850C9B70E9A449191F1BEC067EE90B6B24610422C22ACB)
2. 在配置界面点击**故障分析** ，勾选**硬件辅助地址检测** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/TL7Nnj_ySaGekbvdpOTAGQ/zh-cn_image_0000002810327260.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=A133E57786317904362B24DBA67554FD37D688E05C82D3075B26D794A2A94041)

### 方式二

1. 修改工程目录下的AppScope/app.json5文件，添加HWASan配置开关。

   ```json5
   "hwasanEnabled": true
   ```

2. 在需要开启HWASan的模块级build-profile.json5中，添加构建参数开启HWASan检测插桩。

   ```json5
   "buildOption": {
     "externalNativeOptions": {
       "arguments": ["-DOHOS_ENABLE_HWASAN=ON"]
     }
   }
   ```

## 使用HWASan

1. 运行或调试当前应用。
2. 当程序出现内存错误时，弹出HWASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。日志中各字段的说明请参考[HWASan日志规格](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/address-sanitizer-guidelines#hwasan日志规格)，异常检测类型请参考[HWASan异常检测类型](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-hwasan-detection#hwasan异常检测类型)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/jKjU2PsvSUqd-7QJKGDEcw/zh-cn_image_0000002810167276.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=60CE04CDB1A4F8D63E0C8E9CA191F493C69F4E755CC89655DFE99A20F650BEE1)

