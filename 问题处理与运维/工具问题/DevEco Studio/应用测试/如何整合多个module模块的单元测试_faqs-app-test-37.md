# 如何整合多个module模块的单元测试

## 问题现象

在开发多module模块项目时，如果多个模块均开发单元测试，如何将不同模块的单元测试进行汇总执行，达到快速验证的效果。

## 背景知识

[Local Test](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-local-test)：测试用例存放在Test测试目录下，不需要运行在设备或模拟器上。Local Test支持ArkTS语言，仅支持Stage模型，不支持测试C/C++方法及系统API。

## 解决方案

如果要联合多个Local Test进行集中测试验证，需要创建Compound并关联上所有的Local Test测试用例，直接运行Compound即可对所有的Local Test进行测试验证：

1. 在工具栏主菜单点击Run->Edit Configurations。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/157zENrIQc-cM0VpSeWB5g/zh-cn_image_0000002675023655.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAF49D35815768661DA8C5F69724D782A4E4D01E8CF68D5809713D8FF577B451 "点击放大")

2. 点击Add New Configuration，即左上角的+，选择Local Test，给所有要测试的模块创建LocalTest。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/XloFEZvoTQ-zK8RcsxGBZA/zh-cn_image_0000002644943828.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=79C49335B962A690E470158AAD1AE7B285A4AFA74C4E0634C707170F26A89848)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/oaoOUuu5S_6N9foPrA1bAQ/zh-cn_image_0000002675103535.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=00907CC0C93BD35F8E8F2CA07757C2582E8FB32E39DB5CE03050182DBD885ED2 "点击放大")
3. 点击Add New Configuration，即左上角的+，选择Compound，创建Compound复合类型将多个子SDK的所有单元测试都加进去，之后再点击应用，点击确认。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/rS0UOT_oRZqY495HS8aovw/zh-cn_image_0000002675103933.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBBDD78976C59B277BC2F5B0EE09C9966DA5433AEDA98581D5774F04637CD6D2 "点击放大")

4. 选中刚才编辑好的复合类型名称，点击运行即可执行整合的单元测试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/6ttIRHkOT7CfgaT2kpTh1Q/zh-cn_image_0000002645104202.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDA6162EE675C9848723D38A028A611609D7BAA47513D9EF33D64E2031D1D2F6)

## 常见FAQ

Q：单元测试报告，是否支持输出lcov.info格式文件，或者可以转化为lcov.info格式？

A：单元测试报告目前只有html+json格式。

Q：多个module如何进行单元测试，测试代码希望能够复用？

A：多个module按照正常用例编写，测试代码如果不涉及mock，按照正常重构方法进行提取。

