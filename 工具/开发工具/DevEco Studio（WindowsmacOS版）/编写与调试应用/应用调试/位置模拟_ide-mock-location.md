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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/exPwOyaGT2e5eD8ZbC0cMg/zh-cn_image_0000002792863358.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=5890A3B2CB09B617819B2938C8F1950FB7D311467897D5753FDC01DD8A086BEF)
2. 点击图示按钮，打开位置模拟窗口。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/oK7f1p8ITzix1dQ-z5YJMQ/zh-cn_image_0000002792863356.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=F14E65CE098E9E958BC734CFF35EB2F3F1143D8B592D0F0677B530E7256F473E)

3. 设置位置信息，提供两种模式。
   * **Manual** ：适用于模拟静态位置。手动输入此时所处位置的经度、纬度、海拔以及方位角。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/bjxhBZcCQAWKjNvh-VcFpQ/zh-cn_image_0000002821823263.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=188F8FDC5E016AA206EE525056C3EBCD0119FE9AF2F15E69CB6CA9871873AA02)
   * **Replay** ：适用于模拟移动轨迹或连续位置变化。点击**Open** 导入本地的GPX文件，设置时间间隔后，点击**Apply** 即可按设定的时间间隔上报GPX文件中的轨迹信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/HHQ-nBKXRgKS_ZozPGWDpA/zh-cn_image_0000002821743263.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C67F5CF7C2E7524DF44A0425EB3851B165D7696EA405200EBE256DFF262B594)
4. 如需取消位置模拟能力，将**Virtual location** 去勾选，即可恢复使用设备的真实地理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/NxjS4AVZSL2j0ImzuoaIxA/zh-cn_image_0000002793023318.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B1E84FFF2D3048AFC8A0F7EF5696328C5C5321E01C9E0D06309F9CBF92A373E)

