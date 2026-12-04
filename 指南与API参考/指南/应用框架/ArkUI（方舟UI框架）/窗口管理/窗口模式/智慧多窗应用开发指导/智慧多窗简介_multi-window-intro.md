# 智慧多窗简介

智慧多窗是一种多任务处理解决方案，它允许用户在同一时间、同一屏幕上以悬浮窗、分屏或全景多窗的方式同时运行多个应用窗口。在智慧多窗的显示模式下，用户可以根据自己的需求，合理安排应用窗口的位置和大小。

## 悬浮窗

悬浮窗是一种在设备屏幕上悬浮的非全屏应用窗口。一般用于在已有全屏任务运行的基础上，临时处理另一个任务，或短时间多任务并行使用。如浏览网页的同时回复消息。

针对手机，一个屏幕内最多支持显示一个悬浮窗；在折叠屏手机展开态、平板类设备上，一个屏幕内最多支持显示两个悬浮窗。在超出悬浮窗显示最大个数限制时，打开新的悬浮窗会替换未操作时长最久的悬浮窗。

### 悬浮窗的类型

**悬浮窗的常见类型主要分为如下两种：**

* 竖向悬浮窗：一般用于新闻资讯、社交以及购物类应用等场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/apxYdu4ETXGovsw0K5Z-kw/zh-cn_image_0000002826631671.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BC778F4656D1E6136D65CA745AF8D842F92DE2DBEFEA55E0A63F7E2D3A26632)
* 横向悬浮窗：主要用于横向游戏和视频全屏播放的场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/5SztLavAQaK5F5oYorPbHg/zh-cn_image_0000002826511731.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D43830D9F8489691F6C45CF75729D6E52FBFB2EE6FEB662BC5372CFB9B77945)

### 悬浮窗的触发及恢复方式

**悬浮窗的触发方式有以下几种：**

* 手势触发：应用全屏时从屏幕底部向上滑至右上方热区，松手后可开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/Hq8d_5eESL2F60k32745Jw/zh-cn_image_0000002798151732.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=E50E757D6EA55A2A61F475ADEF87D36AC0C910D7F64E3E3860C4C9A23D58C73F)
* 通知消息下拉触发：在系统接收到通知消息未收起时，可直接下拉此通知消息开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/6icOIg5_T-uVMBbPUtps-Q/zh-cn_image_0000002797991802.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9C43A4857D85A12B474EC40839B877CB42FFCCBD377B85049177C1466243D2A)
* 侧边Dock触发：侧滑调出侧边Dock栏，点击Dock上的应用，支持悬浮窗的应用以悬浮窗模式开启。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/NLFwA6gRQM60BFkiu7a4EA/zh-cn_image_0000002826631673.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=07EB11F84B3E1DAA958F139D2E9022DF107129066901E443791A0A71AB64A14C)
* 分屏切换悬浮窗，支持以下两种方式：

  * 分屏时，按住分屏应用顶部横条，拖拽到相应的热区，应用从分屏切换到悬浮窗模式。
  * 分屏时，点击顶部横条显示菜单，点击切换悬浮窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/GATsE3kDQ82qKHRc5dtwQA/zh-cn_image_0000002826511733.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=5827BD89DB33395D526931C9B50DE1EAD027EDDD71565DC7E25ABDB06535C536)

**悬浮窗的恢复方式主要有以下两种：**

* 多任务中心中恢复：对于已开启悬浮窗模式的应用，在进入多任务中心时，悬浮窗应用同全屏应用一起显示在多任务中心，用户选择点击悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/hplQ5IgDQvWUxfrARE_tAw/zh-cn_image_0000002798151734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1C74F2B04DF0A987BA20B6A825EF4142586774988D0ABAFB6834280C3BAD4A9)
* 侧边条恢复：对于已开启悬浮窗模式的应用，其最小化后会暂存在屏幕上的侧边条中，点击或者长按侧边条可展开任务选择界面，选择点击侧边条中悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/UUEEJ8X_QvifT3ez_67viw/zh-cn_image_0000002797991804.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C3A222C87E1D55668CEEF6E7648B953ADD7B7412AAD0FE1003D2B05CB0AFBF5)

### 适配注意事项

