# 系统架构

## 桌面架构

### 桌面层级

桌面架构是智能座舱屏幕依据交互权重、视觉优先级划分的界面交互逻辑。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/ZxQL85CPREO9m3LHJjYFZw/zh-cn_image_0000002622978063.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=619205C82BF59C419C373D2729EEB69AA94503498DCBC5147AF752231240545D "点击放大")

从屏幕顶部下滑，可拉出控制中心。

点击状态栏时间显示/桌面时钟组件，可进入AOD/屏保。

双指捏合/长按空白处，可进入桌面编辑（包含主题、卡片、壁纸设置）。

点击3D百变空间卡片，可进入3D百变空间。

长按工具栏，可进入工具栏编辑。

**通知/Toast**

通知/Toast是轻量化临时提示组件，用于推送状态变更、消息提醒、操作反馈，包含通知弹窗、Toast文字提示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/IkXpsushQyu1Qv7d7bDBpg/zh-cn_image_0000002592498632.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F7018326690966DDDDB34117D7B6212A6CD522AF2E67DB1B9D835E8570D471F "点击放大")

**PIP**

PIP画中画是以小窗口形式悬浮展示的独立画面，典型应用为窄道影像、倒车影像、视频小窗等行车及影音画面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/qTbo7HheSfGi4Imof_e4wA/zh-cn_image_0000002623098191.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=934B9C78B257D380B835EBFAD7D94AA0AAF089D02882D6B2BFB5ABA4643DA135 "点击放大")

## 桌面卡片

### 卡片简介

将 HarmonyOS 应用和元服务的重要信息以卡片的形式展示在桌面，用户可通过快捷手势使用卡片，通过轻量交互行为实现服务直达、减少层级跳转的目的。卡片的核心理念在于提供用户容易使用且一目了然的信息内容，将智慧化能力融入到服务卡片的体验中供用户选择。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/qAoYFSdeRneKrc0tNJe7UQ/zh-cn_image_0000002592658556.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=313DB94DBDABA56AE8C39C478F8617E8A2A3BD027E8E3C32F261DB87BE3B0BCC "点击放大")

**卡片尺寸与基本参数**

卡片按照桌面宫格布局，以4*10与4*12分为3种尺寸。不同大小屏幕之间卡片比例拉通。移动端（PAD）卡片可在车机平台复用，但必须严格遵循车机卡片设计规范。复用过程中需特别注意处理不同屏幕尺寸和显示比例带来的适配差异，并确保所有设计元素、交互逻辑及信息层级均符合车机特定的显示、操作及安全要求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/482ajQ_aR0-JPHeVVcp8LA/zh-cn_image_0000002622978067.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=15223F6F6F5B579D188A9B18C6724451504E3F1FD5ACE833A90AB805F2ED2CBF "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/WhRFGRi7RN6WeBVlgIDRTw/zh-cn_image_0000002592498636.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=39C5518D5285DF33541BA4D6E560E96E9E0752A95EE594AE868AEEB7AE7FA3B4 "点击放大")

**卡片圆角**

卡片圆角半径统一为 16vp。设计时须保证卡片信息在卡片边距范围内，确保核心信息及关键视觉元素始终完整显示于安全区，避免因圆角剪裁导致内容缺失或被遮挡。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/oFqJvdeNQVOpHopA3vZDMw/zh-cn_image_0000002623098197.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=84AB8D7D65016B3FD0936425DD147BB297A0BB71681449299DD53B8307999D30 "点击放大")

**卡片边距**

车机卡片边距分为内容边距与控件边距。其中内容边距为12vp；控件边距为8vp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/5GJyH99aT4KWxav9GejaRQ/zh-cn_image_0000002592658560.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=F56E468B4F1002736F7A409A00FEC887F34E845909ACEBDB6E1A7E3DC5607F40 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/Q4uITTyORaqUSvQuJVIpvQ/zh-cn_image_0000002622978073.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BC99041BF0FC8079EB42E2DBC6842019689A6C766E73F8FBD97290885ECB3B0 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/0eWSKbjjQCmIrHoEIGTKFg/zh-cn_image_0000002592498640.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFE386ACA61D86CDCECD87B562F35240A0D7EF6426308A7314BFCEEA8CD7E9CB "点击放大")

**卡片色彩**

文本色彩跟随车机系统色彩，与手机保持一致。特殊卡片色彩定制化。

