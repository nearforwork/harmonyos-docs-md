# 系统架构

## 桌面架构

### 桌面层级

桌面架构是智能座舱屏幕依据交互权重、视觉优先级划分的界面交互逻辑。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/ZxQL85CPREO9m3LHJjYFZw/zh-cn_image_0000002622978063.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=900BE8181B776310A7AA3E49F6958EE9D34BEBD7F8AEF4507B3C61023EB8A26C "点击放大")

从屏幕顶部下滑，可拉出控制中心。

点击状态栏时间显示/桌面时钟组件，可进入AOD/屏保。

双指捏合/长按空白处，可进入桌面编辑（包含主题、卡片、壁纸设置）。

点击3D百变空间卡片，可进入3D百变空间。

长按工具栏，可进入工具栏编辑。

**通知/Toast**

通知/Toast是轻量化临时提示组件，用于推送状态变更、消息提醒、操作反馈，包含通知弹窗、Toast文字提示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/IkXpsushQyu1Qv7d7bDBpg/zh-cn_image_0000002592498632.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2C780977F3572EA5276322AF5953C5E4EBE78B7060275DD23D1745E98EDED32 "点击放大")

**PIP**

PIP画中画是以小窗口形式悬浮展示的独立画面，典型应用为窄道影像、倒车影像、视频小窗等行车及影音画面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/qTbo7HheSfGi4Imof_e4wA/zh-cn_image_0000002623098191.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA25D3AA41B895D00EAD329E1F891B10A93522945B2CD23223341FDC3F4BA2F9 "点击放大")

## 桌面卡片

### 卡片简介

将 HarmonyOS 应用和元服务的重要信息以卡片的形式展示在桌面，用户可通过快捷手势使用卡片，通过轻量交互行为实现服务直达、减少层级跳转的目的。卡片的核心理念在于提供用户容易使用且一目了然的信息内容，将智慧化能力融入到服务卡片的体验中供用户选择。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/qAoYFSdeRneKrc0tNJe7UQ/zh-cn_image_0000002592658556.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=68E06A5563334A24432B65520F8B60788006D2926FE5AA395E13EF45C9A60955 "点击放大")

**卡片尺寸与基本参数**

卡片按照桌面宫格布局，以4*10与4*12分为3种尺寸。不同大小屏幕之间卡片比例拉通。移动端（PAD）卡片可在车机平台复用，但必须严格遵循车机卡片设计规范。复用过程中需特别注意处理不同屏幕尺寸和显示比例带来的适配差异，并确保所有设计元素、交互逻辑及信息层级均符合车机特定的显示、操作及安全要求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/482ajQ_aR0-JPHeVVcp8LA/zh-cn_image_0000002622978067.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=0246F0A8A75FC956B1B8AB31EC3294B607B92FE76CB909BA1DA28BE1E58A8DDA "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/WhRFGRi7RN6WeBVlgIDRTw/zh-cn_image_0000002592498636.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=C220832ED96CF78E5E4ABE7EF1DA994AE9E3315B27F6F41832FD5BF20FC569B3 "点击放大")

**卡片圆角**

卡片圆角半径统一为 16vp。设计时须保证卡片信息在卡片边距范围内，确保核心信息及关键视觉元素始终完整显示于安全区，避免因圆角剪裁导致内容缺失或被遮挡。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/oFqJvdeNQVOpHopA3vZDMw/zh-cn_image_0000002623098197.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=523451BE546164E04908F2F780AFB5B71A74C4C83B35C188CC475E3BCBE5D82A "点击放大")

**卡片边距**

车机卡片边距分为内容边距与控件边距。其中内容边距为12vp；控件边距为8vp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/5GJyH99aT4KWxav9GejaRQ/zh-cn_image_0000002592658560.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=018E207B1A3A23B23C7DE1556828827FDECB9D198DA9B28B7C7DDC2AF69DE8FC "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/Q4uITTyORaqUSvQuJVIpvQ/zh-cn_image_0000002622978073.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C2180C503074E47452388DB60847C6F6892638D9AF9CE7F9961036BCA9DBA90 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/0eWSKbjjQCmIrHoEIGTKFg/zh-cn_image_0000002592498640.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFF3F2872C6186A9AE2D91C1A3DA3087C1486F2BC297A3C42F04DAB7896395A8 "点击放大")

**卡片色彩**

文本色彩跟随车机系统色彩，与手机保持一致。特殊卡片色彩定制化。

a.卡片基础背景色彩

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/4Tw7tJtVQzmSvVUe1ALm8Q/zh-cn_image_0000002623098199.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=3364F6FD2E3925EEC6C1CD2E179693701AFFA9EDD9A2ABCB3DB449689D1A9D41 "点击放大")

