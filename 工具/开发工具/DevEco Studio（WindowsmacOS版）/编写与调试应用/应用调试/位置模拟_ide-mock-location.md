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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/DNuUWW9jT7yEcV3vlSeR7Q/zh-cn_image_0000002792863358.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=86786D3AA16319D3C57CBFF9AC4B2D5A8F95BA1447D9D696332EA7744D18427A)
2. 点击图示按钮，打开位置模拟窗口。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/RTn-pG2yS7m0TqhmXDzwsw/zh-cn_image_0000002792863356.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=89BF5E070F932D19134B6E936124CE0E6C1B4B24684D308825BF22547E79EC1D)

3. 设置位置信息，提供两种模式。
   * **Manual** ：适用于模拟静态位置。手动输入此时所处位置的经度、纬度、海拔以及方位角。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/euD-IL-4SnCnpwS4UV5GiQ/zh-cn_image_0000002821823263.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCBCA27128D0B3B2B7AF43F3F85386CF73BE1CD481FE5C4073570C9EA0A08668)
   * **Replay** ：适用于模拟移动轨迹或连续位置变化。点击**Open** 导入本地的GPX文件，设置时间间隔后，点击**Apply** 即可按设定的时间间隔上报GPX文件中的轨迹信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/E3W2XbrnQPO0pSx1KVLEjA/zh-cn_image_0000002821743263.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FD302051BC248F5A0C9D83BB07AC58B75BED90A3204EA08C0CE4F3980ACDF42)
4. 如需取消位置模拟能力，将**Virtual location** 去勾选，即可恢复使用设备的真实地理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/J59DCuxmSIG3pB4VTTAJaA/zh-cn_image_0000002793023318.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=26784365169781E1E727D91517C044E7265F8CF12065B7448453B38FB8FF29B1)

