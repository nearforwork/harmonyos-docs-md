# 出行导航类

|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|出行导航类场景通常包含查询地点信息，路线建议，导航，打车等核心功能，用户可以通过悬浮面板体验到面板与底层地图间的交互，围绕此核心场景，此类应用有如下特点： * 手机使用底部半模态面板，其他设备上使用侧边半模态面板 * 面板支持多档位高度滑动调节 * 面板默认高度，需要依据屏幕尺寸的不同而有所区分，充分发挥屏幕尺寸优势 * 折叠屏&平板上侧边的半模态面板支持用户自行拖拽至左侧或右侧位置 * 建议折叠屏和平板等宽屏设备上，Tab 放置在半模态面板内|
|  |

## 首页

1. 直板机上使用底板的半模态面板。在折叠屏、平板等宽屏设备上，使用侧边的半模态面板而非全屏拉伸的底板面板，减少面板对地图的遮挡。
2. 面板默认高度，依据屏幕尺寸的不同而有所区分：手机和折叠屏设备使用「中」高度的面板高度，减少对地图的遮挡。宽屏端设备因为屏幕空间足够，面板默认以最高高度展示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/za-nOdYPSrCQNSdllEWU6w/zh-cn_image_0000002364803197.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=41E8C892046ADD5F33B3F4772AB3658E867756DE4406A5CB668BEAA436E0F6F4 "点击放大")

半模态面板的开发指南，请参阅 [API 参考 (bindsheet)。](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition)

### 面板支持多档位高度滑动调节

面板默认以「中」高度展示，露出快捷功能和常用地点，方便用户快捷操作；面板下拉可收起，仅保留露出搜索，释放更多的屏幕空间给地图；面板上滑可以进入最大高度档位，可为展示更多内容信息；点击地图可以完全隐藏/显示面板。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/8rthbSViTMmpjukqEtYZJg/zh-cn_image_0000002330924722.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3B80AF4806770D8DAA6BFAFE65BBE84104714B6ADE6698B84336E1CAC0F93A1 "点击放大")

**面板高度：低**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/J872hH4eRc25l_xGNLFKBw/zh-cn_image_0000002364843109.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6F38566E0B949638C97D821AE147248BF85957B042E114689BF9836FF8FD0A3 "点击放大")

**面板高度：中**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/0avj7go0Q6WetmitbXp7jg/zh-cn_image_0000002330924766.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB7DFDE9D02AA8E7CEFC127063AB11505D43CA88E187D8309ABD388CBEB4BB45 "点击放大")

**面板高度：高**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/kRecnssWRBCgb-GwKlZC8w/zh-cn_image_0000002330924818.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6A69F29DF40C6D0FADFB8559DA494F50FE82968FA7BC7802373F7FA6A4C4440 "点击放大")

**面板隐藏**

面板隐藏时，可以达到沉浸式浏览地图的体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/XJMlQeKXQbe1fGyuFXDImA/zh-cn_image_0000002330764910.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=79C06E7E0057FAF0D8D05F45A928044C0B1477598B19F3C565BD087065F08FE9 "点击放大")

**多档位高度滑动调节面板高度**

点击地图空白处可以隐藏面板，再次点击可以显示面板。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/qwYo-GlATECC2nw2CNOn5g/zh-cn_image_0000002330764982.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=885BD1BD05D3C1B0CFC3D3C434E108FCBD3B7EE128C760C257682E0CC9306F5A "点击放大")

### 创新布局

考虑到用户体验，以及左利手/右利手不同的操作习惯，面板在折叠屏和平板设备上可以拖动至屏幕右侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/AxLbI06hSCiTusCHg6S8qw/zh-cn_image_0000002364803249.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBA9092CA18D5D8DF0A2E958DD264AD66EFE5CDEB1A2A2CC7F4592B3FB6DA032 "点击放大")

**侧边面板可拖动**

