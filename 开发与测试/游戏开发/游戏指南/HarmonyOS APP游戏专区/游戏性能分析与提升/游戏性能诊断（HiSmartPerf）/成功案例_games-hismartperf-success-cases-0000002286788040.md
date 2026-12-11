# 成功案例

## 工具介绍

华为游戏性能调优工具HiSmartPerf依托华为芯片和操作系统的优势，通过工具监测，准确、高效地采集到游戏运行时的CPU、GPU等性能数据，了解游戏的性能状况。您可以使用工具测试特定的游戏场景、固定的游戏环境等，分析问题、调优程序，在游戏优化之后，使用工具再次验证优化收益。

## 案例说明

使用游戏性能调优工具帮助一款即将上线华为游戏中心的新游戏进行性能测试，重点关注在高画质配置下游戏的性能表现，整体性能如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/h0UF7I0CTDWX31cBS-1mcQ/zh-cn_image_0000002348294476.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=AABC3568C7DA12BEEB1B94F453521593A0F1087D639C825396A22554A0AD6873)

通过FPS发现在某一时段场景下存在掉帧问题：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/T0CoLdFaRg2PYIP1ez4L2A/zh-cn_image_0000002348454252.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=639E8C9307A4D3CFF0EBBCAC75F3E15FEA8D058B922082D6C6B82C848A20457A)

GPU频率也在这段时间内达到设备负载峰值：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/z0hyFNqARiW6qDmPLIRhEw/zh-cn_image_0000002348294472.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B67001410B19D4225DD870D5B0DEE4F21B497879DEEEE3F269D3DEB001C1A6C)

继续跟进GPU counter数据，可以观察到这段时间运行Cycle明显高于其他时段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/WMxPtD4dRGqLbBuibOBQGQ/zh-cn_image_0000002382174673.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=29A14DD84E411338BB7688BC507A5991A9846401401D48159A5A13AE2803C57B)

在GPU counter数据中进一步跟进观察，定位到这段场景下Overdraw过高的问题：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/_su5EGiqR5eKEv0tK55UiQ/zh-cn_image_0000002382054973.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A89C433AEB6073E7A1C8018B86DBFEA5F19345C0265477DAA03C5A48C82B004)

继续对该游戏的战斗场景进行测试，整体性能情况如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/pl9OLjiGQf-aQVgHO7Eysw/zh-cn_image_0000002382174677.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ADE7A9B09E73786563BEBD233F4EA4A699C7CF62E6C9478753945B459A44247)

发现在一段时间后，帧率发生了明显的降低：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/2b6fM7UoTfWcjbsJJlzauw/zh-cn_image_0000002348294468.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=8287C33BD0784A0B394974D26677C86B6E3FB1EC2A5C96E7BB52A300936529C9)

定位到是由于温度过高引起的温控保护，Soc温度达到了64°C：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/ApCH7dWTSHCVFXSe76Mgmw/zh-cn_image_0000002348454248.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A1E64BE71090D1908F1F8B37D609311D16EFC4D1676FEBD0395862CC507D8D3)继续查看功耗数据，发现功耗在温控保护前一直处于较高状态，达到了3W：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/DskUQD9fSjC5G95unsRsXA/zh-cn_image_0000002382054969.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9D7E66DBB7DF68ABE8C0A033F9759B37B2D5A0EE2738DEAD209BBBA72A6CEBF)

进一步跟进其他数据，发现在温控保护前GPU频率也一直处于满负荷状态，具有可进一步优化的空间：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/sf3E1oO9RzmhCOSDX3_-gw/zh-cn_image_0000002348454256.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9E83132ED37387AE373F3854BBE2C8026828CEDFDEE5F3C7D9266B4433BCC1D)

通过游戏性能调优工具，有效地帮助CP定位到游戏在某段场景下Overdraw过高导致的掉帧问题，以及在高画质战斗场景下存在的高GPU负载高功耗问题，帮助CP在游戏上线前针对性地采取优化措施。

