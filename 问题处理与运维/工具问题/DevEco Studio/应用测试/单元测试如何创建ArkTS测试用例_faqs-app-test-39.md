# 单元测试如何创建ArkTS测试用例

## 问题现象

在代码内部使用Show Context Actions创建单元测试用例时，提示No context actions available at this location。

## 背景知识

* [Instrument Test](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-instrument-test)的测试用例存放在ohosTest测试目录下，需要运行在设备或模拟器上。
* [Local Test](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-local-test)的测试用例存放在test测试目录下，不需要运行在设备或模拟器上。

## 问题定位

* 如果创建的是Instrument Test用例：
  1. 排查工程中是否存在"src/ohosTest"路径；

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/ho4RjWKWR06Lpd1gFcP6dg/zh-cn_image_0000002628569540.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DBE3C205489058E0C9520DE162EBFE02FD25AC94CB38445E91B5BBD774B11AD "点击放大")
  2. 点击Settings->Editor->Intentions->JavaScript，查看是否勾选"Create Instrument Test"； ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/Ljrs8t9ZRiq9Rlhug9d5YA/zh-cn_image_0000002658928865.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=753409A61FA916197E5FA2403D4FA335AD5369BF6D6042A00EC8608A1BEE6296 "点击放大")

* 如果创建的是Local Test用例：
  1. 排查是否存在[代码测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-test)中Local Test的相关约束与限制；
  2. 排查工程中是否存在"src/test"路径；

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/BZCWF70ES2ihUSDDn9ad-A/zh-cn_image_0000002628409650.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=84C4734F8D8DE202BE758FC4291B08ACE10FBE7284808E3BEDF160E4E3BC8642 "点击放大")
  3. 点击Settings->Editor->Intentions->JavaScript，查看是否勾选"Create Local Test"； ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/n17cMpYjRje_-pYXab-PCA/zh-cn_image_0000002658808911.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD3F46BDA1E6C6382DDC8435A6A4B726E2F7842BFCE009E7200C54AF158B04DB "点击放大")

## 分析结论

IDE中未设置允许创建"Create Instrument Test"或"Create Local Test"。

## 修改建议

打开IDE，点击Settings->Editor->Intentions->JavaScript，勾选"Create Instrument Test"和"Create Local Test"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/_X_cSnH9RAuWIOGKrcRLvA/zh-cn_image_0000002628569542.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA9E1128CBDB00AA30EE32E2EBDE6F7C79304D90F56F879A5C7BB7BBF2E5E848 "点击放大")

## 总结

在创建Local Test用例时需要关注约束与限制；IDE中需要设置允许创建"Create Instrument Test"或"Create Local Test"。

