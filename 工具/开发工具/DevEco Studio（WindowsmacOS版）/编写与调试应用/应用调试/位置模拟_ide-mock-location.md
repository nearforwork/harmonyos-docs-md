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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/KapbLpgLT_iIGDdogUtFdg/zh-cn_image_0000002792863358.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EA704F09C5857C7DBD0F5339E95EAF67CE2F167927E21DF05D259E370ADFC0C)
2. 点击图示按钮，打开位置模拟窗口。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/u9oG_BezQaui6hbvRtUlFw/zh-cn_image_0000002792863356.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=973B03312CD61F7439B099EFF7E381FF9F54636D4B11B67C8DDB48A144D34C94)

3. 设置位置信息，提供两种模式。
   * **Manual** ：适用于模拟静态位置。手动输入此时所处位置的经度、纬度、海拔以及方位角。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/unFe37PIRIOCOoQmBmfxMg/zh-cn_image_0000002821823263.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D79CA6B25C0CA3EE838F99DE4FD87FC1ABAB0AEAB725C967346EBE5AB66147E)
   * **Replay** ：适用于模拟移动轨迹或连续位置变化。点击**Open** 导入本地的GPX文件，设置时间间隔后，点击**Apply** 即可按设定的时间间隔上报GPX文件中的轨迹信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/EN6AfjM7SemKb1t3hWhUdg/zh-cn_image_0000002821743263.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=115411B964E5968E85D9DF9BD789CBCD9B480B83C7F450BE1EA4B2E43B64B4A4)
4. 如需取消位置模拟能力，将**Virtual location** 去勾选，即可恢复使用设备的真实地理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/4lY_G0PSS-6XYgOH181RXQ/zh-cn_image_0000002793023318.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=42CD319A60531AFF6909217D5B1CDBAFD0597FDB4BE5C764C1C8528CCDDBAB5B)

