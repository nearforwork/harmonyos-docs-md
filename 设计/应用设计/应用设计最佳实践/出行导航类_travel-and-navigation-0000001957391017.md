# 出行导航类

|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|出行导航类场景通常包含查询地点信息，路线建议，导航，打车等核心功能，用户可以通过悬浮面板体验到面板与底层地图间的交互，围绕此核心场景，此类应用有如下特点： * 手机使用底部半模态面板，其他设备上使用侧边半模态面板 * 面板支持多档位高度滑动调节 * 面板默认高度，需要依据屏幕尺寸的不同而有所区分，充分发挥屏幕尺寸优势 * 折叠屏&平板上侧边的半模态面板支持用户自行拖拽至左侧或右侧位置 * 建议折叠屏和平板等宽屏设备上，Tab 放置在半模态面板内|
|  |

## 首页

1. 直板机上使用底板的半模态面板。在折叠屏、平板等宽屏设备上，使用侧边的半模态面板而非全屏拉伸的底板面板，减少面板对地图的遮挡。
2. 面板默认高度，依据屏幕尺寸的不同而有所区分：手机和折叠屏设备使用「中」高度的面板高度，减少对地图的遮挡。宽屏端设备因为屏幕空间足够，面板默认以最高高度展示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/za-nOdYPSrCQNSdllEWU6w/zh-cn_image_0000002364803197.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=395CF0A24ED113141586BC2B45BA35BE437DDD754C17E6418DB9A03FCB81461C "点击放大")

半模态面板的开发指南，请参阅 [API 参考 (bindsheet)。](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition)

### 面板支持多档位高度滑动调节

面板默认以「中」高度展示，露出快捷功能和常用地点，方便用户快捷操作；面板下拉可收起，仅保留露出搜索，释放更多的屏幕空间给地图；面板上滑可以进入最大高度档位，可为展示更多内容信息；点击地图可以完全隐藏/显示面板。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/8rthbSViTMmpjukqEtYZJg/zh-cn_image_0000002330924722.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DC53372B08AAAAC17A706D242923784ECD4FDF89CD9D74DD8D5D965BB8F973E "点击放大")

**面板高度：低**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/J872hH4eRc25l_xGNLFKBw/zh-cn_image_0000002364843109.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=04E38D439CB6D2E38530C39EEE9E28C28F2FCFC82A70CFB2653FD7E010FC9083 "点击放大")

**面板高度：中**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/0avj7go0Q6WetmitbXp7jg/zh-cn_image_0000002330924766.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC38D35AD49304FB6AD27B0F29F63A2A6ACAA7CEC6E0D61187A7F2F824000B47 "点击放大")

**面板高度：高**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/kRecnssWRBCgb-GwKlZC8w/zh-cn_image_0000002330924818.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4C85DDEA9B2FDD0684DE526F9DEA0D481C7D8FB2C6792B666F2B48EFF7A7825 "点击放大")

**面板隐藏**

面板隐藏时，可以达到沉浸式浏览地图的体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/XJMlQeKXQbe1fGyuFXDImA/zh-cn_image_0000002330764910.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA796A6F4BA63373879BFF295C32A1A0298522B28AAC68198EDE3F093B06167C "点击放大")

**多档位高度滑动调节面板高度**

点击地图空白处可以隐藏面板，再次点击可以显示面板。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/qwYo-GlATECC2nw2CNOn5g/zh-cn_image_0000002330764982.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B11114469F560C20D494727EDE8C3AEB76A7EB0B03EA41FAA884E7845C69203 "点击放大")

### 创新布局

考虑到用户体验，以及左利手/右利手不同的操作习惯，面板在折叠屏和平板设备上可以拖动至屏幕右侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/AxLbI06hSCiTusCHg6S8qw/zh-cn_image_0000002364803249.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2FAF657C505495642970CBF99F5F99774FC7496A8E155D0874F2B71C27F42FD "点击放大")

**侧边面板可拖动**