a.卡片基础背景色彩

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/4Tw7tJtVQzmSvVUe1ALm8Q/zh-cn_image_0000002623098199.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=985B9CC9DC4E2A72CB31DBE41DEA21A5F678F7B02EF7A070BEB5F43C2A8592A1 "点击放大")

b.卡片按钮图标色彩

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/bLlBZGgeRQug5Sl-c5RKqQ/zh-cn_image_0000002592658562.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4E068A14F979CB1AD5285EFF5003692E3C6901F08416262F7DCDD9F203612AB "点击放大")

c.文字色彩

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/dl_h-vOASCebm20Z70uc8Q/zh-cn_image_0000002622978075.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=BACD9BB7708E110A3DA8D78A6427ADF599E0986FD2D8B73A62BC616B1B8B5D3D "点击放大")

**卡片字号**

卡片内可展示空间较小，在字号使用上尽量避免使用大字号。保证内容信息在界面中可以被明确区分且易于识别即可。合理运用 Regular、Medium、Semi-bold、Bold 字重在卡片内的关系，帮助用户在阅读相对复杂的信息卡片时能够及时做出筛选。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/kPKNNc7zRd-sWYrP_5vk2g/zh-cn_image_0000002592498642.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B0BFD6771DF9587802AC2D0D2F09D59068ED856DE66E20F7ACFEDE4155CA9A5 "点击放大")

**卡片配图尺寸**

卡片配图大小应遵循以下尺寸规则，避免卡片配图影响标题与正文的正常阅读。配图主体物长度占卡片总长度的0.6倍左右。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/-w0QgoSlQh-ljc-AlT9DEw/zh-cn_image_0000002623098201.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9D94D9A927BBCD95F8D67ADBDEFBAF3FACA9DFBCCB169804E1D07BCB42F8F89 "点击放大")

**卡片配图分类**

卡片配图应本着直观、简约、统一的效果进行设计。配图分为插画配图与预览图。

a. 插画

插画风格，分为写实风格插画与抽象风格插画。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/A3BgaF4MSJ6VUHupku6PeQ/zh-cn_image_0000002592658564.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4FE911031CE3F9DB64C3D23206CC5D4AEE2945640D8844132E6CF69105EFBF6 "点击放大")

b. 预览图

预览图包含3D配图、主题与封面图等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/WxMxjdnqQbeFv3nniImRfw/zh-cn_image_0000002622978077.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=590459F4E1FD7ACE6DFFA09BE2C9BC3EC7F4618073D986D4634CDBBD04C9C7DC "点击放大")

**卡片按钮使用原则与样式**

1.卡片按钮类型

卡片中需要点击操作的元素，尺寸不得小于 24vp，热区大小不得小于 32vp，确保用户点击的准确性。卡片按钮样式类别分为分段按钮与独立按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/sCQFcMhqT5apbB73HNaGDA/zh-cn_image_0000002592498644.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=32920C07A4AD652A9B7CA82424B8B63D2856F297972B72FF3B47F404619C2CC0 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/SZwXPCeMRRiFLw7336j21Q/zh-cn_image_0000002623098203.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=81E749DC93CE31810D7C93D0B216A9DDFC9F07450555E4F97E261247CC7E7BDF "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/W65h7lOSSCuQAD4bfBrpMg/zh-cn_image_0000002592658566.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=70E74F4B7B0C277BA9C0AC717B26884D7B21382091B2F80AEBBA3F3F66B05445 "点击放大")

2.按钮状态与形式

按钮分为初始态、选中态、按压态与不可用态四种状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/Iu4OjLxSR_CtRR_6cXHGzA/zh-cn_image_0000002622978079.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=357E6D9251FF9D03D6487D93B00016A72CCD2AF435CED5B48241E0FF9CE3F20C "点击放大")

### 数据可视化

**概述**

面向座舱中控桌面，将底层数据转化为卡片可视化图形，让原本隐藏在数据中的驾驶与车辆信息，以直观、友好、视线友好的方式直达用户。在驾驶场景下，这能有效缩短信息获取路径，提升交互效率，同时不分散驾驶注意力。

**如何使用**

部分功能的桌面卡片会基于应用所收集的数据，将其处理结果以可视化形式呈现。例如能量，胎压。这类卡片不仅展示数据的整体参数，也能呈现某一指标在特定时间段内的变化趋势，从而帮助用户快速掌握关键信息。同时，卡片还支持快捷操作，并在用户操作后提供清晰的视觉反馈，进一步增强人车交互的直观性与响应感。

