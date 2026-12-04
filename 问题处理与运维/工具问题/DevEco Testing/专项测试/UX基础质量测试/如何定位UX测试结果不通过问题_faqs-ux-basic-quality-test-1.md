# 如何定位UX测试结果不通过问题

## 问题现象

* 问题一：使用DevEco Testing执行UX测试结果显示"条件依赖"，报"arklayout文件存储失败"或"arklayout文件依赖调试版本应用"： 测试结果：条件依赖。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/aScTPilARxqBXstEhPxzeQ/zh-cn_image_0000002628563632.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6F2E2F21D2A4AAA5DCD0F5EF628C8B473ABDA6937BB888E250D8526A4456356 "点击放大")

  原因说明：arklayout文件存储失败。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/z8qzDIlYSyGXeQjYW19Atg/zh-cn_image_0000002658922937.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=513F5A33161188FCE6456E7B5EE88182873B0B5A6759E0C45AF3FB384A56F14A "点击放大")

  原因说明：arklayout文件依赖调试版本应用。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/IGf72pQlRsqMmjqvdl--5A/zh-cn_image_0000002658802983.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E1988783092AE1828EE0CC5C16CAEE356AF68D0B95E090F05ADD303C4B3E0B0 "点击放大")
* 问题二：UX检测结果显示"条件依赖"，报"应用包不存在"是什么原因？ 原因显示说明：应用包不存在。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/jlV32cK9QzmNZsl54x23IQ/zh-cn_image_0000002628403724.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACBF428C505147C93E57B31352047997D07A00B1115B169CFFFEFBD5D8265C9F "点击放大")
* 问题三：UX检测结果显示"元服务胶囊热区冲突"不通过，导航栏过宽该如何解决？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/XZwne1wBS1WUpn1fdofeUw/zh-cn_image_0000002628563634.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1FCB44AA1B5F8996B9434463672E269638E2ACEB93BD5609D199B4F9F7367DB "点击放大")

* 问题四：UX检测结果显示"不涉及"该如何处理？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/d55MYh-QRvWFPxia9MQqtw/zh-cn_image_0000002658922939.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CBE76EF88970290434BAA7E0D5E0C02C77FF7E175AA52464E6220A1A5E045B0 "点击放大")

* 问题五：UX检测结果显示"不通过"，如何定位和修复？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/Y5OX0mbKS2OMf5ffr8OIwg/zh-cn_image_0000002658802985.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2F8A89A9D77592A232D7FA7AACA043DBF37D4C14EFF78D10E98DAC66073D6A8 "点击放大")

## 解决方案

* 问题一解决方案： UX检测时部分规则依赖debug版本应用进行测试，请安装应用的debug签名版本重启手机后重新测试。

* 问题二解决方案： UX检测时部分规则依赖应用包完成，如果手机上已安装了应用，UX测试的部分结果会提示应用包不存在，请通过DevEco Testing进行应用的安装和测试。

* 问题三解决方案： 应用UX体验建议中关于热区的标准可参考[适用范围](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/experience-suggestions-ux#section1541617350183)中"点击热区"，使用[AtomicServiceNavigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-atomicservice-atomicservicenavigation#atomicservicenavigation-1)设置导航栏的宽度。

* 问题四解决方案： 检测结果为不涉及代表测试用例的执行条件不满足，不会执行相关的测试场景，可以点击不涉及前面的"查看"进行详细查看。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/ic2RtoD1R4KGrnZ3efkgFg/zh-cn_image_0000002628403726.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7D742F2DECF71B8A891AEAA8967204EFCDA22D04FA169563CCEB6854AF3C427)
* 问题五解决方案： 举例"典型手势时长设计"测试不通过，点击对应的"不通过数"->查看定位日志和修复指南。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/mBUEOM8aScOtjTkgGhUxfQ/zh-cn_image_0000002628563636.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=AABA93A33387D1170001F4E32ACD7177013428EF53E51F8F7FB91CC69F257F2F "点击放大")

  定位日志查看：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/nc0cCGqMS2S7Tx480cYInA/zh-cn_image_0000002658922941.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB31348EC7175787EE016EC504DF0A22A01A06D534D6C737DC960A03E6942337 "点击放大")

  修复指南查看：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/BHN-gsihTYCyJU4WY2AerA/zh-cn_image_0000002658802987.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=A293F8137A91AB632B85EC3B644C5C3CB3FA59C516B7AD1D03ACBE0077B9AE7D "点击放大")

