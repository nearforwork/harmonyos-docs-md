# 智慧多窗简介

智慧多窗是一种多任务处理解决方案，它允许用户在同一时间、同一屏幕上以悬浮窗、分屏或全景多窗的方式同时运行多个应用窗口。在智慧多窗的显示模式下，用户可以根据自己的需求，合理安排应用窗口的位置和大小。

## 悬浮窗

悬浮窗是一种在设备屏幕上悬浮的非全屏应用窗口。一般用于在已有全屏任务运行的基础上，临时处理另一个任务，或短时间多任务并行使用。如浏览网页的同时回复消息。

针对手机，一个屏幕内最多支持显示一个悬浮窗；在折叠屏手机展开态、平板类设备上，一个屏幕内最多支持显示两个悬浮窗。在超出悬浮窗显示最大个数限制时，打开新的悬浮窗会替换未操作时长最久的悬浮窗。

### 悬浮窗的类型

**悬浮窗的常见类型主要分为如下两种：**

* 竖向悬浮窗：一般用于新闻资讯、社交以及购物类应用等场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/HO7F6cQ5R4qCORl0yC9bsg/zh-cn_image_0000002840744949.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=F936C9122D1E442D667200C1C63E27AF60623E1F83D9613AE66A23463DBFF1F6)
* 横向悬浮窗：主要用于横向游戏和视频全屏播放的场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/4gtWvPa4R2KMlrglyUVsXA/zh-cn_image_0000002840624957.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=10E07259E0CCFD23EA7DE179E2736DA4AC09E108E5BD985BCF1F36D8803A1E39)

### 悬浮窗的触发及恢复方式

**悬浮窗的触发方式有以下几种：**

* 手势触发：应用全屏时从屏幕底部向上滑至右上方热区，松手后可开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/N85OqPnYRjOR_cgi5A74zg/zh-cn_image_0000002812585104.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9BE6394903BE745BF89E11693203331180E527F51BC67E868CB0BE8B26B2F3C)
* 通知消息下拉触发：在系统接收到通知消息未收起时，可直接下拉此通知消息开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/tg177RHkQSqEB1Zz6ezj-g/zh-cn_image_0000002812745106.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=64A16516334CF1A355A720B6C1758811D142799EE4611B3B2A314D5BC60BF02B)
* 侧边Dock触发：侧滑调出侧边Dock栏，点击Dock上的应用，支持悬浮窗的应用以悬浮窗模式开启。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/hi29ilSMQfa_Eim3SU1z5A/zh-cn_image_0000002840744951.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ECBCABF1685D0B6790785B2EF87AB97E776760FB85956E2A3FAF047108AF89B)
* 分屏切换悬浮窗，支持以下两种方式：

  * 分屏时，按住分屏应用顶部横条，拖拽到相应的热区，应用从分屏切换到悬浮窗模式。
  * 分屏时，点击顶部横条显示菜单，点击切换悬浮窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/sn6ijhLASzCEQq-78XjRvw/zh-cn_image_0000002840624959.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=84407862CD6D14421055FF61E4DF0D45F33D1BAAB480BF44FCF99233BBBC4FF7)

**悬浮窗的恢复方式主要有以下两种：**

* 多任务中心中恢复：对于已开启悬浮窗模式的应用，在进入多任务中心时，悬浮窗应用同全屏应用一起显示在多任务中心，用户选择点击悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/81l9EzD6SzWeII-JmfJmsA/zh-cn_image_0000002812585106.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=97494A3949E8143756B210E8EB5B37D347F64FD5B1B0CF83A78F9D0E1BA60DD2)
* 侧边条恢复：对于已开启悬浮窗模式的应用，其最小化后会暂存在屏幕上的侧边条中，点击或者长按侧边条可展开任务选择界面，选择点击侧边条中悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/ue4PshSnT_GMQRWjQ-h-xw/zh-cn_image_0000002812745108.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F67423FF05AF4691B39C4DD7D4B40451B267D173AB25AC1A175DFC48010585)

### 适配注意事项

