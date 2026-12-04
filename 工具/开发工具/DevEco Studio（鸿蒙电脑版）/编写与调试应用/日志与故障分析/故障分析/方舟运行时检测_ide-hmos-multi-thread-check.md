# 方舟运行时检测

## 方舟多线程检测

在JS运行时环境中，多线程的安全问题是一个重要的考虑因素。由于JavaScript主线程是单线程的，在主线程中创建的JS对象（尤其是DOM相关对象）只能在主线程上进行操作。如果违反了这一规则，就会导致多线程安全问题。针对该场景，鸿蒙电脑DevEco Studio集成多线程检测能力，并通过FaultLog展示错误的堆栈详情及导致错误的代码行。关于多线程检测的原理请参考[原理介绍](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-ark-runtime-detection#section18515155816101)。

开启多线程检测会有较大性能损耗，请开发者按需开启。

### 开启方舟多线程检测

可通过以下方式开启方舟多线程检测。

* **方式一**
  1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/tpfMsY41SJykZ0gjoHNojg/zh-cn_image_0000002791840922.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B702231DCED521828C2FD4D70C38F87F4197C82F63D2EC0F9332C1420956F34)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/cyjotwjTTYyLauPu4wM2vQ/zh-cn_image_0000002820680847.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=33075F2BD46EAC64B0941A7185739EF17E2A9035FEC8015BBA3A5445DF4A9E37 "点击放大")按钮打开配置界面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/PyVml-O3TBOxVpd34H8MPA/zh-cn_image_0000002820680855.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD3DEE666CB0F992BCA51D25C7DAD654EAAA3B674B2AE86188C99BA3EA7E9AEE)
  2. 在配置界面点击**故障分析** ，勾选**多线程检测** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/1_L50POGTdCb1lmHDcp1bQ/zh-cn_image_0000002792000890.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ACA1E87AE3DFBC2BCF334BE51442F6E55754A86D1E370EA483429CB145C7F61)


* **方式二**

  通过命令行开启。

  ```screen
  hdc shell aa start -a {abilityName} -b {bundleName} -R
  ```

### 使用方舟多线程检测

1. 运行或调试当前应用。
2. 当程序出现多线程安全问题时，会弹出Crash log信息，点击信息中的链接即可跳转至引起多线程安全问题的代码处。关于多线程安全问题的分析方法请参考[使用Node-API接口产生的异常日志/崩溃分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-crash)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/x2yn4nmMRIGBLKi_qg7vpg/zh-cn_image_0000002820720857.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=AED6B9A47D334A68E6C8DC014AFF4F9D01F1539757E592886C87DA49B89D5DBE)

## 方舟native模块加载异常信息增强

在进行ArkTS项目开发中可能存在需要加载native模块的场景，开启方舟native模块加载异常信息增强功能后，可以丰富ArkTS项目中因加载native模块导致的报错信息，以便更准确地进行native问题定位。

### 开启方舟native模块加载异常信息增强

可以通过以下两种方式开启方舟native模块加载异常信息增强。

* 方式一
  1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/jvS_Vj7jTFa6o9o8ElMQaw/zh-cn_image_0000002820720855.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=1425AF16D79242709BCFF568AF108A85122393EF310F5C08D3A105A1F2BAFB28)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/msYLbHOoR6STm2WKD9Xe4g/zh-cn_image_0000002792000884.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=88E505863419F3E22F2DFA9FF38BD10A856B9B7CD9B6DDD3B27F5D0346100CDD "点击放大")按钮打开配置界面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/9lFFKGRrRCmxx3tMQdsYPQ/zh-cn_image_0000002792000888.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAA84E8117B52343BB3BFA25A97ED78E1C535EB671AF685257AD446EB8BED74F)
  2. 在配置界面点击**故障分析** ，勾选**增强错误信息** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/BzNnFdjXQA2AaKnTmKkx0w/zh-cn_image_0000002820720859.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C92DFA3C9E8C3999CF39827A74E30273C063262932934A83DA4CE29D6A9A98E)


* 方式二 通过命令行开启。

  ```screen
  hdc shell aa start {abilityName} {bundleName} -E
  ```

### 使用方舟native模块加载异常信息增强

1. 运行或调试当前应用。
2. 当程序出现因native模块加载导致的报错信息时，会显示更详细准确的错误信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/HyIVtZqZTteICmFkcJ9Ayw/zh-cn_image_0000002792000894.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEAC0BCE5D24F9F9049F576A44AD53CB99C03E59C5C1E5E4A925193250559E52)

