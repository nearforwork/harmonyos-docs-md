# 方舟运行时检测

## 方舟多线程检测

在JS运行时环境中，多线程的安全问题是一个重要的考虑因素。由于JavaScript主线程是单线程的，在主线程中创建的JS对象（尤其是DOM相关对象）只能在主线程上进行操作。如果违反了这一规则，就会导致多线程安全问题。针对该场景，鸿蒙电脑DevEco Studio集成多线程检测能力，并通过FaultLog展示错误的堆栈详情及导致错误的代码行。关于多线程检测的原理请参考[原理介绍](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-ark-runtime-detection#原理介绍)。

开启多线程检测会有较大性能损耗，请开发者按需开启。

### 开启方舟多线程检测

可通过以下方式开启方舟多线程检测。

* **方式一**
  1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/vNKSkx55SZuVn1PSp-9sDw/zh-cn_image_0000002810167262.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=788C6B4D00C81022AE5DF4E4750B064B79FAFBEA655C297868762A0D59F0B5F1)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/1OiV0sMJTDSWZFrtr7GQ8Q/zh-cn_image_0000002838367183.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C56854B0E00F682E7232553F0AB6407CED0912686BF20DF18A0B2CE498570B6 "单击放大")按钮打开配置界面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/hnToQcltTn6dAMtliu5zow/zh-cn_image_0000002838367185.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A86A6A9F4B55759AFA338A4B7BE85D818636C3DAF0E05D8C495AA676933B11C)
  2. 在配置界面点击**故障分析** ，勾选**多线程检测** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/zqGT4dAMTzaA-Npn2Lj5Nw/zh-cn_image_0000002810327246.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE77ED2A25A6D8237787E6E4A9CC4F1B2593EC59F99A61580F8AADEE23F11102)


* **方式二**

  通过命令行开启。

  ```screen
  hdc shell aa start -a {abilityName} -b {bundleName} -R
  ```

### 使用方舟多线程检测

1. 运行或调试当前应用。
2. 当程序出现多线程安全问题时，会弹出Crash log信息，点击信息中的链接即可跳转至引起多线程安全问题的代码处。关于多线程安全问题的分析方法请参考[使用Node-API接口产生的异常日志/崩溃分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-crash)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/Z6rwRgISS16jxb7iCj1DHg/zh-cn_image_0000002838367181.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECB96CD7522115CB05FAA64890B961175D5DDE6FFBB7F801F1525EA0709A07B0)

## 方舟native模块加载异常信息增强

在进行ArkTS项目开发中可能存在需要加载native模块的场景，开启方舟native模块加载异常信息增强功能后，可以丰富ArkTS项目中因加载native模块导致的报错信息，以便更准确地进行native问题定位。

### 开启方舟native模块加载异常信息增强

可以通过以下两种方式开启方舟native模块加载异常信息增强。

* 方式一
  1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/jPIrN1rLS1aLqldq1D_kPg/zh-cn_image_0000002838447193.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=87FF6934C31B70F3959BF53046F608840D8E0ABC5EA13EE2977AF20262E52580)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/b13xyzIHTJ2_qZhUwLw2QQ/zh-cn_image_0000002838447191.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=09C7B000A8E91CA9EA604B14B7EAD19D50AC9A65C5678EEE6689737056DA4EB3 "单击放大")按钮打开配置界面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/bmsCoECiQQO38be6lrDSPQ/zh-cn_image_0000002810167266.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=85E0F09ED8718F27DFE77BD3350FD52414DB963D027F2755C0EAC276A3E0D0C8)
  2. 在配置界面点击**故障分析** ，勾选**增强错误信息** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/wMBHAI0XSwyH67XlrC5sIw/zh-cn_image_0000002810327250.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=40D851AD230D988A5977D58FF2D71DBB19F9D914A41D2B55AE5CB07B8C0DDA58)


* 方式二 通过命令行开启。

  ```screen
  hdc shell aa start {abilityName} {bundleName} -E
  ```

### 使用方舟native模块加载异常信息增强

1. 运行或调试当前应用。
2. 当程序出现因native模块加载导致的报错信息时，会显示更详细准确的错误信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/toNsarriRpuR6AqF8x3NXQ/zh-cn_image_0000002810327248.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD0E353D36A4D5F535099B6F1EDE8A456FDC94A1F5853C28120823619E1F99EE)

