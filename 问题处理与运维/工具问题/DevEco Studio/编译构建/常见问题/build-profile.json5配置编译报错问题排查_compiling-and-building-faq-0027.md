# build-profile.json5配置编译报错问题排查

**Q：编译报错"The required attribute module-srcPath is missing"。**

**A**：错误描述：缺少必需属性：module-srcPath。

可能原因：build-profile.json5文件中缺少模块的相对路径，具体表现为module-srcPath字段缺失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/fawzmO8ES0GJxuEN6FiuWw/zh-cn_image_0000002802195783.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=F002791DD4CD8A15121A3A9FBB552123C616212494B6D698168D72E68471BB35 "点击放大")

解决措施：进入项目根目录下的build-profile.json5文件，确保module下srcPath字段存在且非空。

**Q：编译报错"useNormalizedOHMUrl can be true only when Compatible SDK Version is 5.0.0 (12) or later"？**

**A**：错误描述：仅当兼容SDK版本为5.0.0(12)及以上版本时，useNormalizedOHMUrl才可以设置为true。

可能原因：当compatibleSdkVersion为5.0.0(12)以下版本时，设置useNormalizedOHMUrl为true导致。

解决措施：检查工程级build-profile.json5文件中的compatibleSdkVersion配置。如果compatibleSdkVersion为 4.1.0(11) 及之前版本，请将[useNormalizedOHMUrl](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile-app#section13181758123312)设置为false。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/1YWZh4huRH-Gh61VoZ4nNQ/zh-cn_image_0000002773075918.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DC6A1F9E4ACEC963298D566CADA66154A242D621377FF05E8B612A6E2E4E65A "点击放大")

**Q：编译报错"please check deviceType or distroFilter/distributionFilter of the module"，HarmonyOS DevEco Studio编译时出现错误，提示如下之一：**

* Module: (xxx) and Module: (xxx) are entry, please check deviceType or distroFilter of the module. ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/eBnWwBqwRCyoDwUfTelh8A/zh-cn_image_0000002802275689.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A0344DB90146864082C2DA6EB58571C4B550350CACD0695F13E26C28F5D3810 "点击放大")

* Module: (xxx) and Module: (xxx) have the same moduleName, please check deviceType or distroFilter of the module. ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/sIPBA213TuCR_mf-dsrevA/zh-cn_image_0000002772915952.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=F31E4DAC6253C2971FC9CD965DCA5FEC42E727CFB34C12B1D6E6A69CD3E53AD2 "点击放大")

* Module: (xxx) and Module: (xxx) have the same packageName, please check deviceType or distroFilter of the module. ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/6LD56F5hSkOf19oRTfSR2A/zh-cn_image_0000002802195789.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=36D90CAAE2C7738BC283DBAF1FC038E5B7D04A2E447C466F69160E2B8E8C201A "点击放大")

* Module: (xxx) and Module: (xxx) have the same ability name. ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/whKk_AX7RRWK1nVLjGgoxg/zh-cn_image_0000002773075924.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C8A1570A8A900C0083BDE0145E3E073ED86716F09E53C2964C0204FFC09744E "点击放大")

**A** ：解决措施如下：

* 可能是打包时工程未满足HAP唯一性校验逻辑，请参考[HAP唯一性校验逻辑](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-verification-rule)修改工程配置，满足校验逻辑即可正常打包。
* 如果工程中仅有一种设备类型，请确保工程级build-profile.json5文件中，同一模块的不同目标target的applyToProducts字段对应的product不相同。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/9OlbZfkzTiqCH70D9aQzIA/zh-cn_image_0000002802275697.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D14DFA8D99B2ABECA8469FACCE5A7F71B253335DF2704AD3BC2CA48F33AD72B)

**Q：编译时未出现异常，但编译构建失败，提示"Property xxx does not exist on type 'typeof BuildProfile'"，使用了自定义参数BuildProfile，如何解决？**

**A**：检查当前模块下build-profile.json5文件中的targets > buildProfileFields配置的自定义参数的key值是否一致。如果不一致，请将 targets内所有buildProfileFields的key值统一。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/OiC59MVASIaQh8E_EB05ng/zh-cn_image_0000002772914818.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=01CE05A2AF5F4AC8EF6F6227417404DDD8BE852194DB1569D6B45EE9D64F1CEE "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/TloMVYsEROWWvZLaTo1A7A/zh-cn_image_0000002802274539.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=D759A0F6FA4FF345C560FF16FBA86C8FB416CECF9C210199CC892C98C61BAFC3)

**Q：HSP模块对外提供的接口中使用了HAP未定义的自定义参数buildProfileFields，导致编译失败，提示"Property 'XX' does not exist on type 'typeof BuildProfile'"，如何解决？**

**A**：解决该问题的两种方法：

1. 在HAP中配置与HSP相同的自定义参数BuildProfileFields。
2. 将与HSP相同的自定义参数buildProfileFields配置到工程级 build-profile.json5 中，这会使HSP中的自定义参数在全局生效。

**Q：编译时标红，原因是使用了自定义参数BuildProfile，编译器提示"Property xxx does not exist on type 'typeof BuildProfile'"，导致构建失败，如何解决？**

**A**：请检查当前模块下的build-profile.json5文件中buildProfileFields内是否已添加所使用的自定义参数，确保该参数已配置在buildProfileFields内。

