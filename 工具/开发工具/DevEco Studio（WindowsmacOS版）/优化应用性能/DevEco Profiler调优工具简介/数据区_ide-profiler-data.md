# 数据区

## 简介

在数据区域，DevEco Profiler提供了对性能数据的可视化呈现结果。由于每个场景化模板所提供的可视化能力各不相同，本章节对所有模板的通用能力展开介绍。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/H5EEI8bdRE6tveYYawnW6A/zh-cn_image_0000002792863392.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=09D34F25A7C3E67BE2C0220B44457E62AC5AED72C92306C578CDE8798F634C88 "单击放大")

整个数据区可以分为五个区域：

① 工具控制栏：提供标记、收藏、离线符号导入、泳道过滤、泳道启动配置项等功能的管理以及会话状态和时间轴的控制能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/5J4LmmAjQ7ezSzPpoC5F0Q/zh-cn_image_0000002792863394.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=79C49E231E29D9773B2D201A2C8D96849526EB2C4FCD46D115DDF33262FE08C6)：标记列表按钮，点击后可以看到当前已放置的所有标记。可以查看/跳转到标记描述、标记时间点，支持修改标记的颜色。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/oRlCu-mgRlCMYLJjSwg5-Q/zh-cn_image_0000002821743313.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F32B46380969EB33EB00CF79121044743F63651EC27C17CFA87BB3CDB5E4694)：收藏泳道的隐藏/折叠按钮，激活后会隐藏/折叠收藏的泳道，置灰时展示收藏的泳道。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/uFPjbo8uQrqgnZLLdcgOgA/zh-cn_image_0000002821743301.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=211614C82E720F9CEBE40B60871002E0BC5D0ACC5AE41F9C0D1188262BFFD8DE)：离线符号导入按钮，点击后可以导入带有调试符号表的Native库，对应的Native函数栈符号将被还原。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/zcVtd8YhSfO9UrDxG7emdw/zh-cn_image_0000002821823315.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=11986651C1D0C0F8A2B3879C247503F9903DD21ED62880862D38144144A1CA80)：泳道筛选按钮，点击可选择泳道进行过滤。筛选无需录制的泳道，可以降低数据采集本身的开销，但同时会造成数据分析维度的减少。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/zFLmbcH9T8qE8RjXrHPVjw/zh-cn_image_0000002821743307.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5808606206DD2EC451CD13284BDB8B34AF9F0F498DA6FCBC873DDD52FC003DC)：泳道启动配置项，点击后展示不同泳道对应的插件启动配置信息。支持将配置信息保存到配置文件，后续使用该类型模板默认生效当前配置。

② 时间轴：提供横向时间轴，用于显示数据时间戳。

③ 标记栏：用于放置标记，能够帮助开发者标记时间点或时间段。

④ 泳道区：泳道图区域。每个场景化模板都会预置一系列泳道（例如上图的"Frame"便是一个泳道）。泳道是整个DevEco Profiler工具内，数据组织的最小独立单元，用于剖析应用某一特定维度的运行数据，每个场景化模板均是由一系列泳道组成，每个泳道都会呈现某一维度的性能数据。开发者可以查看数据随时间变化的特征，发现数据异常的时间段，支持框选时间段后在详情面板查看对应的细节。
> 说明
>
> * 每个场景化模板的泳道，遵循Top-Down分析原则，越底部的泳道单元观测的性能越接近于系统底层，建议按照自顶而下的顺序分析。
> * 同一个泳道中，泳道区中主要展示时间维度的性能变化，帮助开发者首先定位出有问题的时间段；进而通过详情区查看该时段各维度的详细数据，分析具体影响性能的参数或属性。

⑤ 详情区：展示详细的数据细节。开发者在泳道区域选择数据之后，以各类表格的形式呈现该时间段内各项详细数据。**More**面板将对左侧详情区中选中数据进行补充描述。

## 基本操作

### 开启/关闭会话控制

在数据区，首先可以开启和结束会话的录制，点击工具栏的首个按钮即可，如下图所示分别对应开启录制、结束录制功能，第三个状态则代表录制完成。与在会话区域录制的功能效果一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/3A8JFX-2T6mVapZnqOttag/zh-cn_image_0000002821823283.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB675023444A0D9CBEE8874A2F3880BD29C4EDD23950E5998E93DB2D1B9BB4C2)

### 时间轴控制

DevEco Profiler工具提供了各种丰富的时间轴操作功能：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/HP1-KLPDR_Oe556FwcR6ZA/zh-cn_image_0000002821823287.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB0D223150580CA88CAE8F757486344652B21EE3650A5090ED92A872FD629D6D "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/yDqaTPcDRBK7Dv3qM8nXRA/zh-cn_image_0000002821823307.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D175FBCF3A2BD7779B30317B1AEBB67933BAECE6961C98618E006A7C544AAD)：数据全量展示按钮，点击后时间轴尺度自动调整，将展示会话完整时间范围内的数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/v9-DeT81TFiA7tQfDG1blA/zh-cn_image_0000002793023354.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F3831454CF19BF5A887468786D902CD799816BF5841C59A06B1AAE53F8CD608)：时间轴调整按钮（快捷键为W或使用Ctrl+鼠标滚轮），点击后时间轴所展示的时长将变小，更多数据细节会呈现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/17I3ftL0TcebQ4N57VLugg/zh-cn_image_0000002821823279.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=C74A516CF154995108591AE594738B267E8BA4F12FB5916C3589FE9460E1D9CB)：时间轴调整按钮（快捷键为S或使用Ctrl+鼠标滚轮），点击后时间轴所展示的时长将变大，更易于观测整体数据趋势。

