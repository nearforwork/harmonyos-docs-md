# 如何定位UX测试结果不通过问题

## 问题现象

* 问题一：使用DevEco Testing执行UX测试结果显示"条件依赖"，报"arklayout文件存储失败"或"arklayout文件依赖调试版本应用"： 测试结果：条件依赖。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/aScTPilARxqBXstEhPxzeQ/zh-cn_image_0000002628563632.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=56298AA4289981ED8BA2E57C2C30C1F09094780B87D1BC027547E6A80F3489F1 "点击放大")

  原因说明：arklayout文件存储失败。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/z8qzDIlYSyGXeQjYW19Atg/zh-cn_image_0000002658922937.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=7167AF35314103059869A90737DC80D29F8281083573CF35952BD8DBD94A115D "点击放大")

  原因说明：arklayout文件依赖调试版本应用。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/IGf72pQlRsqMmjqvdl--5A/zh-cn_image_0000002658802983.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=67386F9426F74D22611B2B7BD8DBC41AE4481DBC8F6A3B30E604B455B646AC14 "点击放大")
* 问题二：UX检测结果显示"条件依赖"，报"应用包不存在"是什么原因？ 原因显示说明：应用包不存在。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/jlV32cK9QzmNZsl54x23IQ/zh-cn_image_0000002628403724.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FBAB7AD059F5FC578FB9CE39D4359DB1F6721148B3E528658B96EF7F9011514 "点击放大")
* 问题三：UX检测结果显示"元服务胶囊热区冲突"不通过，导航栏过宽该如何解决？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/XZwne1wBS1WUpn1fdofeUw/zh-cn_image_0000002628563634.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=465E2F4E18AE1E78D67CBB028F4B4650DC80E65FC81400D6EF6E1CDB1A0A560C "点击放大")

* 问题四：UX检测结果显示"不涉及"该如何处理？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/d55MYh-QRvWFPxia9MQqtw/zh-cn_image_0000002658922939.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=D408AA551488243EAAF9B6C19247D0637FB12C6734C08EF708CA8A77B804AD3A "点击放大")

* 问题五：UX检测结果显示"不通过"，如何定位和修复？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/Y5OX0mbKS2OMf5ffr8OIwg/zh-cn_image_0000002658802985.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A3DF3A560AB7CF4629D6372091E0374A9B5E14459509689CDC70DCA1437A2B2 "点击放大")

## 解决方案

* 问题一解决方案： UX检测时部分规则依赖debug版本应用进行测试，请安装应用的debug签名版本重启手机后重新测试。

* 问题二解决方案： UX检测时部分规则依赖应用包完成，如果手机上已安装了应用，UX测试的部分结果会提示应用包不存在，请通过DevEco Testing进行应用的安装和测试。

* 问题三解决方案： 应用UX体验建议中关于热区的标准可参考[适用范围](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/experience-suggestions-ux#section1541617350183)中"点击热区"，使用[AtomicServiceNavigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-atomicservice-atomicservicenavigation#atomicservicenavigation-1)设置导航栏的宽度。

* 问题四解决方案： 检测结果为不涉及代表测试用例的执行条件不满足，不会执行相关的测试场景，可以点击不涉及前面的"查看"进行详细查看。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/ic2RtoD1R4KGrnZ3efkgFg/zh-cn_image_0000002628403726.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=09318E47B9AC5B9612670AC5AA579AE6A8D6F52931ADC3609354616E3A710925)
* 问题五解决方案： 举例"典型手势时长设计"测试不通过，点击对应的"不通过数"->查看定位日志和修复指南。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/mBUEOM8aScOtjTkgGhUxfQ/zh-cn_image_0000002628563636.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=589111519F6C19A252C014BA13C9B953BBC600C7B7194B98FD114AC1CBAC2637 "点击放大")

  定位日志查看：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/nc0cCGqMS2S7Tx480cYInA/zh-cn_image_0000002658922941.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7FA60FD37FFF11B015F7DA0D1F20E1E489AFF1CF4600EEA98D4AC2609446C32 "点击放大")

  修复指南查看：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/BHN-gsihTYCyJU4WY2AerA/zh-cn_image_0000002658802987.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=571FA7AD8E8156094661EE79AB3597571A6D6191027BB876948ADEAAE52D9FA0 "点击放大")