在折叠屏和平板设备上，半模态面板默认固定在屏幕左侧，可通过面板上方 bar 来拖动至屏幕右侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/p4tos8d5TBmKqXsib-7-TA/zh-cn_image_0000002330924782.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=3291BE2AABC4C3B586F25220AE5FF5D26023FB5D3A384C5CF13698AFC16C4F0A "点击放大")

### 地点详情信息

**范式一**

地图选点后，多端设备地点详情在原有面板上覆盖展示 (以确保足够的运营类商业露出)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/kn8LCeHOTKGpgOaRZiCUQw/zh-cn_image_0000002330924798.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B42E0D5FE3C3EB244DBE6A9A34E2E49B632185D1925452224BB4BDE4E088636 "点击放大")

**范式二**

地图选点后，手机和折叠屏设备上无变化，平板和电脑设备上地点详情在位置点附近以 Popover 形式展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/p2SiLsCSSx-LGHoHorOE-A/zh-cn_image_0000002330764954.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9D517DB6CE41A3C4A09A9C8F8D9FA204269CEE937EDE1EBF0E1155F5A5A232A "点击放大")

**上滑查看更多地点信息**

在手机和折叠屏上滑面板可查看更多地点详情信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/WUMCpdIuTkq8u_biqpycvw/zh-cn_image_0000002330764918.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=78578A35E2658DDA323FB27065E3BEBB03F62935C195C58ED8FFF57C649128E5 "点击放大")

在平板上 Popover 区域内上滑查看更多内容，在电脑上 Popover 区域内使用鼠标滚轮滑动查看更多内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/qWTgWNfyS5SniHIlrP7a2g/zh-cn_image_0000002330764898.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=51A0D6965F14F3046B87BE8FF4326516D9B1A9F89088F51EDB36A3A89E39905D "点击放大")

## 搜索

搜索场景是地图类应用核心功能之一，点击搜索可以拉起面板，以面板最大高度显示，搜索结果以列表结构显示。建议在手机和折叠屏上，搜索框限制在面板内。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/5WqZFEfwRt28AyNkhEDZ_w/zh-cn_image_0000002330764886.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=1592EBCEA322396A9273284192524F9399AB36EA17253249A98D3C0670BC6325 "点击放大")

### 下滑面板地图与面板范式一

在手机和折叠屏设备上，下滑面板可以直接以卡片形式展示结果选点详情；在平板和电脑设备上，搜索列表和 Popover 同时展示，充分利用屏幕尺寸优势，方便查看地点信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/yG6HrI2oRAmppaD8YuR0Jw/zh-cn_image_0000002330764914.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17EF8F1239622AB2E7C0935E433321AED86AC7BF2D2CAA9D61A9F647F43F24E "点击放大")

### 范式二

在手机和折叠屏设备上，搜索结果面板下滑，仍显示结果列表与地图多点定位；在平板和电脑设备上，搜索列表和 Popover 同时展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/mWxoIFVbQhyQ1MdNyBAcGQ/zh-cn_image_0000002330764902.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BD26C9EF7AD7B2CF6B7AEDD33A97A3EC044C43DF9895CC7C6F510BC4AF0E3F8 "点击放大")

## 路线

在多设备上，点击面板内的起点/终点输入框可以拉起面板，以面板最大高度显示，搜索结果以列表结构显示。建议在手机和折叠屏上，输入框限制在面板内。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/LfATs40wSBa4c6AJ4rKqTw/zh-cn_image_0000002330764974.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD70D0D1A80A824F0DBED2237E6660363A9474AFE7B402AF093E64006ABDCCFD "点击放大")

### 路线建议

在手机、折叠屏和平板设备上，路线搜索结果默认以面板中高度显示，同时展示面板内的路线建议和地图中的路线展示，可以达到更好的使用体验；在电脑设备上，路线结果使用列表结构。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/qdcE58lRQZmIjW7JTM2ltg/zh-cn_image_0000002330924770.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=444044FB73C2BF82A4D2EEA789A2A5C2087D690DCA2558754329ACEA62F77205 "点击放大")

**自适应布局**

