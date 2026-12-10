# 成功案例

## 工具介绍

华为游戏性能调优工具HiSmartPerf依托华为芯片和操作系统的优势，通过工具监测，准确、高效地采集到游戏运行时的CPU、GPU等性能数据，了解游戏的性能状况。您可以使用工具测试特定的游戏场景、固定的游戏环境等，分析问题、调优程序，在游戏优化之后，使用工具再次验证优化收益。

## 案例说明

使用游戏性能调优工具帮助一款即将上线华为游戏中心的新游戏进行性能测试，重点关注在高画质配置下游戏的性能表现，整体性能如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/h0UF7I0CTDWX31cBS-1mcQ/zh-cn_image_0000002348294476.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=72DBCDAEBAE4D92AE2DB354228809F494112A016C16ED4EA2D11474ECB010CBA)

通过FPS发现在某一时段场景下存在掉帧问题：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/T0CoLdFaRg2PYIP1ez4L2A/zh-cn_image_0000002348454252.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1F4861403D5DCF860D5D25A0D13521990452F9DDFDC50F489AF1BA8136F62D1)

GPU频率也在这段时间内达到设备负载峰值：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/z0hyFNqARiW6qDmPLIRhEw/zh-cn_image_0000002348294472.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=C40E05946CE0E69B15267FDF78C46B2776883D50A57F8946BD9B0A44B1366965)

继续跟进GPU counter数据，可以观察到这段时间运行Cycle明显高于其他时段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/WMxPtD4dRGqLbBuibOBQGQ/zh-cn_image_0000002382174673.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=771B723FF46CEA1583E9489922DDD3AACF0D8DDDFF2A7B9434434903B1FF248F)

在GPU counter数据中进一步跟进观察，定位到这段场景下Overdraw过高的问题：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/_su5EGiqR5eKEv0tK55UiQ/zh-cn_image_0000002382054973.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4FF56F23A9A0EE6030688BA921502B5E6F2A913830C5375486A8AC4BCDF8C9D)

继续对该游戏的战斗场景进行测试，整体性能情况如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/pl9OLjiGQf-aQVgHO7Eysw/zh-cn_image_0000002382174677.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC4436866FEFBAD89257C06BC6E655103AA60A03A9CE2256256C028E51113D63)

发现在一段时间后，帧率发生了明显的降低：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/2b6fM7UoTfWcjbsJJlzauw/zh-cn_image_0000002348294468.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2E284BA5EC2AB528239A90DEDCCAD6B8CAE294D848C9A1B6299BE2D1DD420FF)

定位到是由于温度过高引起的温控保护，Soc温度达到了64°C：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/ApCH7dWTSHCVFXSe76Mgmw/zh-cn_image_0000002348454248.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD9F81BA3793E46FCEEAB2B414F224A3046D9C777D5815C47206D8D8DD1616F1)继续查看功耗数据，发现功耗在温控保护前一直处于较高状态，达到了3W：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/DskUQD9fSjC5G95unsRsXA/zh-cn_image_0000002382054969.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE963F3FB12A2CE5BB0D18ACFAA983957FCC6EAE9565C4B959F7AD2770F0C3A4)

进一步跟进其他数据，发现在温控保护前GPU频率也一直处于满负荷状态，具有可进一步优化的空间：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/sf3E1oO9RzmhCOSDX3_-gw/zh-cn_image_0000002348454256.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4022E39AE0EF16C705B1BDD92E172B4BAB876E818E24D01F1FBA7E5371C0F79)

通过游戏性能调优工具，有效地帮助CP定位到游戏在某段场景下Overdraw过高导致的掉帧问题，以及在高画质战斗场景下存在的高GPU负载高功耗问题，帮助CP在游戏上线前针对性地采取优化措施。

