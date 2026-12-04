# DevEco Testing安全基础质量测试常见问题

**Q：安全基础质量测试如何测试？有什么注意点？测试报告如何查看分析？**

**A**：操作步骤如下：

1. 进入DevEco Testing客户端，左侧菜单栏点击专项测试-[安全基础质量测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/other-test#section2492910181110)，选择设备（连接单台设备默认展示设备SN号，连接多台设备时可根据SN号选择执行设备），上传应用包，点击创建任务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/8H6sHX0oRG6yNyNN6xkIxw/zh-cn_image_0000002762452344.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3DB9586425B5ABDF46BB4DE68C24841B3D397332DF9F6C32E07E535CD28227B "点击放大")

   注意点：
   * 支持多台设备同时执行，测试设备中根据SN号选择对应的设备，然后创建任务。
   * 安装包支持hap、app、zip类型，多个hap包的应用可以直接使用app包或者打包成zip来执行安全测试。
   * 系统版本支持HarmonyOS 5.0及以上版本。
2. 执行完成，如果有检测不通过项，详细日志列点击查看，问题列表-问题描述中可以查看到具体报错信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/nINedYleRkuaExxHxnJ6TA/zh-cn_image_0000002791971131.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=2089AE7B2BD3E3A309EE4F16038D1BB04EF0D0B14A852DE6932DD0EA54ABD907 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/_PxV6IBkTS-rFnkjQK8MCg/zh-cn_image_0000002791850909.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1FC934331E90A1BEF896583CC9B473BD3C62FE12A897FE09A9BFE285720EC4D "点击放大")
3. 问题列表中修复指南列点击查看，可以跳转到对应文档，参考文档进行修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/snZgdeQkR5ykzhwHTi5ReA/zh-cn_image_0000002762612278.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=C493C1DEA9E93D8E923915E290459BEDB7053D919C9003DCE7743D42AED71E0A "点击放大")

**Q：DevEco Testing的安全基础质量测试为什么需要选择应用包，不能选择已安装应用？**

**A**：安全基础质量测试会对应用的组件安全、配置安全、通知、选择和同意、向第三方披露等规则进行测试，所以需要选择应用包。

**Q：测试报告中"应用权限申请遵循最小化原则"测试结果不通过如何定位？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/iWXf_mQqTP6RHErJFeUXJA/zh-cn_image_0000002791850911.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9E4A47E4EEFA1595EC48D1DC36997C5B843C870A308195C7AA6DC1F232D1EB1 "点击放大")

**A**：定位步骤如下：

1. 查看问题描述中所列的异常权限： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/qTXgw1hSQnGOrqUGgkCSVw/zh-cn_image_0000002762612280.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DF921A7A32E073DF59EAB59539C3439EB46A16732B9C2CCCE5AFCB038F5CBA6 "点击放大")

2. 在[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中requestPermissions字段下面找到问题描述所列的权限，在[应用权限列表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-permissions)中查找权限名称：确认是否支持、权限是否废弃、权限拼写是否有误。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/yuiP4In7Tk-JDePNaAeYqg/zh-cn_image_0000002791850913.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=F939F6B91D65820F92701AC1B53062DC5C59D8371F88390DB6602B7D74E0EC14 "点击放大")

**Q：测试报告中"应用所需权限必须在应用的配置文件中严格按照权限开发指导逐个声明"测试结果不通过如何定位？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/-olcuRNJTeGy0OSJi2fe1A/zh-cn_image_0000002762452348.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=D28A032A7A0BD1E1C33DA2482A32B33C1E7DB57AAD3C5A2FEBE2D42ACF792E82 "点击放大")

**A**：定位步骤如下：

1. 查看问题描述中报错原因（以下为举例）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/P8JkkxTOQ22v2nB0Lya_Fg/zh-cn_image_0000002762612282.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B54250C6AB2AFDCDD59219289487B4927006EF6A03238F47D7D3A223797413A "点击放大")

2. 在module.json5配置文件中查找该权限，因为ohos.permission.ACCESS_BLUETOOTH是UserGrant权限，所以usedScene是必填项，需要补充usedScene属性。参考文档[在配置文件中声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions#在配置文件中声明权限)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/rzMXcX4rRTCreOJiKsNyUA/zh-cn_image_0000002791850915.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DB23739345D6016F3B5F95F26CA12FE3662E0FFE7A1FFF24C7528917436FF27 "点击放大")

   权限类型确认可查看[应用权限列表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-permissions)。