拖动泳道区域下方的滑条（快捷键为A/D或使用Shift+鼠标滚轮），开发者可以调整时间轴所示的时间范围；拖动泳道右侧滑条（或者滑动鼠标滚轮），可以调整泳道上下滚动。具体快捷键使用方式请参见[快捷键](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-shortcut-key)。
> 说明
>
> 仅在已激活的泳道区域可以使用快捷键操作（泳道区域中存在亮蓝色的选中边框即为激活状态）。

### 查看详情面板

当开发者在泳道区域观察到可疑数据后，便可以通过框选或者点选的方式，将相关详细数据展示到详情面板中。泳道中条块状的数据支持点选查看，在泳道区域鼠标点击拖动再释放完成框选。可以在框选的同时按住Alt键，完成框选后时间轴尺度将会自动适应，整个框选时段会充满整个泳道区域，方便聚焦观察被选择的时段。

由于不同的泳道会展示不同维度的数据，因此详情面板展示的数据是来自于泳道区域中被选择的泳道单元。被选中的泳道单元会呈现蓝色，与其他泳道单元有明显差异。此外，当开发者直接选中泳道单元，而未进行框选或点选时，详情面板中会展示整个泳道单元的完整详细数据（效果等同于完整框选该泳道单元）。

### 添加/编辑时间标记

为了便于开发者记录分析出的关键时间点，DevEco Profiler工具提供了两种时间标记功能供开发者使用。

* 方式一：单点时间标记。单击需要关注的时间点，添加的时间标记显示为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/HCBQxOzlT9SqwoCiVjeRng/zh-cn_image_0000002821823313.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=18DD2637E9EC06965455CC994BADAB90CCAEFD32CBBDB385205B4A99657CBB6B)（快捷键为M，颜色可自定义）。
* 方式二：时间段时间标记。鼠标框选要关注的时间段，单击该时间段右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/jJltrlfrQuaXtUM6r3V-zg/zh-cn_image_0000002821823285.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D00634134F5A6369E11F1F5222794E5714456CD1E484D50CA9BEB4BCE86836A)添加时间段起始标记（快捷键为Shift+M，颜色可自定义），如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/7Xt__4mPTMCddjee3eWOAA/zh-cn_image_0000002793023346.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=E90F7BC28C576BB125F7AB7C22791721645CD0BCA278E7B8ED0205E4AF00D099 "单击放大")

标记放置完成后，支持通过快捷键"Ctrl+, "向前选中单个标记，"Ctrl+. "向后选中单个标记；"Ctrl+[ "向前选中时间段的标记，"Ctrl+]"向后选中时间段时间标记。同时，支持通过单击鼠标右键标记按钮，在弹出的标记属性框中修改标记的描述和颜色信息，或者删除标记。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/QhQEA4OMTuSERwq8sKnNAA/zh-cn_image_0000002821743303.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=04B26BA4A39ACBA7F2FDE5DED58BCDA255F20DE9B6E494093F89B42613EDBF19)

此外，工具还提供了查看不同标记之间时间差的能力，只需要先选中一个标记，再将鼠标悬浮在其他标记点上，便可在面板右下角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/QwSV7VH4SZW78JPVIiVRTA/zh-cn_image_0000002792863382.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=83D404B45B9BBCA9E5FB42299AFE890DDC50D39DC17D22EF6EB5911642F34C86)后看到被悬浮的标记点和被选择的标记点的时间差。借助这个能力，开发者能够快速获知一些特定时刻的时间差，这对于分析时间敏感的性能问题尤其有用。

### 收藏泳道

在使用工具分析，可能会遇到泳道过多，导致想分析的泳道单元间隔过远、分析低效的情况，使用收藏功能，可以帮助开发者将关注的泳道单元提拉到泳道区域的顶端。将鼠标悬停在想要收藏的泳道单元之上，出现收藏图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/f3In6XTvSd25gUNlHb0QWQ/zh-cn_image_0000002821743291.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=08003558C7745BE2038298A34D30F4BC731C6E6E61B6A497ACE2D6681B2B934B)，点击该按钮即可完成收藏，再次点击该按钮则取消收藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/MtWMi9irR5yYYigQShtQEA/zh-cn_image_0000002793023352.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=568310AFBDB0C97C5A2B745F2B4156D2F01426FD5EA67BC339671EA9F7FE0D0F)

