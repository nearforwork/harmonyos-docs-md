# 成功案例

## 工具介绍

华为游戏性能调优工具HiSmartPerf依托华为芯片和操作系统的优势，通过工具监测，准确、高效地采集到游戏运行时的CPU、GPU等性能数据，了解游戏的性能状况。您可以使用工具测试特定的游戏场景、固定的游戏环境等，分析问题、调优程序，在游戏优化之后，使用工具再次验证优化收益。

## 案例说明

使用游戏性能调优工具帮助一款即将上线华为游戏中心的新游戏进行性能测试，重点关注在高画质配置下游戏的性能表现，整体性能如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/h0UF7I0CTDWX31cBS-1mcQ/zh-cn_image_0000002348294476.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D8B0EDE29A75376281328E139A1C3C96EB57E0B5733E3CF94F196A94B830ED6)

通过FPS发现在某一时段场景下存在掉帧问题：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/T0CoLdFaRg2PYIP1ez4L2A/zh-cn_image_0000002348454252.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=960F7E5788E1AC7764CA5B5C8D9D4BB8AFF33951702030E343FBFC82235B33FA)

GPU频率也在这段时间内达到设备负载峰值：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/z0hyFNqARiW6qDmPLIRhEw/zh-cn_image_0000002348294472.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=803AFAA5C35B73BFA608BB26D863B1907E6D127C4C9D6B6FDC02CCB3A02BAC1E)

继续跟进GPU counter数据，可以观察到这段时间运行Cycle明显高于其他时段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/WMxPtD4dRGqLbBuibOBQGQ/zh-cn_image_0000002382174673.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=9522B0D3433A2B889B0DD08B24F05D5C70427E961DD44836130F9B8318B861A7)

在GPU counter数据中进一步跟进观察，定位到这段场景下Overdraw过高的问题：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/_su5EGiqR5eKEv0tK55UiQ/zh-cn_image_0000002382054973.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBBC3C66FCC23B7EBC7F04E5D1AD4C4B944F74A9AF950EE6A7ED0E526451D34E)

继续对该游戏的战斗场景进行测试，整体性能情况如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/pl9OLjiGQf-aQVgHO7Eysw/zh-cn_image_0000002382174677.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FDA50908B228A5C9D424D56B265FB624AF949D2C64E9BE2C9AA33CF86FA7FB0)

发现在一段时间后，帧率发生了明显的降低：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/2b6fM7UoTfWcjbsJJlzauw/zh-cn_image_0000002348294468.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=35355A975EA421F943F31EC327F7BE2C94309A7567E8E85E48642B2C0BF3AFD1)

定位到是由于温度过高引起的温控保护，Soc温度达到了64°C：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/ApCH7dWTSHCVFXSe76Mgmw/zh-cn_image_0000002348454248.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=DABCD9AEB431F2E408D15BE8ECF4253A80EDCEC8C0F74E0EE2963F16D28456EE)继续查看功耗数据，发现功耗在温控保护前一直处于较高状态，达到了3W：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/DskUQD9fSjC5G95unsRsXA/zh-cn_image_0000002382054969.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=76E81DFF207A6652C0A5CDB017981ED580C580EEBA42A72B0B6A1267BE0E9790)

进一步跟进其他数据，发现在温控保护前GPU频率也一直处于满负荷状态，具有可进一步优化的空间：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/sf3E1oO9RzmhCOSDX3_-gw/zh-cn_image_0000002348454256.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B90A96796ACDCA846630E81096B7FF538F25EE2CBE1F2F0FD1774E5936D9E7BC)

通过游戏性能调优工具，有效地帮助CP定位到游戏在某段场景下Overdraw过高导致的掉帧问题，以及在高画质战斗场景下存在的高GPU负载高功耗问题，帮助CP在游戏上线前针对性地采取优化措施。

