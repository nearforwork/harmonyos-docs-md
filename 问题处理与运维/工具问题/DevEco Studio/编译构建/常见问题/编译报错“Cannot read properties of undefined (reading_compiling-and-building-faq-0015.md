# 编译报错"Cannot read properties of undefined (reading 'split')"问题排查

**Q：当前使用的DevEco Studio版本与SDK版本不配套，导致DevEco Studio抛出异常："TypeError: Cannot read properties of undefined (reading 'split')"，如何解决？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/wPYjBlPbQ5SBDt4_0r2RRg/zh-cn_image_0000002772204844.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF584A1F623741B4C947291854199CF21B81030DB9B99A7A9D93E4FF125522F5 "点击放大")

**A**：解决措施如下：

1. 访问华为[开发者官网](https://developer.huawei.com/consumer/cn/download/deveco-studio)下载最新版DevEco Studio。
2. 使用新版本DevEco Studio打开待迁移项目。
3. 根据DevEco Studio自动弹出的迁移提示进行操作。
   * 点击"Migrate Assistant"功能。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/NjddGryGRCWJ9A16Preo6g/zh-cn_image_0000002801444643.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=6964E822EC17DDBED1F51CA786331837CCC27994D402A9BC8C1E61319FA0E4E2 "点击放大")

   * 从版本列表中选择目标迁移版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/KjZz-GF3QCSAiwOTiOT2-w/zh-cn_image_0000002772044894.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=79F3210C5EA8452952A889825E43042EBEDBC77C0ED0DD8B3CD28BD84C83B096 "点击放大")

   * 按照向导完成项目迁移流程。

**Q：当工程级 build-profile.json5 文件未配置工程外模块依赖，而模块级 oh-package.json5 声明了工程外模块依赖并在代码中实际引用时，编译阶段会抛出异常："Error: Cannot read properties of undefined (reading 'split')"，如何解决？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/-Lupx7COTJqsQw9VUpiScQ/zh-cn_image_0000002801444657.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=92B2E8F78696CB6518BBB7583B5510FFCC03353BA0BE17A714658D062035095A "点击放大")

**A**：解决措施如下：

1. 检查下报错子模块中所引用的依赖，确保目标模块已在工程级 build-profile.json5 文件的 modules 字段中正确声明。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/klbnNiuOQ8eLL25al0nZ6A/zh-cn_image_0000002801324795.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=970BD0AA9DC244B83C035AA7DC5D077E4C0A20A7D83767EDCD6FDD38C289F8A6)

2. 确认当前子模块的 oh-package.json5 中，该模块已添加到 dependencies 依赖列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/-psJsVHqQqucxdPp6jeYsw/zh-cn_image_0000002772204922.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=34E1F8E6BC51FB898F7DEB42EA33F0C0503DF92B179C4978D9CCCB993E4DAB26)

3. 若发现配置缺失，请手动补充完整。删除项目中的 oh_modules 缓存目录，然后重新执行编译。

**Q：在HAP依赖字节码HAR进行编译的场景下，当import语句中的模块别名与dependencies中声明的别名大小写不一致时，编译系统将无法正确识别该依赖为字节码HAR，进而导致编译错误，如何解决？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/uJ5WD5cJT6isBFzTwSLyaA/zh-cn_image_0000002772204930.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2563A29969A8B7BBF7747E29BD604C6700930B668237FAFBFF05A5C887AEF54 "点击放大")

**A**：请检查并确保所有import语句的模块别名与其在dependencies中的声明保持完全一致的大小写格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/mB3pEqrITZa1ugcnit393g/zh-cn_image_0000002801444725.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C2D28CDC3D6E18D67FF8770128EDB320F6859AC03E9ABC8C4F33F0BE997F462 "点击放大")

**Q：在编译字节码HAR时，若将依赖配置于devDependencies下，hvigor构建系统在编译阶段不会收集devDependencies中的依赖项，导致依赖解析失败并引发编译错误，如何解决？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/qf6fsZMWSHGTIr_LlgQzAA/zh-cn_image_0000002772044970.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=85AC7EE435475558070D80A0DF055B5EADF8EFF5535EDD0745E6184C860AF4E5 "点击放大")

**A**：请将依赖项从devDependencies移至dependencies。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Zu3Dc66NTXmkeJlU0IzMlQ/zh-cn_image_0000002801324813.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=05562E0E570A4297F60BC1100E6F8FF5FD5789AE9938FB50D72912BD2EF4AF7D "点击放大")

