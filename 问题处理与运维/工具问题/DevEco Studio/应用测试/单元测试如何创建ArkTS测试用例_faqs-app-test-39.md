# 单元测试如何创建ArkTS测试用例

## 问题现象

在代码内部使用Show Context Actions创建单元测试用例时，提示No context actions available at this location。

## 背景知识

* [Instrument Test](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-instrument-test)的测试用例存放在ohosTest测试目录下，需要运行在设备或模拟器上。
* [Local Test](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-local-test)的测试用例存放在test测试目录下，不需要运行在设备或模拟器上。

## 问题定位

* 如果创建的是Instrument Test用例：
  1. 排查工程中是否存在"src/ohosTest"路径；

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/ho4RjWKWR06Lpd1gFcP6dg/zh-cn_image_0000002628569540.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=65DA2BDC43375190148ACA060E534F423FE26D8A6003142D2E5FE19DCFEB9709 "点击放大")
  2. 点击Settings->Editor->Intentions->JavaScript，查看是否勾选"Create Instrument Test"； ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/Ljrs8t9ZRiq9Rlhug9d5YA/zh-cn_image_0000002658928865.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A49665AB6AC1BE3BF60AACC44AAFFD37342C00792D430CCB3CCEBE9F457A12A "点击放大")

* 如果创建的是Local Test用例：
  1. 排查是否存在[代码测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-test)中Local Test的相关约束与限制；
  2. 排查工程中是否存在"src/test"路径；

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/BZCWF70ES2ihUSDDn9ad-A/zh-cn_image_0000002628409650.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=13F656A36BE529991B341AA3634A076307CBA9F4517AB77A53FB0F4E5FD0AD66 "点击放大")
  3. 点击Settings->Editor->Intentions->JavaScript，查看是否勾选"Create Local Test"； ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/n17cMpYjRje_-pYXab-PCA/zh-cn_image_0000002658808911.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=6786AB1FE87E688162757D516AA5FA81A679819E7E5623DAE49DB70D37BAA0F2 "点击放大")

## 分析结论

IDE中未设置允许创建"Create Instrument Test"或"Create Local Test"。

## 修改建议

打开IDE，点击Settings->Editor->Intentions->JavaScript，勾选"Create Instrument Test"和"Create Local Test"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/_X_cSnH9RAuWIOGKrcRLvA/zh-cn_image_0000002628569542.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=70DCA2548C5373E2CAE2F96BB863DC18FE2CEA8B1D261F3FB1CB2D74914FB247 "点击放大")

## 总结

在创建Local Test用例时需要关注约束与限制；IDE中需要设置允许创建"Create Instrument Test"或"Create Local Test"。

