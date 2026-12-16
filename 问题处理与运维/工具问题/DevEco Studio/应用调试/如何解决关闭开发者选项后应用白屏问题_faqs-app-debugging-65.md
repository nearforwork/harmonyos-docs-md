# 如何解决关闭开发者选项后应用白屏问题

## 问题现象

手机升级系统后，原先安装在手机上的应用白屏/卡在启动页。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/u7DjzZjWQ0etO3v3ffjqFQ/zh-cn_image_0000002658928627.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=892101B6FA570DE35DB1D487593B9C99B83DD1CA4E608555F2DA3F0B36DE0F0A "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/jlZMrx4OSL6d90lt234Jag/zh-cn_image_0000002628409406.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E9C16143F6BC2F1B9DEE9403004685D3F5389744F77554AF9DA069F9FE66F18 "点击放大")

## 背景知识

[开发者选项](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-developer-mode)：HarmonyOS系统上的"设置"包含开发者选项的界面，用于辅助HarmonyOS应用程序开发、测试及优化，面向开发人员提供商业发行版之外的功能（如API能力），提供更多的调试选项及能力；开发者可在该界面中通过配置选项来分析和调试应用。

## 解决方案

* **方案一** ：开启开发者选项。

  定位问题时抓取日志，开启[开发者选项](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-developer-mode)后，应用正常打开，问题修复。原因是Debug证书编译打包的应用，仅适用于调试应用，需要真机开启开发者选项。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/H26__pZ_TIWrLGTHSSpN0A/zh-cn_image_0000002658808675.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDC034F2FB112BB0FF59B6D59E7FCF03FADC31B1CB511687C6FE503E81B81B19 "点击放大")
* **方案二** ：邀请测试。

  问题定位期间，推荐开发者使用[邀请测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-invite-test-0000002270829393)来测试应用效果，邀请测试需要上传Release模式编译的APP包。

## 常见FAQ

Q：升级到最新版本之后，使用有异常，比如：左右滑动屏幕时，屏幕上会出现闪烁的黑线。

A：可能存在缓存问题，建议尝试重启手机。

## 总结

1. 样机升级系统后，建议先开启开发者选项。
2. DevEco Studio识别不了样机，先检查开发者选项，再[排查HDC](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-performance-analysis-kit-32)。

