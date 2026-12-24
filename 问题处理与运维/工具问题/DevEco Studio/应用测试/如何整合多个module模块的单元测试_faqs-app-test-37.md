# 如何整合多个module模块的单元测试

## 问题现象

在开发多module模块项目时，如果多个模块均开发单元测试，如何将不同模块的单元测试进行汇总执行，达到快速验证的效果。

## 背景知识

[Local Test](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-local-test)：测试用例存放在Test测试目录下，不需要运行在设备或模拟器上。Local Test支持ArkTS语言，仅支持Stage模型，不支持测试C/C++方法及系统API。

## 解决方案

如果要联合多个Local Test进行集中测试验证，需要创建Compound并关联上所有的Local Test测试用例，直接运行Compound即可对所有的Local Test进行测试验证：

1. 在工具栏主菜单点击Run->Edit Configurations。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/157zENrIQc-cM0VpSeWB5g/zh-cn_image_0000002675023655.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C21359950F074FF2FA847C37865E089DC460E49210FF35B6B0CC57ED87426F6 "点击放大")

2. 点击Add New Configuration，即左上角的+，选择Local Test，给所有要测试的模块创建LocalTest。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/XloFEZvoTQ-zK8RcsxGBZA/zh-cn_image_0000002644943828.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B2B5A77901ED2FA512BD140CC3E45B5F1EDD3DCEB608962315D9C261C1283B3)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/oaoOUuu5S_6N9foPrA1bAQ/zh-cn_image_0000002675103535.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=F68A2EEA147B3F275F82195471AFF92C35B0C4C7476F1087FD6DDBC7ADE3E9F8 "点击放大")
3. 点击Add New Configuration，即左上角的+，选择Compound，创建Compound复合类型将多个子SDK的所有单元测试都加进去，之后再点击应用，点击确认。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/rS0UOT_oRZqY495HS8aovw/zh-cn_image_0000002675103933.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E7540D6FCAAC42254461435438B5E9531A246403282A8F4005B818FCB24B0E6 "点击放大")

4. 选中刚才编辑好的复合类型名称，点击运行即可执行整合的单元测试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/6ttIRHkOT7CfgaT2kpTh1Q/zh-cn_image_0000002645104202.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCEB727BFCE55F79444089174E1E809E9289B0F2459219C7EC584570432E3DCD)

## 常见FAQ

Q：单元测试报告，是否支持输出lcov.info格式文件，或者可以转化为lcov.info格式？

A：单元测试报告目前只有html+json格式。

Q：多个module如何进行单元测试，测试代码希望能够复用？

A：多个module按照正常用例编写，测试代码如果不涉及mock，按照正常重构方法进行提取。

