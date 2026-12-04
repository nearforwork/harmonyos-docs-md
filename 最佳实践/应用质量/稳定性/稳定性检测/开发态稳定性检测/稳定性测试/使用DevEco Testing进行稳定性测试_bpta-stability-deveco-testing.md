# 使用DevEco Testing进行稳定性测试

本文介绍DevEco Testing为HarmonyOS NEXT应用开发者提供的稳定性测试服务，涵盖稳定性基础质量测试和应用探索测试。稳定性基础质量测试依据HarmonyOS NEXT稳定性测试建议，提供应用稳定性基础检测能力，帮助开发者快速上手稳定性测试。应用探索测试采用基于专家经验的智能遍历方法，驱动测试高效执行，构建应用专属测试模型，帮助开发者有效识别应用故障。

**图1**   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/DwIIeMQ6TFig5XKWFR1LxQ/zh-cn_image_0000002792090977.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=85D53572979930D70489B81E28B0B08C36F4260BF84BE50D0ECC89EB8D4E544A "点击放大")

## 稳定性基础质量测试

**稳定性基础质量测试：**根据应用稳定性建议，检测应用运行过程中是否存在应用崩溃、资源过载、内存泄漏等异常情况。

**创建任务**

进入DevEco Testing客户端，在左侧菜单栏选择"测试服务"，点击"稳定性基础质量测试"服务卡片，即进入任务创建界面。按需配置任务参数，点击创建任务即开始测试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/Sh6aDX8lQW-lmb9AmLZR4g/zh-cn_image_0000002475040597.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=01B82E64BEC67C0DD4DBFDBFA38160EA5AEF3162F1614E86F01919A0BD367931)

任务名称：用于标识任务，工具会根据时间生成默认任务名，支持自定义修改。

备注信息：按需填写任务备注信息，便于快速筛选报告。

测试设备：选择一个待测设备和待测应用。系统版本支持 HarmonyOS 6.0 及以上版本。

选择应用：可选择测试设备上已安装的应用；或安装新的应用，即在测试设备上安装新的应用包。

是否卸载应用：选择卸载应用后，测试时会进行卸载无残留检测，测试任务结束后将自动卸载被测应用。

是否开启多线程检测：打开后，系统支持检测应用多线程安全问题（例如：多个线程并发写入操作）。

是否开启[配置HWASan](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-hwasan-detection#section10791454125320)时同步开启的MemDebug模式：打开开关以后，会打开被测应用的内存越界检测开关，可以辅助发现和定位内存越界类问题。
> 说明
>
> **稳定性基础质量测试最佳测试时长建议设置为8** **小时。**

**测试执行**

创建任务后，将会跳转到执行页，进入测试环境初始化阶段。待测试环境初始化完成，待测应用被启动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/jlRamre2SiqVUafZsEnKIw/zh-cn_image_0000002475126385.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=077EDE4E94CAEB62A3546A67EFB7076D95D8F724722D1450186E06BB7B42023D)

测试过程中，在测试页面可以看到测试进度、检测状态、实时投屏及执行日志。

**查看报告**

测试完成后，自动生成测试报告。报告包含任务信息、结果统计、检测规则。

任务信息中，可查看当前应用信息、任务执行时长及详细的环境参数（配置信息及环境信息），点击打开目录按钮支持导出HTML的报告文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/P_xhb3TKTyir2w4n6wpl-w/zh-cn_image_0000002475127285.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=327F167BD103E904B3E61EEF3F568861CB420BB5FF1EC483126260A3C99B9217)

测试概览中，包含结果统计及检测规则，可直观查看本次任务中，测试项检测结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/nzJMM3UgTLGV4ClTfqW5ig/zh-cn_image_0000002441728014.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EAB7C282D417770BEA21F14528B6BB2E8BFF596D61EC1E2D0846E9A98606E45)检测不通过或检测异常的规则项，点击查看详情即可查看异常问题详情，包含检测项概览、测试截图、问题列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/2O-WjUVsSlSCx0Ve820r7Q/zh-cn_image_0000002475048409.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=18A800BD4660CD47817531EED9815F2FFF1DADD43ACE3BDBF4C932E78DDC6915)点击查看按钮，支持查看测试过程中的日志，用户可结合问题描述及日志详情进一步分析。
> 说明
>
> 更多测试服务详情，请前往DevEco Testing客户端->专项测试->稳定性基础质量测试->任务创建页->测试指南中查询。
>
> 更多应用稳定性体验优化建议及问题定位，请查阅：[应用稳定性体验建议](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/experience-suggestions-stability)及[CppCrash问题定位](https://developer.huawei.com/consumer/cn/doc/doccenter-dev-faq/stability-kit-troubleshooting-0008)。

## 其他专项测试

请参考：[其他测试服务](https://developer.huawei.com/consumer/cn/doc/doccenter-testing/other-test)。

## 探索测试

请参考：[内存泄漏测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/stability-testing#section1896912152183)。