在折叠屏和平板设备上，半模态面板默认固定在屏幕左侧，可通过面板上方 bar 来拖动至屏幕右侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/p4tos8d5TBmKqXsib-7-TA/zh-cn_image_0000002330924782.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0F558E69FDED24341C095A9BA9A12478BF970439D783F518D6ECF8F41DD9128 "点击放大")

### 地点详情信息

**范式一**

地图选点后，多端设备地点详情在原有面板上覆盖展示 (以确保足够的运营类商业露出)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/kn8LCeHOTKGpgOaRZiCUQw/zh-cn_image_0000002330924798.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=9802600DA864EC1BA511CEA6FF7FBE718F59BA89B9AB3944CD816365A9CF555A "点击放大")

**范式二**

地图选点后，手机和折叠屏设备上无变化，平板和电脑设备上地点详情在位置点附近以 Popover 形式展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/p2SiLsCSSx-LGHoHorOE-A/zh-cn_image_0000002330764954.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A4123B2234711A5605F5FE1E176AECE963719B16D8F9F86A8DECA9CC4EC9814 "点击放大")

**上滑查看更多地点信息**

在手机和折叠屏上滑面板可查看更多地点详情信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/WUMCpdIuTkq8u_biqpycvw/zh-cn_image_0000002330764918.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=D87ADD5CCF45274818EAC9296FD76458C442635FBBEF1E3DF38095E309FA660E "点击放大")

在平板上 Popover 区域内上滑查看更多内容，在电脑上 Popover 区域内使用鼠标滚轮滑动查看更多内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/qWTgWNfyS5SniHIlrP7a2g/zh-cn_image_0000002330764898.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=935335B0719D365AF935B58CE46A58CC5926AF99CD15E1C4AAC9470A108C3B56 "点击放大")

## 搜索

搜索场景是地图类应用核心功能之一，点击搜索可以拉起面板，以面板最大高度显示，搜索结果以列表结构显示。建议在手机和折叠屏上，搜索框限制在面板内。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/5WqZFEfwRt28AyNkhEDZ_w/zh-cn_image_0000002330764886.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=E079E9089D3671CD5493C79E5A602CBCCD545CF06EDC1224C23AE1C8F9C992CD "点击放大")

### 下滑面板地图与面板范式一

在手机和折叠屏设备上，下滑面板可以直接以卡片形式展示结果选点详情；在平板和电脑设备上，搜索列表和 Popover 同时展示，充分利用屏幕尺寸优势，方便查看地点信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/yG6HrI2oRAmppaD8YuR0Jw/zh-cn_image_0000002330764914.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FA11D98D81D6FF0A65C77B9135F61F0710BF11B0CD7F085467C9DE939ECD778 "点击放大")

### 范式二

在手机和折叠屏设备上，搜索结果面板下滑，仍显示结果列表与地图多点定位；在平板和电脑设备上，搜索列表和 Popover 同时展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/mWxoIFVbQhyQ1MdNyBAcGQ/zh-cn_image_0000002330764902.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C8C2EDC6504FD6355C4AC081E865BAF288A49B9B60EDD66E79DA2BFFB87D3BE "点击放大")

## 路线

在多设备上，点击面板内的起点/终点输入框可以拉起面板，以面板最大高度显示，搜索结果以列表结构显示。建议在手机和折叠屏上，输入框限制在面板内。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/LfATs40wSBa4c6AJ4rKqTw/zh-cn_image_0000002330764974.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=D416CBD9974256A4D3072EC59CAFE3508B3F99DCB48FEFF751F953323D83E7CF "点击放大")

### 路线建议

在手机、折叠屏和平板设备上，路线搜索结果默认以面板中高度显示，同时展示面板内的路线建议和地图中的路线展示，可以达到更好的使用体验；在电脑设备上，路线结果使用列表结构。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/qdcE58lRQZmIjW7JTM2ltg/zh-cn_image_0000002330924770.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=828400D5FBB4ED33CCE78341C79C185CA9E04C208CA1514009DF8CED6AEC03DC "点击放大")

**自适应布局**

