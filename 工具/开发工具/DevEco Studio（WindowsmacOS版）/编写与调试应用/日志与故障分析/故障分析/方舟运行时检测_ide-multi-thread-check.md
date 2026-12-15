# 方舟运行时检测

## 方舟多线程检测

在JS运行时环境中，多线程的安全问题是一个重要的考虑因素。由于JavaScript主线程是单线程的，在主线程中创建的JS对象（尤其是DOM相关对象）只能在主线程上进行操作。如果违反了这一规则，就会导致多线程安全问题。针对该场景，DevEco Studio集成多线程检测能力，并通过FaultLog展示错误的堆栈详情及导致错误的代码行。关于多线程检测的原理请参考[原理介绍](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-ark-runtime-detection#section18515155816101)。

开启多线程检测会有较大性能损耗，请开发者按需开启。

### 开启方舟多线程检测

可通过以下方式开启方舟多线程检测。

* **方式一**

  点击**Run > Edit Configurations >** **Diagnostics** ，勾选**Multi Thread Check**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/QyDtOmuYQCeWB7Sy8SuUPg/zh-cn_image_0000002821743875.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=77882D6C0FED614D716C947FAB9D86200921092D0977A0EEBE99480C0029454E)


* **方式二**

  通过命令行开启。

  ```bash
  hdc shell aa start -a {abilityName} -b {bundleName} -R
  ```

* **方式三**

  通过调用[setMultithreadingDetectionEnabled接口](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-util#setmultithreadingdetectionenabled23)开启。

### 使用方舟多线程检测

1. 运行或调试当前应用。
2. 当程序出现多线程安全问题时，会弹出Crash log信息，点击信息中的链接即可跳转至引起多线程安全问题的代码处。关于多线程安全问题的分析方法请参考[使用Node-API接口产生的异常日志/崩溃分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-crash)。

   如果是通过方式三调用setMultithreadingDetectionEnabled接口开启，发生多线程安全问题时，该接口支持应用崩溃和不崩溃两种场景。若设置为崩溃，则应用退出并生成cppcrash日志；若设置为不崩溃，应用不会退出，同时生成arktsenvsan日志，此时应用可通过[hiAppEvent订阅地址越界事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hiappevent-watcher-address-sanitizer-events-arkts)来感知多线程安全问题，并生成hilog日志。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/LS44AnSZRuaUpCyu1BSMUQ/zh-cn_image_0000002821823883.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=A756163157F7C994D693258C428BD429D157E2ECFF76B12711395EF72436148B)

## 方舟native模块加载异常信息增强

在进行ArkTS项目开发中可能存在需要加载native模块的场景，开启方舟native模块加载异常信息增强功能后，可以丰富ArkTS项目中因加载native模块导致的报错信息，以便更准确地进行native问题定位。

### 开启方舟native模块加载异常信息增强

可以通过以下两种方式开启方舟native模块加载异常信息增强。

* 方式一 点击**Run > Edit Configurations >** **Diagnostics** ，勾选**Enhanced Error Info**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/0-WS0JMWRxGD-84SI7B__Q/zh-cn_image_0000002821743873.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA492BC1D3EA74F567EC8D2DF386E795809801C81B7D3A45DF0DA6B713D6745F)


* 方式二 通过命令行开启。

  ```bash
  hdc shell aa start {abilityName} {bundleName} -E
  ```

### 使用方舟native模块加载异常信息增强

1. 运行或调试当前应用。
2. 当程序出现因native模块加载导致的报错信息时，会显示更详细准确的错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/LtgPeQ1BRl2fXKxS-bQqvQ/zh-cn_image_0000002792863970.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=830B687FCE5A17B9A69B22F24F6BADBE016AD6D8E6A063E31AA26A7CB6553BD9)