**1.选择合适的数据展示样式。**针对不同场景下数据结构，有的可能是单一功能的进度，有的可能展示不同状态，因此，需要针对数据结构的不同选择合适的组件样式。

**2.合理使用颜色。**数据条控件的颜色应与所展示数据的含义相符，如绿色表示充电。或是可自定义一组套系色彩，呈现功能自己的色彩风格，如不同颜色代表不同空气质量状态。

**类别**

目前数据可视化分为进度、范围、图例，文字四大类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/Pgu8xAPMSdCQoEQAwa7bKg/zh-cn_image_0000002592498646.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=406F54FF3EAE50A973C30815C93DD8ECC1E7FD85665C28A43FCA92B935A79F39)

在进行设计时可以根据数据含义使用渐变色等视觉效果，增强数据可读性和色彩的细腻程度。当存在多种状态和数据时，应为不同阶段分配独特的颜色，避免混淆。

a.进度类

适用于显示实时进度，在数据有进度变化时使用，如充电进度，导航。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/JxdBoBzgSIurA-df3Ysnbw/zh-cn_image_0000002623098205.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=A253F5F4301BC718884AE90DFC1C6ACEACE7A7FCA9FFAE889E97AF45A98F6392)

b.范围类

适用于显示一定数值范围内的某个具体数值或实际进度情况。数值环的两侧可分别指示数据范围的最小值和最大值，如空气质量，氧气浓度。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/vQEL2oIaQZ6FJyf0_nlTxg/zh-cn_image_0000002592658568.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8B22FC0216941D8B063C0197CF7FD8C096C2D35123C4324786451DE082891AB)

c.图例类

图例用于帮助用户理解抽象视觉属性与数据含义的映射，做到信息文字的简化同时便于理解，例如胎压显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/n8EWktAGSOeBClQPvuwYag/zh-cn_image_0000002622978081.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9477A2E31E96E86FBB31E340F97AAE488D657FFE9381C8D01F393681BEF849C)

d.数据类

纯文字类桌面卡片适用于信息本质是简短、数字或状态描述的场景，用户主要任务是快速阅读、核对。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/dLxwQsH0RKWoHqMgNLQNlA/zh-cn_image_0000002592498648.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ED356B6A7135BD99DA4CC69C85D43F1703FD9F6EA06FEA3AA4FDC3AD3F61A97)

**卡片可视化布局**

1.左右布局

当卡片顶部信息层包含标题和按钮的情况且控件范围为正方形的可视化图形时，建议使用左右布局，需间隔卡片边缘12vp，并视情况保持间距。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/DZodOvsxQ3qjhrQtkIZ8AA/zh-cn_image_0000002623098207.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CC6A8C2E5DE231EE86B71B241D9F6C0EBA0FD45523CB65430B9D923867D19DE)

2.居中布局

当卡片顶部信息层包含标题无按钮的情况适用于大多数控件类型，建议使用居中布局，需间隔卡片边缘12vp，并视情况保持间距。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/w6NXJnz0QAyxoY_vCn9Ctw/zh-cn_image_0000002592658570.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CDE391C3849F1DE701F05092A0A20479CEDE57263B76A77D5C993740CFA33F5)

3.底部布局

当卡片顶部信息层包含标题无按钮的情况且为条形控件，建议使用底部布局，需间隔卡片边缘12vp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/gai2_UXeS065REG1Q7fBnQ/zh-cn_image_0000002622978083.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=E558A3C6B22D610DB35FD40FBF5D8EC32B9E56E948273958F471EDA847F347C2)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/AAssmjFvQTiaV8h1gum-2w/zh-cn_image_0000002592498650.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=626BF9676D82FFB17C8D15026986CEE77EB7C93F7B3ACF088B14C7C3560AD673)

## 多窗口分屏

应用需支持 3 种窗口尺寸，全屏、2/3屏、1/3屏，布局可对应参考平板、折叠机、手机竖屏。应用可支持无级调节功能（推荐）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/6mc0NoQ_Q--2e5rtrSsUKA/zh-cn_image_0000002623098209.png?HW-CC-KV=V1&HW-CC-Date=20261229T065100Z&HW-CC-Expire=31536000000&HW-CC-Sign=0391614C331ED85AF8E05A7E9A3408FA76D982BF5107F4DC015AC0D04A80A06D)

