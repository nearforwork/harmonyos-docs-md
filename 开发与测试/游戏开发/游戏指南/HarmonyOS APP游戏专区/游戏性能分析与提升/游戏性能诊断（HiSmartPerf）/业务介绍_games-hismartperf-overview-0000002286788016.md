# 业务介绍

|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-|
|随着手机游戏的大规模发展，企业越来越关注应用的质量和性能，存在性能隐患的游戏对日活、留存会产生较严重的影响，对此，华为推出了游戏性能调优工具。工具依托华为在操作系统的技术积累，具备HarmonyOS 5.0及以上、HarmonyOS 3.1/4.0及以下、Android、快游戏平台性能的测试、分析能力，可通过工具监测，准确、高效地采集到游戏运行时的CPU、GPU等性能数据，了解游戏的性能状况。您可以使用工具测试游戏、查看报告、分析问题、调优程序，在游戏优化之后，使用工具再次验证优化收益。| |

## 平台支持说明

|平台|是否已支持|
|:-------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|HarmonyOS 5.0及以上|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/mYeQSSsxQcWh_RkXQi5SZA/zh-cn_image_0000002382054597.png?HW-CC-KV=V1&HW-CC-Date=20261228T014031Z&HW-CC-Expire=31536000000&HW-CC-Sign=7275CFB8ED5830B67435752DA1C70D70391DD0FB56B916315711239D168D42D8)|
|HarmonyOS 3.1/4.0及以下|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/ehz33EcNThiy8mMa4umvmw/zh-cn_image_0000002382054593.png?HW-CC-KV=V1&HW-CC-Date=20261228T014031Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C085447966F0F032CE8DE642337A5DDAEA2297507C1281D019FDEF4BF92C9EA)|
|Android|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/NDGF0b4uSRa33ZFa_LU4jA/zh-cn_image_0000002348294104.png?HW-CC-KV=V1&HW-CC-Date=20261228T014031Z&HW-CC-Expire=31536000000&HW-CC-Sign=70441908F61A12676611625A8744BA1701D14278B61BF23FDF9A0251275FAC30)|
|iOS|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/w78V78XXSbeP-NjFUPKEDQ/zh-cn_image_0000002382174297.png?HW-CC-KV=V1&HW-CC-Date=20261228T014031Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2F25BBEB93743CF815D3B14F470E1703E77FF4E75AFF2FCAC9B6E6630873EC4)|
|快游戏/微信小游戏|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/D4fjQwvsSJKRj7YN6chUGA/zh-cn_image_0000002348294108.png?HW-CC-KV=V1&HW-CC-Date=20261228T014031Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7C4589F3E8973EA9426AF91BE180A0A57440ACC250A47F1E18B7DD04429F805)|

## 主要功能

|主要功能|功能描述|
|:-----|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|游戏性能测试|准确、高效、全面地采集系统、CPU以及GPU的性能数据，帮助您深度分析游戏的性能情况。 > 说明 > 游戏性能调优服务还提供了HiSmartPerf-Device工具，支持在手机/平板上简单、快捷地采集FPS、功耗、温度、负载等基础性能数据，帮助您快速了解游戏的性能情况，详情请参见[Device](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-device-0000002286844738)。|
|其他功能|* [整机测试](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-systemtest-0000002286788036)：提供RS树可视化展示、多应用内存数据测试和设备日志查看工具。 * [其他工具](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-others-0000002321517305)：提供Graphics Profiler等辅助工具，可方便您进一步问题定位与应用调试。|

## 实现流程

### Editor

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/whBjW3xWQIqHB4aOCZL-6A/zh-cn_image_0000002348453888.png?HW-CC-KV=V1&HW-CC-Date=20261228T014031Z&HW-CC-Expire=31536000000&HW-CC-Sign=069ADE21F6FD444B40B2915BFA0571E55C735B1F62FDAA7F8619AF3274422D08)

|操作步骤|说明|
|:----------------------------------------------------------------------------------------------------------------|:--------------------------|
|[准备工作](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-preparation-0000002286788020)|提前做好注册开发者账号、安装工具等准备工作。|
|[设置采集要求](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-setting-0000002321517289)|在游戏性能调优工具中设置采集参数。|
|[采集性能数据](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-collection-0000002321404205)|根据设置的采集参数，在游戏性能调优工具中采集性能数据。|
|[分析性能数据](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-management-0000002286844722)|解读测试报告中的性能数据。|

### Device

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/nCTXRyYrQOyOeEzLTOICgQ/zh-cn_image_0000002348453884.png?HW-CC-KV=V1&HW-CC-Date=20261228T014031Z&HW-CC-Expire=31536000000&HW-CC-Sign=F84FA8AC94ADE6C410428D1DAE5A47A9FF8F590CB81381FA1CE0BC823E7CA823)

|操作步骤|说明|
|:-----|:--------------------------|
|设置采集要求|在游戏性能调优工具中设置采集参数。|
|采集性能数据|根据设置的采集参数，在游戏性能调优工具中采集性能数据。|
|分析性能数据|解读测试报告中的性能数据。|

## 如何收费

免费。

