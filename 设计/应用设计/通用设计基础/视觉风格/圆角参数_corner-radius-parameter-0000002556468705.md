# 圆角参数

圆角是UI设计中对矩形的直角边缘进行圆弧化处理的视觉规范，用于定义容器或控件的边角样式。

在视觉效果上，圆角能够带来一定的活力，并可以起到多种核心作用，包括软化界面锐利感、降低视觉压迫感，明确控件层级与边界，优化触控区域识别性，提升操作舒适度与可访问性，传递产品友好、专业、现代的品牌调性等。

通过设定圆角半径控制圆弧曲率，按控件层级设定固定半径，可以统一界面风格、提升视觉亲和力与触控体验，是现代设计系统的基础视觉属性。

## 圆角使用原则

圆角的分层构建与使用，核心是建立不同视觉层级间的有序关联，同时确保同一层级的圆角保持统一。

### 同层统一

为保障界面视觉秩序，同一功能层级、同一类型的控件或容器，需采用一致的圆角半径，避免视觉混乱。

|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/rM4lTju0S7m98-oBxbiZ_A/zh-cn_image_0000002556777747.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C91F7A7CF43C733277F89012BC18AC73707B0747EBE5D9BF59F548213036186 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/WwMeA6ViQdi3BKhSPAPg7Q/zh-cn_image_0000002525777814.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=A67C13EDFC3BAA74053F4FAA7251E4DE58FBE7BE6730150BFD94765A1C14944D "点击放大") 推荐|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/9Sqs156bSa-R5lT3woTH5w/zh-cn_image_0000002556897713.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E037B325C121635CBD42CB4BB784C0EC7D5A6C2D30CFB3EF3EB405DE0FFFA57 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/XQCTriQZR92H4y4deSFsMw/zh-cn_image_0000002525617872.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7630C51C5E250F14C91A3DE1CC9B8D07529FAF7DD50F1F01BF5AEC579D78C6B "点击放大") 不推荐|
|同一类型控件圆角相同|同一类型控件圆角不同|

### 层级正相关

圆角半径与界面元素的视觉、功能层级呈正相关，层级越高，圆角半径越大，例如半模态、弹出框等顶层元素圆角 > 图片、标签、角标等小控件，以此明确界面层级关系，提升视觉辨识度。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/H6lzssOCQ0SNh6Zwmwr_QQ/zh-cn_image_0000002547781416.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=57C6AD6B68B9FBA596139C91197D25397C8E00BE58678780AA4A7D08CEEA620F "点击放大")

## 通用圆角尺寸

HarmonyOS 视觉系统目前最常使用的圆角参数，广泛应用于图标、卡片、按钮、菜单、半模态、弹出框等场景。

|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|--------------------|
|**圆角示意图**|**数值**|**场景**|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/NXe_UAcCTOShhQBcUzWwlA/zh-cn_image_0000002525321714.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2A5108996E34575837A20FD9718B47DC4E7AB3C8A931643DE6B094313F29511 "点击放大")|4vp|系统通用超小圆角，适用于标签和角标等|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/pMeLhgIDRL6NDcYnCOAeew/zh-cn_image_0000002525320292.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6B9DC68E0F0B7C220B90548CE4E80FA837B2F8AB50B287A0BEE6175A19F6E8F "点击放大")|8vp|系统通用小圆角，适用于各类图片和图标等|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/Zl-sC_YgShmf08qiBh6JsQ/zh-cn_image_0000002556521563.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=540EA628BC43514E9CF8840AE6B6D840BE2ABF3B77245D3E255117222A3016C4 "点击放大")|16vp|系统通用圆角，适用于通知卡片和内容容器等|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/452b-s3gShqEvrXOZ5xBqg/zh-cn_image_0000002525481648.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC929BB542CA31E73B11B357C38FC426BE369B2C83A537A682C3A79B15DA036B "点击放大")|20vp|系统通用大圆角，适用于按钮和菜单等|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/WV9J5DwaQjS2xA1yWiF0DQ/zh-cn_image_0000002556361597.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=677AFF93B3AF5032942A879DC5752FCC7690A461C1A2ABB9AFD477BFE40ECEED "点击放大")|32vp|系统通用超大圆角，适用于半模态和弹出框等|

## 通用圆角使用场景示例

### 系统通用超小圆角

4vp，适用于界面中尺寸较小、起到辅助标识作用的元素，用于弱化边缘锐利感，保持整体精致、紧凑的视觉效果。

典型场景：标签、角标、小型状态标识、迷你图标背景、细小型控件等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/Ja6MjMAfTMGHEbNfmX_w8w/zh-cn_image_0000002556688061.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA3E78346A9E63316CDE590B340C9B95A2EBF29EFB51073733912BA684FA1F66 "点击放大")

### 系统通用小圆角

8vp，作为系统基础圆角，适用于各类常规展示类元素，保证视觉柔和、统一，是界面中使用频率较高的基础规格。

典型场景：各类图片、图标、小尺寸容器、列表内模块、基础功能控件等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/Fig_FKm4SuGUO22_xz3kUQ/zh-cn_image_0000002525528150.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=C71151EDE9B2F2B90956793DE331D0C858874F79EF3D2389B180C550DABE2A55 "点击放大")

### 系统通用圆角

16vp，适用于需要突出信息、具备一定独立性的中层级容器与提示类组件，增强界面层次与可读性。

典型场景：通知卡片、普通卡片、内容容器、中型功能面板等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/V1MfK33FQvKZMCFBM6qm2Q/zh-cn_image_0000002556568083.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=C446ABB65138F7DD1345DDDB2C6B3307AB373C2FAC68F34AD7449B7E73F98F15 "点击放大")

### 系统通用大圆角

20vp，适用于高频交互、需要清晰可点击感知的功能型元素，提升操作辨识度与友好度。

典型场景：按钮、菜单、选项卡、功能入口、常用交互控件等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/31h_oJvJQC-Lia9NqW1N5w/zh-cn_image_0000002525368212.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D0436F7620AC402A33A9690F8F0907881924CB1C2460D9105A38889EFB6B9CB "点击放大")

### 系统通用超大圆角

32vp，适用于高层级、强聚焦、占据较大视觉比重的弹出与半浮层类组件，强化层级感与现代感。

典型场景：半模态弹窗、大型弹出框、顶层浮层、重点展示容器等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/vRrYEmLFStquZaSP_3lC0Q/zh-cn_image_0000002525363476.png?HW-CC-KV=V1&HW-CC-Date=20261217T122300Z&HW-CC-Expire=31536000000&HW-CC-Sign=2318EAAACE90C7E955ECB0DCF5F7DBF8427249444CC23B59E71CFF2461AE5E72 "点击放大")

## 系统圆角Token全量表

|---------------------|------|
|**Token**|**数值**|
|corner_radius_none|0|
|corner_radius_level1|2|
|corner_radius_level2|4|
|corner_radius_level3|6|
|corner_radius_level4|8|
|corner_radius_level5|10|
|corner_radius_level6|12|
|corner_radius_level7|14|
|corner_radius_level8|16|
|corner_radius_level9|18|
|corner_radius_level10|20|
|corner_radius_level11|22|
|corner_radius_level12|24|
|corner_radius_level13|26|
|corner_radius_level16|32|
|corner_radius_level18|36|

