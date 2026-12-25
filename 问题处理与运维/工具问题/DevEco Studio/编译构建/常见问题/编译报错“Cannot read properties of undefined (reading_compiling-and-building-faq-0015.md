# 编译报错"Cannot read properties of undefined (reading 'split')"问题排查

**Q：当前使用的DevEco Studio版本与SDK版本不配套，导致DevEco Studio抛出异常："TypeError: Cannot read properties of undefined (reading 'split')"，如何解决？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/wPYjBlPbQ5SBDt4_0r2RRg/zh-cn_image_0000002772204844.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B75E93F7C83A70064D1D771156CEEAE8B4F72130C41320F37D01A4E1A60B0DC "点击放大")

**A**：解决措施如下：

1. 访问华为[开发者官网](https://developer.huawei.com/consumer/cn/download/deveco-studio)下载最新版DevEco Studio。
2. 使用新版本DevEco Studio打开待迁移项目。
3. 根据DevEco Studio自动弹出的迁移提示进行操作。
   * 点击"Migrate Assistant"功能。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/NjddGryGRCWJ9A16Preo6g/zh-cn_image_0000002801444643.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=962AEB42B0649FC5496D036BCA352FD60B1CEE320AC352F67E142030CBD7672E "点击放大")

   * 从版本列表中选择目标迁移版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/KjZz-GF3QCSAiwOTiOT2-w/zh-cn_image_0000002772044894.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C30E36C6284B2A9A24B2C8E512D0F932B9B4E52D0EF001C35596F90643F46EC "点击放大")

   * 按照向导完成项目迁移流程。

**Q：当工程级 build-profile.json5 文件未配置工程外模块依赖，而模块级 oh-package.json5 声明了工程外模块依赖并在代码中实际引用时，编译阶段会抛出异常："Error: Cannot read properties of undefined (reading 'split')"，如何解决？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/-Lupx7COTJqsQw9VUpiScQ/zh-cn_image_0000002801444657.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2CF7B4AFE37F46B82A65AAAB6391B9906E8EBDA7599E0F621C7A7B39EB129DC "点击放大")

**A**：解决措施如下：

1. 检查下报错子模块中所引用的依赖，确保目标模块已在工程级 build-profile.json5 文件的 modules 字段中正确声明。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/klbnNiuOQ8eLL25al0nZ6A/zh-cn_image_0000002801324795.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=08F3C385ED6CD986C8CDEA0B426CBCA35AACE92CD2700C061DC956551994AFA6)

2. 确认当前子模块的 oh-package.json5 中，该模块已添加到 dependencies 依赖列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/-psJsVHqQqucxdPp6jeYsw/zh-cn_image_0000002772204922.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=63A123BB0EB2A93CB6B7FFFD0D368BDE1A73F6A5AECF2CB74B9E9DB5773385E0)

3. 若发现配置缺失，请手动补充完整。删除项目中的 oh_modules 缓存目录，然后重新执行编译。

**Q：在HAP依赖字节码HAR进行编译的场景下，当import语句中的模块别名与dependencies中声明的别名大小写不一致时，编译系统将无法正确识别该依赖为字节码HAR，进而导致编译错误，如何解决？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/uJ5WD5cJT6isBFzTwSLyaA/zh-cn_image_0000002772204930.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C6F8C81450EE6815663A0116D6115E5580A24D84825B773D474B24BCE1418CF "点击放大")

**A**：请检查并确保所有import语句的模块别名与其在dependencies中的声明保持完全一致的大小写格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/mB3pEqrITZa1ugcnit393g/zh-cn_image_0000002801444725.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E11E8B84DD7885EC708E8760243AB96978AB5F1494E150C8474A5A32F0E32C8 "点击放大")

**Q：在编译字节码HAR时，若将依赖配置于devDependencies下，hvigor构建系统在编译阶段不会收集devDependencies中的依赖项，导致依赖解析失败并引发编译错误，如何解决？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/qf6fsZMWSHGTIr_LlgQzAA/zh-cn_image_0000002772044970.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=86545390C90CF9DE7A32077CC02B345852A86A7BBFF0BEE657F70C7F88A6DC22 "点击放大")

**A**：请将依赖项从devDependencies移至dependencies。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Zu3Dc66NTXmkeJlU0IzMlQ/zh-cn_image_0000002801324813.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=46439CEE7E53062DB57F6B3C8A1DF6668C0FA813B6AAEAC4B40CCD04C4AFF488 "点击放大")

