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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/TK0Ro0iUSd2OQfVfwTiCAA/zh-cn_image_0000002792863358.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=5574DAA2D659BBDC518CEA63D350BC6B288418D657ECF004DFFCE43E500D2A1E)
2. 点击图示按钮，打开位置模拟窗口。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/jstanbjuTuC03rnzSL7VBQ/zh-cn_image_0000002792863356.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B5839DE22EF4BF603E404418A87E3F2D4531665C67099F4922B8F9EE3B5AAC4)

3. 设置位置信息，提供两种模式。
   * **Manual** ：适用于模拟静态位置。手动输入此时所处位置的经度、纬度、海拔以及方位角。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/0J_qE-_tTwGiTIqnAqQxig/zh-cn_image_0000002821823263.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=45D5143ECC023A89C24D19B11FF08CE2339139B2F9DF685295A0AF7985D8EDF5)
   * **Replay** ：适用于模拟移动轨迹或连续位置变化。点击**Open** 导入本地的GPX文件，设置时间间隔后，点击**Apply** 即可按设定的时间间隔上报GPX文件中的轨迹信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/Ao1Lw5o6TuWsOaBmhzh_Ng/zh-cn_image_0000002821743263.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F175D3D25BEA41DBADFB1F3E3B3F9EC96E21B01AEE4CF9FBF8ACBEB9CF01A0A1)
4. 如需取消位置模拟能力，将**Virtual location** 去勾选，即可恢复使用设备的真实地理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/DcSGusITSyu--lOYT1Bx7A/zh-cn_image_0000002793023318.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3DE8081E1A6B7B308BA5955063A1BFDFA55046EF76160F48CE4D991FA3FE48A)