在折叠屏和平板设备上，面板内的路线结果使用小卡片样式显示，在上滑至最大高度后，路线推荐方案布局自适应变化，可以提升在大屏设备上的使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/9QGDw8XYTZ2eGiFcmU_WoQ/zh-cn_image_0000002330764906.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D9A473B8A7BB3041BB32A6C7535144D71D5A6E1B22F4115F116DC128A724C9 "点击放大")

### 导航

导航功能作为出行导航的核心场景之一，建议多端设备上统一设计方案。在手机设备上，顶部背景面板与底部半模态面板使用沉浸式的设计，与设备边框不留间距；在折叠屏和平板设备上，沿用悬浮面板的设计，部分内容在大屏上通过自适应布局带来更好使用体验；在电脑设备上，无导航功能，可以通过点击路线结果，展示具体的出行方案。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/skTFPZXQQaeNuuOEXv_ooA/zh-cn_image_0000002330764938.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=6338F9ECCA03780F7F3DACD210E4F872C0AC8034396A7FA8BFCB358E2F642C47 "点击放大")

### 打车

打车功能在出行导航场景中经常用到，因此在面板首页有固定的打车入口。进入打车页面时，多端设备上面板高度默认中档位高度显示，展示打车目的地搜索框和常用功能区域，地图上显示打车起点定位。在手机上，同时展示半模态面板和地图选点；在大屏设备上，露出更多地图，提升使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/QqHTlUUPTTuLmcqZgFydsQ/zh-cn_image_0000002364803233.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3BA5A14239982ED7386170B630A62FD506B8ED4753ED73CA0CE396CD12491BD "点击放大")

**选择车型**

选择起点和终点后，进入车型选择列表，在多端设备上，车型列表在半模态面板上展示，打车路线在地图上展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/rOw03ZB0SyqCq4J4Ru2hGg/zh-cn_image_0000002364843097.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=4478F704F8975971B9AA13B3ECE5985F56E5A609D1698B05166EF5C8953F65B2 "点击放大")

**便捷打车**

另一种打车方式通常是在搜索地点结果后，在推荐路线页面，侧边面板上横向选择出行方式为打车，可直接打车。在多设备上，侧边面板的内容一致，在大屏设备上有更大的地图体验效果更好。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/_d4pYxgxRYiicPiMoLJAfg/zh-cn_image_0000002364843029.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ACC0D43BC664DFA76182EC6B9AAC08FC18784FFCF6EE6209869D3B0E405A2F7 "点击放大")

## 实况窗

实况通知是一种帮助用户聚焦进行中任务、方便快速查看和即时处理的消息提醒，包含胶囊态、卡片态。在地图导航场景中，导航和打车时都可在实况通知中展示重要信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/qAXVaphfRjmGVuKDXWeLDQ/zh-cn_image_0000002330924802.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECAD4BBA4B07DADCF8CDF1BFC25607500BE44C5D20798AA69FAA1DE37952F5F9 "点击放大")

### 多种状态

1. 同一个事件活动在不同场景下仅出现一个形态，如当前事件所承载的落地页在前台，则当前无胶囊；如当前为通知中心/锁屏，则不显示胶囊。
2. 通知中心的实况通知卡片会默认显示在顶部，避免滥用对用户造成打扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/MhiyVPVWSuiXJh6RFklc9w/zh-cn_image_0000002330764894.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=C444FBA322F49CC8B0E0B49BA95A6D08CF47AB0C5763CF2FBD329C8C5C5CA614 "点击放大")

实况窗的开发指南，请参阅 [Live View Kit。](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/live-view-kit-guide)

## 服务卡片

1. 在地图导航场景中，将此类应用的重要信息或操作指令以卡片的形式展示在桌面，通过点击可以直达对应的功能界面，从而直达服务，减少体验层级。
2. 用户在桌面服务长按卡片即可发现编辑选项，点击后进入编辑界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/su0dRSM8SG-9XbjmRPrD2A/zh-cn_image_0000002364803161.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D5267AAE894E55CFF2F35C7F7A72E00158FD1BA4E9861DEA48B3F758DB6604A "点击放大")

