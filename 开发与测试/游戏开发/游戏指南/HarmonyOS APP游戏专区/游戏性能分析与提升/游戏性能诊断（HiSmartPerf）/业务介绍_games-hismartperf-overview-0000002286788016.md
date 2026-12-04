# 业务介绍

|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-|
|随着手机游戏的大规模发展，企业越来越关注应用的质量和性能，存在性能隐患的游戏对日活、留存会产生较严重的影响，对此，华为推出了游戏性能调优工具。工具依托华为在操作系统的技术积累，具备HarmonyOS 5.0及以上、HarmonyOS 3.1/4.0及以下、Android、快游戏平台性能的测试、分析能力，可通过工具监测，准确、高效地采集到游戏运行时的CPU、GPU等性能数据，了解游戏的性能状况。您可以使用工具测试游戏、查看报告、分析问题、调优程序，在游戏优化之后，使用工具再次验证优化收益。| |

## 平台支持说明

|平台|是否已支持|
|:-------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|HarmonyOS 5.0及以上|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/mYeQSSsxQcWh_RkXQi5SZA/zh-cn_image_0000002382054597.png?HW-CC-KV=V1&HW-CC-Date=20261112T012630Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BAA930D3B07EF2848BD9304CA4CDE7B47CF8DDA88E96B8DC827F88DD809E636)|
|HarmonyOS 3.1/4.0及以下|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/ehz33EcNThiy8mMa4umvmw/zh-cn_image_0000002382054593.png?HW-CC-KV=V1&HW-CC-Date=20261112T012630Z&HW-CC-Expire=31536000000&HW-CC-Sign=18E310D3A48900079F7EC65EEC368EA062457FABC044444E046EF1C73D430AE5)|
|Android|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/NDGF0b4uSRa33ZFa_LU4jA/zh-cn_image_0000002348294104.png?HW-CC-KV=V1&HW-CC-Date=20261112T012630Z&HW-CC-Expire=31536000000&HW-CC-Sign=720D5DC6A0C7C5FE7E7A569D513AEAB5457A50F9ABD3F371671B40DE6BDE064C)|
|iOS|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/w78V78XXSbeP-NjFUPKEDQ/zh-cn_image_0000002382174297.png?HW-CC-KV=V1&HW-CC-Date=20261112T012630Z&HW-CC-Expire=31536000000&HW-CC-Sign=78FF163D98F257DFE5961E81050F22EF0C3303137A4136C96E07C07590AC50BD)|
|快游戏/微信小游戏|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/D4fjQwvsSJKRj7YN6chUGA/zh-cn_image_0000002348294108.png?HW-CC-KV=V1&HW-CC-Date=20261112T012630Z&HW-CC-Expire=31536000000&HW-CC-Sign=F85DE434C831B518F2853DE5EC68A052F5B569A1B4C6A6FF225F07507E955B66)|

## 主要功能

|主要功能|功能描述|
|:-----|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|游戏性能测试|准确、高效、全面地采集系统、CPU以及GPU的性能数据，帮助您深度分析游戏的性能情况。 > 说明 > 游戏性能调优服务还提供了HiSmartPerf-Device工具，支持在手机/平板上简单、快捷地采集FPS、功耗、温度、负载等基础性能数据，帮助您快速了解游戏的性能情况，详情请参见[Device](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-device-0000002286844738)。|
|其他功能|* [整机测试](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-systemtest-0000002286788036)：提供RS树可视化展示、多应用内存数据测试和设备日志查看工具。 * [其他工具](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-others-0000002321517305)：提供Graphics Profiler等辅助工具，可方便您进一步问题定位与应用调试。|

## 实现流程

### Editor

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/whBjW3xWQIqHB4aOCZL-6A/zh-cn_image_0000002348453888.png?HW-CC-KV=V1&HW-CC-Date=20261112T012630Z&HW-CC-Expire=31536000000&HW-CC-Sign=A564E468D331FAC8D3E3B62D630D51E8E54AC083A391CDD751C5EAAF92C69AAC)

|操作步骤|说明|
|:----------------------------------------------------------------------------------------------------------------|:--------------------------|
|[准备工作](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-preparation-0000002286788020)|提前做好注册开发者账号、安装工具等准备工作。|
|[设置采集要求](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-setting-0000002321517289)|在游戏性能调优工具中设置采集参数。|
|[采集性能数据](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-collection-0000002321404205)|根据设置的采集参数，在游戏性能调优工具中采集性能数据。|
|[分析性能数据](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-management-0000002286844722)|解读测试报告中的性能数据。|

### Device

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/nCTXRyYrQOyOeEzLTOICgQ/zh-cn_image_0000002348453884.png?HW-CC-KV=V1&HW-CC-Date=20261112T012630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A2FA2DDBDC65AA280A9AE00378E9690CAA4AE82F3EDD935405EF188FFD9EBDD)

|操作步骤|说明|
|:-----|:--------------------------|
|设置采集要求|在游戏性能调优工具中设置采集参数。|
|采集性能数据|根据设置的采集参数，在游戏性能调优工具中采集性能数据。|
|分析性能数据|解读测试报告中的性能数据。|

## 如何收费

免费。