b.卡片按钮图标色彩

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/bLlBZGgeRQug5Sl-c5RKqQ/zh-cn_image_0000002592658562.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=5467081F349CDF8008BD566D24D590BE191836099F28AE12F3D73171DC27CBB3 "点击放大")

c.文字色彩

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/dl_h-vOASCebm20Z70uc8Q/zh-cn_image_0000002622978075.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=327E75E546CDB8C8DD10B2693BC69A810CECE9DE7DE03CBDAD5C8B1F627EF3F2 "点击放大")

**卡片字号**

卡片内可展示空间较小，在字号使用上尽量避免使用大字号。保证内容信息在界面中可以被明确区分且易于识别即可。合理运用 Regular、Medium、Semi-bold、Bold 字重在卡片内的关系，帮助用户在阅读相对复杂的信息卡片时能够及时做出筛选。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/kPKNNc7zRd-sWYrP_5vk2g/zh-cn_image_0000002592498642.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B19E09C9AFBC47E14D8F8A34714BF84D6404FF93646A01912E0CCA87F59E3F8 "点击放大")

**卡片配图尺寸**

卡片配图大小应遵循以下尺寸规则，避免卡片配图影响标题与正文的正常阅读。配图主体物长度占卡片总长度的0.6倍左右。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/-w0QgoSlQh-ljc-AlT9DEw/zh-cn_image_0000002623098201.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=614547DA079FB63E1B86C6BC3EA34352B77D33BE142891CAADCD0DB1E92128AC "点击放大")

**卡片配图分类**

卡片配图应本着直观、简约、统一的效果进行设计。配图分为插画配图与预览图。

a. 插画

插画风格，分为写实风格插画与抽象风格插画。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/A3BgaF4MSJ6VUHupku6PeQ/zh-cn_image_0000002592658564.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B1F2929529B410712C2D863590F79D23DA3C9E867DB73B1CA7382B64330EDC8 "点击放大")

b. 预览图

预览图包含3D配图、主题与封面图等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/WxMxjdnqQbeFv3nniImRfw/zh-cn_image_0000002622978077.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAF7923555163FE4BF7B22E5C4C1654117BD4B0BF042783DBAEDC334792D2CBB "点击放大")

**卡片按钮使用原则与样式**

1.卡片按钮类型

卡片中需要点击操作的元素，尺寸不得小于 24vp，热区大小不得小于 32vp，确保用户点击的准确性。卡片按钮样式类别分为分段按钮与独立按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/sCQFcMhqT5apbB73HNaGDA/zh-cn_image_0000002592498644.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=32DC2CF6F43B6885261CC41536C102DF4048BCDC1F8E4B49CB7B48D8572FEC23 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/SZwXPCeMRRiFLw7336j21Q/zh-cn_image_0000002623098203.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=E49D9F3B4034C1CEB5548E8FC08E85B1DAB0D12E4FF456DAB2CCA2C4A293F738 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/W65h7lOSSCuQAD4bfBrpMg/zh-cn_image_0000002592658566.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5AF380EFD2577AB20EF0788516A57F2ECA7E904E70920D185BE33EFFF1E1E7C "点击放大")

2.按钮状态与形式

按钮分为初始态、选中态、按压态与不可用态四种状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/Iu4OjLxSR_CtRR_6cXHGzA/zh-cn_image_0000002622978079.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C2484F014463FA1E09936EE9B4AB65022BA115B5D4BDDFADF4DC3998B8C69EB "点击放大")

### 数据可视化

**概述**

面向座舱中控桌面，将底层数据转化为卡片可视化图形，让原本隐藏在数据中的驾驶与车辆信息，以直观、友好、视线友好的方式直达用户。在驾驶场景下，这能有效缩短信息获取路径，提升交互效率，同时不分散驾驶注意力。

**如何使用**

部分功能的桌面卡片会基于应用所收集的数据，将其处理结果以可视化形式呈现。例如能量，胎压。这类卡片不仅展示数据的整体参数，也能呈现某一指标在特定时间段内的变化趋势，从而帮助用户快速掌握关键信息。同时，卡片还支持快捷操作，并在用户操作后提供清晰的视觉反馈，进一步增强人车交互的直观性与响应感。

**1.选择合适的数据展示样式。**针对不同场景下数据结构，有的可能是单一功能的进度，有的可能展示不同状态，因此，需要针对数据结构的不同选择合适的组件样式。

**2.合理使用颜色。**数据条控件的颜色应与所展示数据的含义相符，如绿色表示充电。或是可自定义一组套系色彩，呈现功能自己的色彩风格，如不同颜色代表不同空气质量状态。

**类别**

