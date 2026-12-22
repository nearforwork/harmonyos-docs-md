# 使用UBSan检测未定义行为

代码中出现未定义行为，最初可能不会产生任何问题，但是随着代码的复杂度提高，未定义行为可能造成程序崩溃或发生错误，检测出根源会变得更加困难。UBSan（Undefined Behavior Sanitizer）可以检测代码中出现的未定义行为，帮助用户清除未定义行为引起的运行时错误。

常见的未定义行为有：

* 除数为零。
* 使用未对齐的指针，或未对齐的引用。
* 浮点数转换导致的溢出。
* 访问空指针。

## 约束与限制

ASan、TSan、UBSan、HWASan不能同时开启，四个只能开启其中一个。

## 开启UBSan

可通过以下两种方式开启UBSan。

### 方式一

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/J_xid0GGSoGHtfrQvE_G_w/zh-cn_image_0000002810167132.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA15D40C4076269CDA983B19EBC79CE30B095F2B73B84842BDEE62645CF5D5AC)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/7_bn_WwlR_6NFncplW2uig/zh-cn_image_0000002810327112.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6D04253076EE0CB07A07A72C1A791ADE7345AA78E78B139A9EFA1F70C8A1293 "单击放大")按钮打开配置界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/e5lSc2yaTuyOvNbo_UXLrg/zh-cn_image_0000002810167130.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=59AD11518E06D6F845AF66D5ADD589DDA024963FA27DAFDE684DABC77FF239C8)
2. 在配置界面点击**故障分析** ，勾选**未定义行为检测** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/f9Jf69_cQYO3v_QImCw0fQ/zh-cn_image_0000002810327116.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=9634027219BC7846EECF26B1C942FE5C8CC213EAD57760EDAAD09CB4768E6D11)

### 方式二

1. 修改工程目录下的AppScope/app.json5文件，添加UBSan配置开关。

   ```screen
    "ubsanEnabled": true
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/qLxTDAYPST2KxwLB5WcsAw/zh-cn_image_0000002838367049.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=C866C601516AA44E484AAC2910D53971BC738265BFD5B4394A540457DF44C9F5)
2. 在需要开启UBSan的模块中，通过添加构建参数开启UBSan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

   ```screen
   "arguments": "-DOHOS_ENABLE_UBSAN=ON"
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/CY3PSoNzSQG_6NKr29OQ-Q/zh-cn_image_0000002810327114.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE676DA50E678D559DFED2317A4E76439AD41EF1844EF28059C60E6C7D96B60D)

## 使用UBSan

1. 运行或调试当前应用。
2. 当检测出未定义行为时，弹出UBSan log信息，点击信息中的链接即可跳转到未定义行为的代码处。日志中的异常检测类型请参考[UBSan异常检测类型](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-ubsan-detection#ubsan异常检测类型)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/bX0-0Z7hQDy8luFB68ALPw/zh-cn_image_0000002810167128.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=76660F67771668897AA16C4BBAE1971BED0BADD52E7167B68CCED2FFC36BD633)

