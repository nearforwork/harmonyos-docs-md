# 使用ASan检测内存错误

为追求C/C++的极致性能，编译器和OS运行框架不会对内存操作进行安全检测。针对该场景，鸿蒙电脑DevEco Studio集成ASan（Address-Sanitizer）为开发者提供面向C/C++的地址越界检测能力，并通过FaultLog展示错误的堆栈详情及导致错误的代码行。关于ASan的检测原理请参考[ASan检测原理](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-address-sanitizer-principle#section159561141247)。

## 使用约束

* 如果应用内的任一模块开启ASan，那么entry模块需同时开启ASan。如果entry模块未开启ASan，该应用在启动时将闪退，出现CPP Crash报错。
* ASan、TSan、UBSan、HWASan不能同时开启，只能开启其中一个。

## 开启ASan

可通过以下两种方式开启ASan。

### 方式一

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/tdDybv-6R2WSBEgdothxUg/zh-cn_image_0000002791841154.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A4F8C9DA21719712AA4A7F6B4F7294694ADAE89BF0556CEE389198579C77626)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/KESXRQKCQ4-COLBdYXfsYw/zh-cn_image_0000002792001130.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=D610AB854FD1C66063F820C96FAAD85D7233E6386FD25BC97FB8213A2BD1E3A0 "点击放大")按钮打开配置界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/XKi_2aqvQA6aL3CQQpDOKg/zh-cn_image_0000002820721095.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A23154C88654F79866D86CF49F760CE5B1466C27EB41023B5F5E7E334EAC6EB)
2. 在配置界面点击**故障分析** ，勾选**地址越界检测** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/asSD8ZD_R0-MlXWI6VaM8Q/zh-cn_image_0000002820721097.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=280968D0ED8FCAB80BF0D8BAAC4699EBBD6F72657A4D54D2FAE17A5D5881F41B)
3. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为"-DOHOS_ENABLE_ASAN=ON"，表示以ASan模式编译so文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/yFCqMWntQi2Xc5WxOr_Vdw/zh-cn_image_0000002820681089.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=549BB73627598379D3BCAF0FF7104C4041DEB03E03DF65496B45ED46BE8C6472)

### 方式二

1. 修改工程目录下AppScope/app.json5，添加ASan配置开关。

   ```screen
    "asanEnabled": true
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/GDtD6dtDSOi_Yd0ZBxsOdw/zh-cn_image_0000002791841156.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A7DD1E04E5FDD728BE7D9F57E05F839C5A3F0319B801619CA396F77BC3C8250)
2. 设置模块级构建ASan插桩。 在需要开启ASan的模块中，通过添加构建参数开启ASan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

   ```screen
   "arguments": "-DOHOS_ENABLE_ASAN=ON"
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/ESYfMC_QQ0aQsZNHAQ1okQ/zh-cn_image_0000002820681091.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFF8C76C1B6E23CDAC5F550BF6FAF1151B3557B1DFB5AB26AA0F94D9128C7438)
   > 说明
   >
   > 该参数未配置不会报错，但是除包含malloc和free函数等少数内存错误外，出现其他需要插桩检测的内存错误时，ASan无法检测到错误。

## 配置参数（可选）

ASAN_OPTIONS用于在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等。ASAN_OPTIONS支持在app.json5中配置，也支持在运行/调试配置中配置。app.json5的优先级更高，即两种方式都配置后，以app.json5中的配置为准。关于ASAN_OPTIONS的配置方式和常用参数请参考[配置参数](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-asan-detection#section1496994494018)。

## 使用ASan

1. 运行或调试当前应用。
2. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。日志中各字段的说明请参考[ASan日志规格](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/address-sanitizer-guidelines#asan日志规格)，异常检测类型请参考[ASan异常检测类型](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-asan-detection#section12508111110451)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/qmc9W4lWTwWGoWlOMXumlA/zh-cn_image_0000002792001128.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE17680420EAE66B4DE1F5DA5A6AAD18924C247DF11FE2999AABCF69962580FB)

