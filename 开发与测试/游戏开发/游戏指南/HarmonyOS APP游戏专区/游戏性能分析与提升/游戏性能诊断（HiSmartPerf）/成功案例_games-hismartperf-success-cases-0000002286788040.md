# 成功案例

## 工具介绍

华为游戏性能调优工具HiSmartPerf依托华为芯片和操作系统的优势，通过工具监测，准确、高效地采集到游戏运行时的CPU、GPU等性能数据，了解游戏的性能状况。您可以使用工具测试特定的游戏场景、固定的游戏环境等，分析问题、调优程序，在游戏优化之后，使用工具再次验证优化收益。

## 案例说明

使用游戏性能调优工具帮助一款即将上线华为游戏中心的新游戏进行性能测试，重点关注在高画质配置下游戏的性能表现，整体性能如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/h0UF7I0CTDWX31cBS-1mcQ/zh-cn_image_0000002348294476.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBCAC656A90DF5558946B5B287FC867C11B7395F8EEA59555C8D49D854D56C04)

通过FPS发现在某一时段场景下存在掉帧问题：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/T0CoLdFaRg2PYIP1ez4L2A/zh-cn_image_0000002348454252.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD1C152FAAC4B6324C0EECD64A866BB144BC5F44BC39382607A759DD335940C9)

GPU频率也在这段时间内达到设备负载峰值：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/z0hyFNqARiW6qDmPLIRhEw/zh-cn_image_0000002348294472.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDEFDBCF66EE4FBD4B70A031A8AE6982FD33BD3C9E39457CBD27A8A18C41F4F7)

继续跟进GPU counter数据，可以观察到这段时间运行Cycle明显高于其他时段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/WMxPtD4dRGqLbBuibOBQGQ/zh-cn_image_0000002382174673.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=03D417CFCC0483DF88294AD4D8608CC5D6CFCC8B2089B919029895473E887910)

在GPU counter数据中进一步跟进观察，定位到这段场景下Overdraw过高的问题：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/_su5EGiqR5eKEv0tK55UiQ/zh-cn_image_0000002382054973.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF123DA4EAEC01F3C0AE8DB6E1294DDA5484B333850CDD905FB4EC3D591A92E2)

继续对该游戏的战斗场景进行测试，整体性能情况如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/pl9OLjiGQf-aQVgHO7Eysw/zh-cn_image_0000002382174677.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7BF18C0864E2C6343915CC0C40B9703C2C5F2F57F424AF281AC35BE0AE4FEC9)

发现在一段时间后，帧率发生了明显的降低：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/2b6fM7UoTfWcjbsJJlzauw/zh-cn_image_0000002348294468.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=26BCC52B54CEB7BB35AD1B30C765B8458BF5301D2DCAB8D5AFAE342B48E08972)

定位到是由于温度过高引起的温控保护，Soc温度达到了64°C：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/ApCH7dWTSHCVFXSe76Mgmw/zh-cn_image_0000002348454248.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=D66BC1F654A69BFDDAE3F97AC37D20788FCDC62E5AFEE3A83A2FC3E0454E05FA)继续查看功耗数据，发现功耗在温控保护前一直处于较高状态，达到了3W：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/DskUQD9fSjC5G95unsRsXA/zh-cn_image_0000002382054969.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=840A770FDF063277F9379C0844C94677C318E2A4B667CA27D08ABB95E25B3EBF)

进一步跟进其他数据，发现在温控保护前GPU频率也一直处于满负荷状态，具有可进一步优化的空间：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/sf3E1oO9RzmhCOSDX3_-gw/zh-cn_image_0000002348454256.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9865BF7337C4F8119D08B80BD343CD9D6FD6118A24020DCE24E492F0334C311)

通过游戏性能调优工具，有效地帮助CP定位到游戏在某段场景下Overdraw过高导致的掉帧问题，以及在高画质战斗场景下存在的高GPU负载高功耗问题，帮助CP在游戏上线前针对性地采取优化措施。