* 针对在Tablet设备上运行的PC应用，不支持悬浮窗。

  当应用[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/module-configuration-file)中的设备类型[deviceTypes标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#devicetypes标签)包含"2in1"且不包含"phone"时，系统判定其为PC应用。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-i#windowlimits11)约束。

## 分屏

分屏一般用于两个应用长时间并行使用的场景。例如：边看购物攻略边浏览商品；边看视频边玩游戏；看学习类视频的同时做笔记等。

### 分屏的触发方式

* 分屏通过手势触发：应用全屏时，从屏幕底部向上滑至左上方热区，进入待分屏状态，点击桌面另一个支持分屏的应用图标或卡片，可形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/la7SzyYqR4eEBaE0GFXOgQ/zh-cn_image_0000002840744953.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=E94A15E45A91F389751845C750DE9D0B496CFB57460C731B88A8432016F2274B)
* 应用自主启动分屏：除了通过手势触发分屏之外，应用可以自主选择启动分屏，具体步骤可见[应用内分屏](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-support#应用内分屏)。

* 侧边Dock栏触发：长按Dock栏中的应用图标并拖出，和前台支持分屏的全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/EFnnHRUZRbGmHvFrD6H6wQ/zh-cn_image_0000002840624961.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC217FC3CBDA927B2CBBF006284ACDFE5CBA9B79175C35700B55C89DD6840F90)
* 悬浮窗切分屏：按住悬浮窗顶部横条，拖到相应热区，悬浮窗和前台全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/MKNi0k_lSXuqpOoCTL2eVw/zh-cn_image_0000002812585108.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=66719AF65E0C8BC29DA72E306B307E71616B9C022EE9E27845E5B105C51448B7)

### 适配注意事项

* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-i#windowlimits11)约束。

## 全景多窗

从HarmonyOS 5.0.1开始，折叠机、部分Tablet设备支持全景多窗。

全景多窗旨在帮助用户在折叠机设备展开态时高效处理多个任务。通过全景多窗，用户可以突破物理屏幕的围墙，实现在同一屏幕上同时运行多个应用，并在这些应用之间快速切换。

全景多窗在折叠机设备上最多可支持三个窗口同时运行（部分Tablet设备最多可支持四个窗口）。

### 全景多窗的样式

目前全景多窗在双折叠设备上支持小窗口与大窗口两个档位显示，在三折叠与Tablet设备上支持小窗口、中窗口、大窗口三个档位显示，且窗口的档位与位置支持调节。

* 双折叠设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/gdcNtMixSE2aUcVSYB_gKg/zh-cn_image_0000002812745110.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6EC01B2A98C16A2CD2A49E8972F9F3B58930C96CECEE21BCCC68295E77B293A)
* 三折叠与Tablet设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/zg1aBYgpTk-U2AcunNgzQQ/zh-cn_image_0000002840744955.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C73EAEE4DDD19D764A32E535770C79C2B1A378BAACFE2AB0507393C79663134)
* 窗口状态分为平铺和侧身两种状态：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/iJhhcW8gTYCZjUJ7gUxBaQ/zh-cn_image_0000002840624963.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=E00A442C594914726CD8AB6834721964DA48B5469AF51335A172868C8E99D673)

### 全景多窗的进入方式

* 全景多窗通过手势触发：

  应用全屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/iUKTbRMMQJC0CuZNDvCI7w/zh-cn_image_0000002812585110.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=A55AFD781898105A7A2E74173F0423623966C28BADF15E51BA8EFB8A58D419A7)

  应用分屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/TFTVS-PZQjitmTfGo589Yw/zh-cn_image_0000002812745112.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=954FBD5E140316FDB07CD09255C3BE2C204168A80D6590A29AA20D2562993407)

  应用分屏时，从屏幕底部向上滑至左上方热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成三小窗全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/4gC0bKoLSgCe1K5XJLoCJA/zh-cn_image_0000002840744957.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=94A8B06E70D4714587E1EF231896E713BBD8E6D65396DCBC8D054ED50DC80D33)
* 全景多窗通过顶部横条触发：

  应用全屏时，点击全屏应用顶部横条，选择"全景多窗"，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/dSdiFWBKS4yHQbHS6M6MuA/zh-cn_image_0000002840624965.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=B020986FA737D22EC06A4AED69955A5E82A545BD34AE73B6DC9D498D2FC049EA)

  应用分屏时，点击分屏应用顶部横条，选择"增加窗口"，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/Waw_SeIrRiSX0Dy1L6jffw/zh-cn_image_0000002812585112.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=769389D47733F33245814DF615CEB7C59704C7ED956AF7923303FF20474EB425)
* 全景多窗通过分屏拖拽触发：应用分屏时，调节分屏比例到相应热区，进入全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/k9qNzJedQYG-MKD3IfU_FQ/zh-cn_image_0000002812745114.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=65C442CE491BDD2B19E16465CD7EC14440DE12672E58BD94A2C958FA4FA03F04)

### 适配注意事项

* 全景多窗侧身窗口为不可见窗口，可以通过监听[on('windowVisibilityChange')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#onwindowvisibilitychange11)感知应用是否处于侧身。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-i#windowlimits11)约束。
* 在Tablet设备上，全景多窗不支持模拟器。

