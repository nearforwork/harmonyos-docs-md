# 智慧多窗简介

智慧多窗是一种多任务处理解决方案，它允许用户在同一时间、同一屏幕上以悬浮窗、分屏或全景多窗的方式同时运行多个应用窗口。在智慧多窗的显示模式下，用户可以根据自己的需求，合理安排应用窗口的位置和大小。

## 悬浮窗

悬浮窗是一种在设备屏幕上悬浮的非全屏应用窗口。一般用于在已有全屏任务运行的基础上，临时处理另一个任务，或短时间多任务并行使用。如浏览网页的同时回复消息。

针对手机，一个屏幕内最多支持显示一个悬浮窗；在折叠屏手机展开态、平板类设备上，一个屏幕内最多支持显示两个悬浮窗。在超出悬浮窗显示最大个数限制时，打开新的悬浮窗会替换未操作时长最久的悬浮窗。

### 悬浮窗的类型

**悬浮窗的常见类型主要分为如下两种：**

* 竖向悬浮窗：一般用于新闻资讯、社交以及购物类应用等场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/pkJlF7gjS2CvTcJls_YktQ/zh-cn_image_0000002838483887.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=D989DF32EC04DC4A5C8727EBA344D1F85B65FAA0CDC91B9849E95C11E87D21D8)
* 横向悬浮窗：主要用于横向游戏和视频全屏播放的场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/Ybpm_O0LSBWlTl1olYWPAQ/zh-cn_image_0000002810363960.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FCD69F4C5F0259B8D60B7D277F3663CE9EA2CF5FFDAEBFECE159558399FC811)

### 悬浮窗的触发及恢复方式

**悬浮窗的触发方式有以下几种：**

* 手势触发：应用全屏时从屏幕底部向上滑至右上方热区，松手后可开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/D3m6nvSZSHOFTxvLNUblUA/zh-cn_image_0000002838523857.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F909E1F8FBC29C6D91E658DC4F971B53FC308E665765C35D1CF65F0438395E2)
* 通知消息下拉触发：在系统接收到通知消息未收起时，可直接下拉此通知消息开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/HNZ2D8CQQUm0jR2EEi1ntA/zh-cn_image_0000002810523956.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=537D125D77DA0753CF62FD6950904CD27F038DA0ED5263FE86A5BD4EB306433F)
* 侧边Dock触发：侧滑调出侧边Dock栏，点击Dock上的应用，支持悬浮窗的应用以悬浮窗模式开启。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/3Oy-VbQyTmikZt-LW4BXVQ/zh-cn_image_0000002838483889.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2420DF2A55705BA265CD1110F9D768B3D0781D861E496AF6505D3FBF6B9184B)
* 分屏切换悬浮窗，支持以下两种方式：

  * 分屏时，按住分屏应用顶部横条，拖拽到相应的热区，应用从分屏切换到悬浮窗模式。
  * 分屏时，点击顶部横条显示菜单，点击切换悬浮窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/3SNbjIQmTh6oPvgs0qdPbg/zh-cn_image_0000002810363962.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=1726582B2ED4F8E0AD6B3731730CE27E36F3D055F32E6CD91774CA79C4B195FF)

**悬浮窗的恢复方式主要有以下两种：**

* 多任务中心中恢复：对于已开启悬浮窗模式的应用，在进入多任务中心时，悬浮窗应用同全屏应用一起显示在多任务中心，用户选择点击悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ji7P43WkTbqywxJVYRlHJw/zh-cn_image_0000002838523859.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=69B20C1CBF7CCF9302B793AF5101E03F26A07AED7006E4769E06A68C18CBEB36)
* 侧边条恢复：对于已开启悬浮窗模式的应用，其最小化后会暂存在屏幕上的侧边条中，点击或者长按侧边条可展开任务选择界面，选择点击侧边条中悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/taWOAfvbTJGkiDbGVL8JWQ/zh-cn_image_0000002810523958.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BA535EB30B8E8C624DE0E7681BCDAC3303F1C0CA7D9A3F483EF1E4C342486B0)

### 适配注意事项

