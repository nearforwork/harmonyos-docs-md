# 使用ASan检测内存错误

为追求C/C++的极致性能，编译器和OS运行框架不会对内存操作进行安全检测。针对该场景，鸿蒙电脑DevEco Studio集成ASan（Address-Sanitizer）为开发者提供面向C/C++的地址越界检测能力，并通过FaultLog展示错误的堆栈详情及导致错误的代码行。关于ASan的检测原理请参考[ASan检测原理](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-address-sanitizer-principle#section159561141247)。

## 使用约束

* 如果应用内的任一模块开启ASan，那么entry模块需同时开启ASan。如果entry模块未开启ASan，该应用在启动时将闪退，出现CPP Crash报错。
* ASan、TSan、UBSan、HWASan不能同时开启，只能开启其中一个。

## 开启ASan

可通过以下两种方式开启ASan。

### 方式一

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/cB8-37gxRam1cH_s-kN_Dw/zh-cn_image_0000002827191233.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=0386325E053C9EE717D455BDCFA3B2E6DA94B89A6C057AA6B9C42BB5135E9E6C)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/-tYv1_E1SxmUQMnfUPX5nA/zh-cn_image_0000002827031281.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0A27448D9349EF24FF46F44E37527338C6B367333165BB399E99A1597785BCC "单击放大")按钮打开配置界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/U1ZHFeTAS86sDCveK0Umdw/zh-cn_image_0000002827191237.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=54CA8C1BED84147E8029FF9BC545B44C153EB097424F28037EFEDF1C26BF1E63)
2. 在配置界面点击**故障分析** ，勾选**地址越界检测** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/Y-2M8JR9TBGuPMZFFLc49Q/zh-cn_image_0000002798751308.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C20C816FCE8CFF0853B0F692E857610175C4712EF0B564118F36367C747788A)
3. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为"-DOHOS_ENABLE_ASAN=ON"，表示以ASan模式编译so文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/Io5llaIHQNieUQjoMiRCUA/zh-cn_image_0000002798591388.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=32695A31E6859FB3BD20FD042297739A326B9E81299215310BEB19DF56A93F42)

### 方式二

1. 修改工程目录下AppScope/app.json5，添加ASan配置开关。

   ```screen
    "asanEnabled": true
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/QxrKQh7lT6Kb2_LwyxkdAg/zh-cn_image_0000002798751310.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C10018638BF7F05FA85AC81582E1300F4AA6DBCB1FC9AA943D87938E4D4E9A1)
2. 设置模块级构建ASan插桩。 在需要开启ASan的模块中，通过添加构建参数开启ASan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

   ```screen
   "arguments": "-DOHOS_ENABLE_ASAN=ON"
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/cW4Rent3RgmXNl4uNcd74g/zh-cn_image_0000002798591390.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FD75388DBA4313945E3C41557FEB2E5CEDD2D4447B60E1F19C1EA89DD38106F)
   > 说明
   >
   > 该参数未配置不会报错，但是除包含malloc和free函数等少数内存错误外，出现其他需要插桩检测的内存错误时，ASan无法检测到错误。

## 配置参数（可选）

ASAN_OPTIONS用于在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等。ASAN_OPTIONS支持在app.json5中配置，也支持在运行/调试配置中配置。app.json5的优先级更高，即两种方式都配置后，以app.json5中的配置为准。关于ASAN_OPTIONS的配置方式和常用参数请参考[配置参数](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-asan-detection#section1496994494018)。

## 使用ASan

1. 运行或调试当前应用。
2. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。日志中各字段的说明请参考[ASan日志规格](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/address-sanitizer-guidelines#asan日志规格)，异常检测类型请参考[ASan异常检测类型](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-asan-detection#section12508111110451)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/Hsc1fTvdQhuDMkwTx7yrEA/zh-cn_image_0000002827031283.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=3771F2FB31DFD1200653F37A1A3D041EF1FAC0D6F9684D016FFF1DF8858A21BF)