* 针对在Tablet设备上运行的PC应用，不支持悬浮窗。

  当应用[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/module-configuration-file)中的设备类型[deviceTypes标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#devicetypes标签)包含"2in1"且不包含"phone"时，系统判定其为PC应用。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-i#windowlimits11)约束。

## 分屏

分屏一般用于两个应用长时间并行使用的场景。例如：边看购物攻略边浏览商品；边看视频边玩游戏；看学习类视频的同时做笔记等。

### 分屏的触发方式

* 分屏通过手势触发：应用全屏时，从屏幕底部向上滑至左上方热区，进入待分屏状态，点击桌面另一个支持分屏的应用图标或卡片，可形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/lklr8-SEQyec_0rseQgLKQ/zh-cn_image_0000002826631675.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6C0A0FFC322A5BC615041A9FBD2EDE5512ABC1FF371E1715200197F82CF980B)
* 应用自主启动分屏：除了通过手势触发分屏之外，应用可以自主选择启动分屏，具体步骤可见[应用内分屏](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-support#应用内分屏)。

* 侧边Dock栏触发：长按Dock栏中的应用图标并拖出，和前台支持分屏的全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/TftWQxu_RTqyTXWZ2k5Fzg/zh-cn_image_0000002826511735.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9BDEB371625F07D87D129520D3924BEC2576CAF861563590E449F74AB1176D9)
* 悬浮窗切分屏：按住悬浮窗顶部横条，拖到相应热区，悬浮窗和前台全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/oJUEiLi7Rcawdt0dkP5UcQ/zh-cn_image_0000002798151736.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=C210EE028CDECF3937034C0C059079BB172B12A685B1BCE0AA496701B95AD6C9)

### 适配注意事项

* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-i#windowlimits11)约束。

## 全景多窗

从HarmonyOS 5.0.1开始，折叠机、部分Tablet设备支持全景多窗。

全景多窗旨在帮助用户在折叠机设备展开态时高效处理多个任务。通过全景多窗，用户可以突破物理屏幕的围墙，实现在同一屏幕上同时运行多个应用，并在这些应用之间快速切换。

全景多窗在折叠机设备上最多可支持三个窗口同时运行（部分Tablet设备最多可支持四个窗口）。

### 全景多窗的样式

目前全景多窗在双折叠设备上支持小窗口与大窗口两个档位显示，在三折叠与Tablet设备上支持小窗口、中窗口、大窗口三个档位显示，且窗口的档位与位置支持调节。

* 双折叠设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/fWPNFGi8QzajIBZ_6vG7uw/zh-cn_image_0000002797991806.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=572A310B05949D67BAC5B23717EEEF88624DF8C325D5DEC9CB9B6532C347D787)
* 三折叠与Tablet设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/CxmCbYpMQfGdm58KG4lR-g/zh-cn_image_0000002826631677.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=59B91D3FB863CF131DCD32D44B6609D30FE14B6E5E26EBB99CFC87AD1E4B5067)
* 窗口状态分为平铺和侧身两种状态：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/6K-yahRfRryYhbQ1XmGewA/zh-cn_image_0000002826511737.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=172C86CB9848508F18FCD871E2A449816DEDC06AFAD60E46F59F4A249FEDAA6B)

### 全景多窗的进入方式

* 全景多窗通过手势触发：

  应用全屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/hhhNiBymRRaFlqPE5oKoOw/zh-cn_image_0000002798151738.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E48879ED8ED54D7CE9D841E403386C149E60ECCB2AED0406A95CE2F850FCA01)

  应用分屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/RII-YgtyQh2UVj8HyvZsbw/zh-cn_image_0000002797991808.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A76C2A897C2CF804D50AA844F7DA1ED0A1E22E02C3352C32DCCA00C0C94D4DD)

  应用分屏时，从屏幕底部向上滑至左上方热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成三小窗全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/ChzWwvhHSq2VBxjABc1pNA/zh-cn_image_0000002826631679.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DF45EB8774F41D4DE902D049F6BEC23D3D5F430EFF754825B8C5DBAA52EEC8D)
* 全景多窗通过顶部横条触发：

  应用全屏时，点击全屏应用顶部横条，选择"全景多窗"，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/3_19JMMoRYGJOdOYW1OlVg/zh-cn_image_0000002826511739.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=2472E4737F12F48940BCF2B56562F78B51C6A36EEEE94584EABC92878AD536E2)

  应用分屏时，点击分屏应用顶部横条，选择"增加窗口"，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/8rgWGJ5dSIqrDYG3ZaaviA/zh-cn_image_0000002798151740.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=D211CD9150BFB9B7CCE1D9BD677FA1B568901686DBB38B5815BC44FCCC3DFC52)
* 全景多窗通过分屏拖拽触发：应用分屏时，调节分屏比例到相应热区，进入全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/lMcRHtGwSLuTo71bGub5Rg/zh-cn_image_0000002797991810.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=709B34E774409A50A8F362ED1D5FAADB1558B6F7358D8AF64E79F662747E76BA)

### 适配注意事项

* 全景多窗侧身窗口为不可见窗口，可以通过监听[on('windowVisibilityChange')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#onwindowvisibilitychange11)感知应用是否处于侧身。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-i#windowlimits11)约束。
* 在Tablet设备上，全景多窗不支持模拟器。