* 针对在Tablet设备上运行的PC应用，不支持悬浮窗。

  当应用[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/module-configuration-file)中的设备类型[deviceTypes标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#devicetypes标签)包含"2in1"且不包含"phone"时，系统判定其为PC应用。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-i#windowlimits11)约束。

## 分屏

分屏一般用于两个应用长时间并行使用的场景。例如：边看购物攻略边浏览商品；边看视频边玩游戏；看学习类视频的同时做笔记等。

### 分屏的触发方式

* 分屏通过手势触发：应用全屏时，从屏幕底部向上滑至左上方热区，进入待分屏状态，点击桌面另一个支持分屏的应用图标或卡片，可形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/S71sCIVcR22GWveK81Vm_g/zh-cn_image_0000002838483891.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=405F6CE459ED6D08E5E3E99042F66245497227008B5B9A0352CA0F116B0488C9)
* 应用自主启动分屏：除了通过手势触发分屏之外，应用可以自主选择启动分屏，具体步骤可见[应用内分屏](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-support#应用内分屏)。

* 侧边Dock栏触发：长按Dock栏中的应用图标并拖出，和前台支持分屏的全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/RZlzsZjURh6OvFPt6By_xA/zh-cn_image_0000002810363964.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=203C29E0CFAD2C7ECF1C078075C10526AC9A28B29B16DD67B5060546C0676614)
* 悬浮窗切分屏：按住悬浮窗顶部横条，拖到相应热区，悬浮窗和前台全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/U3zK30g5SoqR35nuaWLU-Q/zh-cn_image_0000002838523861.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=602719827715E337FDD72AD39847091D555E048F09D7A9E4E23FB83F3264EE88)

### 适配注意事项

* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-i#windowlimits11)约束。

## 全景多窗

从HarmonyOS 5.0.1开始，折叠机、部分Tablet设备支持全景多窗。

全景多窗旨在帮助用户在折叠机设备展开态时高效处理多个任务。通过全景多窗，用户可以突破物理屏幕的围墙，实现在同一屏幕上同时运行多个应用，并在这些应用之间快速切换。

全景多窗在折叠机设备上最多可支持三个窗口同时运行（部分Tablet设备最多可支持四个窗口）。

### 全景多窗的样式

目前全景多窗在双折叠设备上支持小窗口与大窗口两个档位显示，在三折叠与Tablet设备上支持小窗口、中窗口、大窗口三个档位显示，且窗口的档位与位置支持调节。

* 双折叠设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/SIctsD5BQ-6cPdmSWlAqWw/zh-cn_image_0000002810523960.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F48D3BA11591332477A663892ADC9619D9DF5E14A0AE469FB43D61335CD0FF8)
* 三折叠与Tablet设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/itK1ja_wQQG4yCYiTdCfiQ/zh-cn_image_0000002838483893.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=87B209A6D25C83CEA77338E6499985F57AA39CDCE783F2711E7CC296A419E276)
* 窗口状态分为平铺和侧身两种状态：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/wRrmL8ZCR36Iu_yzVcL0lw/zh-cn_image_0000002810363966.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=780A9A3B0B8F49D39CB5591BDB9B5AE80F8DFB085E9FF238C008BE31A18758CA)

### 全景多窗的进入方式

* 全景多窗通过手势触发：

  应用全屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/8wZTcEn4SXSSNMJwRQKQ0A/zh-cn_image_0000002838523863.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C116ED4295906C8599799D78E09DD2A4E4B90C4F6C82630C42312EA84961C79)

  应用分屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/2Ct1EQ_7QZuij1hRLMIYMA/zh-cn_image_0000002810523962.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=18DB91729049341BC53415AB347173B8015C801AA4A46618915161677052D5BB)

  应用分屏时，从屏幕底部向上滑至左上方热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成三小窗全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/gcvr6PH1TrqbrS6JNycSXQ/zh-cn_image_0000002838483895.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=43CDC9A81CA858BCC445FF499ECBFED3B8A349467485C519BC2742AD9ADB02B7)
* 全景多窗通过顶部横条触发：

  应用全屏时，点击全屏应用顶部横条，选择"全景多窗"，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/aqEjCvGGQQ6IC1JloaCHsw/zh-cn_image_0000002810363968.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=C81CB066563E77D04B248D90993B2FF291C0DD2C72183604621E0FB99FE84A4B)

  应用分屏时，点击分屏应用顶部横条，选择"增加窗口"，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/W4TegysISNmzk3kN0P18Gw/zh-cn_image_0000002838523865.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=83664CDB645CF706896993F64864D7FC497CE2B238E9A36DA4331D130A20B8C6)
* 全景多窗通过分屏拖拽触发：应用分屏时，调节分屏比例到相应热区，进入全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/RJMa-i4TR9qA4Tsv01d1tA/zh-cn_image_0000002810523964.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEA66AA29B73A374E425455E3EAE20B87B4F10C0943B30449EDFC0B45797FDC0)

### 适配注意事项

* 全景多窗侧身窗口为不可见窗口，可以通过监听[on('windowVisibilityChange')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#onwindowvisibilitychange11)感知应用是否处于侧身。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-i#windowlimits11)约束。
* 在Tablet设备上，全景多窗不支持模拟器。

