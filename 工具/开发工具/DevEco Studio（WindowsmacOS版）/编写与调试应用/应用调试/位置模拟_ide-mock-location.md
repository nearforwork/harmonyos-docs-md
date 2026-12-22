# 位置模拟

从26.0.0版本开始，新增位置模拟能力，帮助开发者调试和测试与地理位置相关的应用功能。

## 使用场景

* 功能测试：验证地图应用、基于位置的推荐服务、签到打卡、天气应用等功能的正确性，确保应用能准确获取和处理位置信息。
* 覆盖边界场景：无需实地前往，即可模拟应用在全球不同城市或地标的表现。例如，测试应用在东京、伦敦等地的本地化内容是否正确。
* 调试问题：复现仅在特定地理位置出现的Bug，便于快速定位和修复问题。

## 使用约束

* 已通过USB或Wi-Fi连接设备，设备系统要求：API 26.0.0及以上版本。
* 设备需要开启[开发者选项](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-developer-mode)。
* 仅支持debug签名的应用，不支持应用市场上架的release签名应用。

## 操作步骤

1. 点击菜单栏**View > Tool Windows > Device File Browser** ，打开Device File Browser。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/l42_x_JKSQmPOk1VVr-mBA/zh-cn_image_0000002810431928.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EB72EB6A33EA8D5EC71EBB0A7B2AA22AF5D5D22445D766264C26AFBC64ADEB9)
2. 点击图示按钮，打开位置模拟窗口。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/8gSHneOYQHCfNRGcbaWuIA/zh-cn_image_0000002810431924.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E296F36D006D59BF688B7EC74B3465860A99F4E28946DD6CD248F8E45A84CD1)

3. 设置位置信息，提供两种模式。
   * **Manual** ：适用于模拟静态位置。手动输入此时所处位置的经度、纬度、海拔以及方位角。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/XBSLGbr_QvyNLGO2MOduLQ/zh-cn_image_0000002838591839.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CD1B12175B8E0B10C64CEA2BDE54110FFCF481193C06FA675A42309EDCE8DAF)
   * **Replay** ：适用于模拟移动轨迹或连续位置变化。点击**Open** 导入本地的GPX文件，设置时间间隔后，点击**Apply** 即可按设定的时间间隔上报GPX文件中的轨迹信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/W5SRK-pmQ9S_oSEVEzhKvg/zh-cn_image_0000002810431926.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C2BECA5D0133527C5E094F15FC5F96D94F6A677E5A65A14EC3793DFCC38E4E8)
4. 如需取消位置模拟能力，将**Virtual location** 去勾选，即可恢复使用设备的真实地理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/bUc2AWJUSL-A4k85fVAN0w/zh-cn_image_0000002838591841.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F063510173D619324D1D90217EF5B2F3BB65F44C1161E5A49991426E137FE743)