在折叠屏和平板设备上，面板内的路线结果使用小卡片样式显示，在上滑至最大高度后，路线推荐方案布局自适应变化，可以提升在大屏设备上的使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/9QGDw8XYTZ2eGiFcmU_WoQ/zh-cn_image_0000002330764906.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=51496000944D2EAE0E6ABE5BDDD64D2CC2D5D11BABC356679BDB2DF472B068AE "点击放大")

### 导航

导航功能作为出行导航的核心场景之一，建议多端设备上统一设计方案。在手机设备上，顶部背景面板与底部半模态面板使用沉浸式的设计，与设备边框不留间距；在折叠屏和平板设备上，沿用悬浮面板的设计，部分内容在大屏上通过自适应布局带来更好使用体验；在电脑设备上，无导航功能，可以通过点击路线结果，展示具体的出行方案。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/skTFPZXQQaeNuuOEXv_ooA/zh-cn_image_0000002330764938.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=3868DB03C61C337E137DBC1DD8F81413CC40C91BC82F4DA09F90973B5133F295 "点击放大")

### 打车

打车功能在出行导航场景中经常用到，因此在面板首页有固定的打车入口。进入打车页面时，多端设备上面板高度默认中档位高度显示，展示打车目的地搜索框和常用功能区域，地图上显示打车起点定位。在手机上，同时展示半模态面板和地图选点；在大屏设备上，露出更多地图，提升使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/QqHTlUUPTTuLmcqZgFydsQ/zh-cn_image_0000002364803233.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CE56D4E81A1873DA83DD56FB447BED232F23475D3E4AE60E61BCA19309FD98D "点击放大")

**选择车型**

选择起点和终点后，进入车型选择列表，在多端设备上，车型列表在半模态面板上展示，打车路线在地图上展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/rOw03ZB0SyqCq4J4Ru2hGg/zh-cn_image_0000002364843097.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7CA6E82C8233B23277E3505657E665D337826327C4ACFECF4E31314D6141849 "点击放大")

**便捷打车**

另一种打车方式通常是在搜索地点结果后，在推荐路线页面，侧边面板上横向选择出行方式为打车，可直接打车。在多设备上，侧边面板的内容一致，在大屏设备上有更大的地图体验效果更好。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/_d4pYxgxRYiicPiMoLJAfg/zh-cn_image_0000002364843029.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=19CBBFA79237817D05E464742DFAEE6951074BB7C8CFCB9D7C6067936B3E9539 "点击放大")

## 实况窗

实况通知是一种帮助用户聚焦进行中任务、方便快速查看和即时处理的消息提醒，包含胶囊态、卡片态。在地图导航场景中，导航和打车时都可在实况通知中展示重要信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/qAXVaphfRjmGVuKDXWeLDQ/zh-cn_image_0000002330924802.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9B8BC009DA23B8C2B812FEECA81057E2E67A7EBC26B9B6CB5E63C96AE6D3876 "点击放大")

### 多种状态

1. 同一个事件活动在不同场景下仅出现一个形态，如当前事件所承载的落地页在前台，则当前无胶囊；如当前为通知中心/锁屏，则不显示胶囊。
2. 通知中心的实况通知卡片会默认显示在顶部，避免滥用对用户造成打扰。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/MhiyVPVWSuiXJh6RFklc9w/zh-cn_image_0000002330764894.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=78F9662DAF1F255FC95A0DE19E4CAD99160F193B2FC6AA3A58565230F36C3899 "点击放大")

实况窗的开发指南，请参阅 [Live View Kit。](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/live-view-kit-guide)

## 服务卡片

1. 在地图导航场景中，将此类应用的重要信息或操作指令以卡片的形式展示在桌面，通过点击可以直达对应的功能界面，从而直达服务，减少体验层级。
2. 用户在桌面服务长按卡片即可发现编辑选项，点击后进入编辑界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/su0dRSM8SG-9XbjmRPrD2A/zh-cn_image_0000002364803161.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=7280450B0573DEA284ECADCD7ACB75A36443E2D35EED39F294D45EA2E12B29C6 "点击放大")

