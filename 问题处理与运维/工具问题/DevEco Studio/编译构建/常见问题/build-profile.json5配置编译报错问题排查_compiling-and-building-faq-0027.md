# build-profile.json5配置编译报错问题排查

**Q：编译报错"The required attribute module-srcPath is missing"。**

**A**：错误描述：缺少必需属性：module-srcPath。

可能原因：build-profile.json5文件中缺少模块的相对路径，具体表现为module-srcPath字段缺失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/fawzmO8ES0GJxuEN6FiuWw/zh-cn_image_0000002802195783.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F4125B5BAA103377C7DFECAAF4D8FC79E9FC3F373B887EF45526B59F0AB9AB "点击放大")

解决措施：进入项目根目录下的build-profile.json5文件，确保module下srcPath字段存在且非空。

**Q：编译报错"useNormalizedOHMUrl can be true only when Compatible SDK Version is 5.0.0 (12) or later"？**

**A**：错误描述：仅当兼容SDK版本为5.0.0(12)及以上版本时，useNormalizedOHMUrl才可以设置为true。

可能原因：当compatibleSdkVersion为5.0.0(12)以下版本时，设置useNormalizedOHMUrl为true导致。

解决措施：检查工程级build-profile.json5文件中的compatibleSdkVersion配置。如果compatibleSdkVersion为 4.1.0(11) 及之前版本，请将[useNormalizedOHMUrl](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile-app#section13181758123312)设置为false。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/1YWZh4huRH-Gh61VoZ4nNQ/zh-cn_image_0000002773075918.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=42BFE8020F9A1556BD9C57134EF2EF76F545A5535545C705B73953705EFA3AA7 "点击放大")

**Q：编译报错"please check deviceType or distroFilter/distributionFilter of the module"，HarmonyOS DevEco Studio编译时出现错误，提示如下之一：**

* Module: (xxx) and Module: (xxx) are entry, please check deviceType or distroFilter of the module. ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/eBnWwBqwRCyoDwUfTelh8A/zh-cn_image_0000002802275689.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFDF356259B82980CD356E548E3C7A697C3A486F871B21E6942C388C9C303E3F "点击放大")

* Module: (xxx) and Module: (xxx) have the same moduleName, please check deviceType or distroFilter of the module. ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/sIPBA213TuCR_mf-dsrevA/zh-cn_image_0000002772915952.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E512EF1389E6FEA193BE43C1BF477D5B1ECD60CDA6250E25538327F3B17A34D "点击放大")

* Module: (xxx) and Module: (xxx) have the same packageName, please check deviceType or distroFilter of the module. ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/6LD56F5hSkOf19oRTfSR2A/zh-cn_image_0000002802195789.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=1312D5EFDE2CB64D55DBD66D4D71D0FDE25071C1991D29D4EF56714DCB4B6AEB "点击放大")

* Module: (xxx) and Module: (xxx) have the same ability name. ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/whKk_AX7RRWK1nVLjGgoxg/zh-cn_image_0000002773075924.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5195F02B6E6BBDC87376D536D6FCB031559A3C3B604972DF65994262FA7807E "点击放大")

**A** ：解决措施如下：

* 可能是打包时工程未满足HAP唯一性校验逻辑，请参考[HAP唯一性校验逻辑](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-verification-rule)修改工程配置，满足校验逻辑即可正常打包。
* 如果工程中仅有一种设备类型，请确保工程级build-profile.json5文件中，同一模块的不同目标target的applyToProducts字段对应的product不相同。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/9OlbZfkzTiqCH70D9aQzIA/zh-cn_image_0000002802275697.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE695EFF5D96720ED9F68244B747CD94C897F24B5149C2C0C9FBD56DA921FE75)

**Q：编译时未出现异常，但编译构建失败，提示"Property xxx does not exist on type 'typeof BuildProfile'"，使用了自定义参数BuildProfile，如何解决？**

**A**：检查当前模块下build-profile.json5文件中的targets > buildProfileFields配置的自定义参数的key值是否一致。如果不一致，请将 targets内所有buildProfileFields的key值统一。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/OiC59MVASIaQh8E_EB05ng/zh-cn_image_0000002772914818.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=072FB3D26D4428BF66E2E813F77FD2F045BCE6CE10AEF91F7B500850CD5A6EE1 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/TloMVYsEROWWvZLaTo1A7A/zh-cn_image_0000002802274539.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=B539CBA5D0810D20B6D36BE3F1B4D37FF5CD95BA2D2B45283251E8417B792575)

**Q：HSP模块对外提供的接口中使用了HAP未定义的自定义参数buildProfileFields，导致编译失败，提示"Property 'XX' does not exist on type 'typeof BuildProfile'"，如何解决？**

**A**：解决该问题的两种方法：

1. 在HAP中配置与HSP相同的自定义参数BuildProfileFields。
2. 将与HSP相同的自定义参数buildProfileFields配置到工程级 build-profile.json5 中，这会使HSP中的自定义参数在全局生效。

**Q：编译时标红，原因是使用了自定义参数BuildProfile，编译器提示"Property xxx does not exist on type 'typeof BuildProfile'"，导致构建失败，如何解决？**

**A**：请检查当前模块下的build-profile.json5文件中buildProfileFields内是否已添加所使用的自定义参数，确保该参数已配置在buildProfileFields内。