此外，由于顶部区域空间有限，工具还提供了压缩泳道的能力，点击泳道中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/MQ1FLavrSgyfDVG5p8t8-A/zh-cn_image_0000002793023340.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF4FF9F0E328B39675A370BD5555D6E182BAF1A5B45259895B9CC9A7FDCCEC7B)图标，可以将收藏的泳道进行折叠。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/oAlwH3HhSg2Gcl3QvwBXsQ/zh-cn_image_0000002793023342.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=5570EB29BF4654804110248619A517CE46DE1AC3B810D763451857D8B9AED814 "单击放大")

如果收藏的是父泳道，且泳道标题展示不完整，当鼠标悬浮到泳道标题区，会提示该泳道的泳道标题信息。

如果收藏的是子泳道，当鼠标悬浮到收藏的子泳道标题区，会提示该泳道的父泳道和子泳道标题信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/uU68jV9eTG2ZmGJPiNrBvw/zh-cn_image_0000002792863396.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF8585431321F549FDD3F669FD478CDF186985A9B6DB77FE431EFC7A654C13CD "单击放大")

### 展开/折叠子泳道

工具提供了两种方式展开/折叠子泳道：

1、点击父泳道左边小三角符号![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/r_VJpVY2TrSGOWfQwy44Vg/zh-cn_image_0000002821823311.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=24A6863504C17FA05FAFE7EE661EFBAD8263AF2B5C9E30281F4CC4A87FC69007)。

2、双击父泳道表头区展开泳道。

### 全局搜索

为了帮助开发者迅速查找关心的性能数据，DevEco Profiler工具提供了全局搜索功能。

1. 在搜索框选项区可选择搜索类型，支持搜索泳道和搜索泳道数据，默认搜索泳道数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/mRBUP3owTZaIgwMnBuXJsQ/zh-cn_image_0000002793023338.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=B52667D7D3ECB33D3B93E744AE18956A8723FDEE865BA43CBBBFE52AE01C55AD "单击放大")

2. 搜索泳道数据，在输入内容前或搜索到结果后希望进一步确认搜索范围，可以选择在全时段内搜索或者在框选的时间范围内搜索；也可以选择在所有泳道内搜索或者在选择的泳道范围内搜索。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/UX3wcQ57TO2vqZmA7jDLvg/zh-cn_image_0000002821823295.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=34FECFC3451399FDD4F7431A245F3AB25E19C77B348DA654C44E27D8848B5ED5 "单击放大")

3. 可以点击**Cc** 按钮，设置输入的关键字是否忽略大小写，默认为忽略大小写，点击时可自动重新触发搜索，搜索结果数量会显示在搜索栏右侧。有搜索结果的关键字会自动被记录到历史记录中，开发者可以通过点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/dIEszWc2RgeJ_uH-pXst2g/zh-cn_image_0000002793023358.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FFC3E70CF8ED150C29BD795E3433B42B278F96F341AA51D98CDB0EB52237944)或者![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/WnpTI9NmQzOZAdXDiGkadg/zh-cn_image_0000002792863406.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B2121E9C2AE6B0C0816C7B70056F355BB367B96B6E1CD691C1FB3B847E4B984)按钮，向前向后查看搜索结果，泳道区域会自动跳转到对应的结果位置并为开发者选中该结果，详情面板中会自动刷新出相应详细数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/0T9AkHV4QYWGP7sOTzon7w/zh-cn_image_0000002792863380.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BF0CEF23DAB2EF74C9DB9A15B1D293CA101EAD03CCC8D2C7825623B1EE2D15C "单击放大")

### 离线符号解析

为便于开发者分析Native的函数热点，工具提供了符号导入的能力，开发者可以点击工具控制栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/8w8D1kpqTyC4dTDCbMeGgA/zh-cn_image_0000002793023348.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=16612AF1E1FCB9B27807ACE157278796A0863546B5B7AD60B571BB0B6ADC8D14)按钮，选择带有调试信息的so库导入，之后工具会利用此信息，将采集到的函数偏移信息转换为对应的源码符号（包括系统so库、用户自编译的so库、三方库）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/xX6PgkA0Qfye5mzWb_eE_A/zh-cn_image_0000002821823281.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=A093A76F2A823B46ED6CE7DEE56CD938899D1500255C936E0E4EF3833CC46073 "单击放大")
> 说明
>
> * 离线导入携带符号表信息的so库，需要严格保证与release版本的so库保持同一优化等级（如-O1, -O2, -O3等），可以在CMakeLists.txt文件中查看或配置编译优化等级。
> * 离线导入携带符号表信息的so库，需要尽可能与release版本的so库编译选项保持一致，防止so库起始地址不一致，影响解析正确性。

### 源码跳转

找到问题源码是调优过程中最为关键的一环。针对详情面板中所展示的函数栈帧信息（如下图所示），双击栈帧节点，工具便会在编辑器中打开相关源码文件，并定位到对应行号。此功能正常使用的前提是用于抓取性能数据的应用，是在DevEco Studio的当前工程开发编译，且相关源文件位置并未改变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/wAxIAG56TA2fcRArVdp0AQ/zh-cn_image_0000002821823299.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F5BC62E47D5D0B9016A25BC56143DCA1B978AFE2443022BDE2C7C739D2CC27C)