目前数据可视化分为进度、范围、图例，文字四大类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/Pgu8xAPMSdCQoEQAwa7bKg/zh-cn_image_0000002592498646.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=388F0A500E225200FAC8E27C23B28CD7829C0F2A26F3B71709728D695F624B7F)

在进行设计时可以根据数据含义使用渐变色等视觉效果，增强数据可读性和色彩的细腻程度。当存在多种状态和数据时，应为不同阶段分配独特的颜色，避免混淆。

a.进度类

适用于显示实时进度，在数据有进度变化时使用，如充电进度，导航。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/JxdBoBzgSIurA-df3Ysnbw/zh-cn_image_0000002623098205.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC099C52716D81D128FF7B50B6AD20DCD4552B902D102DE3E77780EAF4AEC522)

b.范围类

适用于显示一定数值范围内的某个具体数值或实际进度情况。数值环的两侧可分别指示数据范围的最小值和最大值，如空气质量，氧气浓度。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/vQEL2oIaQZ6FJyf0_nlTxg/zh-cn_image_0000002592658568.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C1EB4FA6FBC93A918A5E6719BC984E795453462746E670F41DBECC979767245)

c.图例类

图例用于帮助用户理解抽象视觉属性与数据含义的映射，做到信息文字的简化同时便于理解，例如胎压显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/n8EWktAGSOeBClQPvuwYag/zh-cn_image_0000002622978081.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E20B0D77A6C7FDF84C7B4527B4B91FF2DFF879337FDC5080A3A7D1CDE786F8C)

d.数据类

纯文字类桌面卡片适用于信息本质是简短、数字或状态描述的场景，用户主要任务是快速阅读、核对。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/dLxwQsH0RKWoHqMgNLQNlA/zh-cn_image_0000002592498648.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=C35385B65F93F1B7F8F7BC73670E4F4CBB1B8D4A90379F5813E56B07450D5DDD)

**卡片可视化布局**

1.左右布局

当卡片顶部信息层包含标题和按钮的情况且控件范围为正方形的可视化图形时，建议使用左右布局，需间隔卡片边缘12vp，并视情况保持间距。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/DZodOvsxQ3qjhrQtkIZ8AA/zh-cn_image_0000002623098207.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C3A86BE6D9116DE4899F74C872EF72161FC511359EB70DB0986A4FD8F027545)

2.居中布局

当卡片顶部信息层包含标题无按钮的情况适用于大多数控件类型，建议使用居中布局，需间隔卡片边缘12vp，并视情况保持间距。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/w6NXJnz0QAyxoY_vCn9Ctw/zh-cn_image_0000002592658570.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=117055F7C807810DFD8F4537EA31D8347C484320F570D65BFCE8ED5BBCD34105)

3.底部布局

当卡片顶部信息层包含标题无按钮的情况且为条形控件，建议使用底部布局，需间隔卡片边缘12vp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/gai2_UXeS065REG1Q7fBnQ/zh-cn_image_0000002622978083.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=A81CD60DC34C7ED4B6E6D862959AC41A484635F26CF9D90E2F4A2BFD721266B9)

### 播控中心

**媒体播控**

媒体播控用于显示当前设备正在播放的音视频媒体信息，以及帮助用户高效快捷地管理媒体内容的播放。

媒体播控可用于音乐、视频播放，直播，听书，网页流媒体播放等多种场景，并在不同场景下针对性地提供不同功能与统一的界面体验。

座舱媒体播控共有2种尺寸：即2*2和2*4。

**播控模板构成**

播控卡片模板由媒体信息和播控功能两类内容组成。

**媒体信息**

媒体信息是媒体内容自有的属性类信息，不因用户的播放行为而改变。

媒体信息包括：

1.标题（主、副标题）；

2.歌词；

3.封面图片；

4.资源标签；

5.歌单；

**播控功能**

播控功能是用于控制、管理媒体播放的系统能力。根据媒体内容类型，或应用服务不同，提供给用户的播控功能也会有差异。

播控功能包括：

6.播放/暂停；

7.上一首/下一首；

8.收藏；

10.切换播放模式；

11.播放进度；

12.切换应用资源；

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/AAssmjFvQTiaV8h1gum-2w/zh-cn_image_0000002592498650.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=D168B27C2001B302C55A9217078FB5B98BA4FC529ECB85187FF1854891B80923)

## 多窗口分屏

应用需支持 3 种窗口尺寸，全屏、2/3屏、1/3屏，布局可对应参考平板、折叠机、手机竖屏。应用可支持无级调节功能（推荐）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/6mc0NoQ_Q--2e5rtrSsUKA/zh-cn_image_0000002623098209.png?HW-CC-KV=V1&HW-CC-Date=20261204T022500Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED51E346BBF0E0CA0B04EF98907095FFE4DFADDAF3BD432F181B1C3AF24DF111)

