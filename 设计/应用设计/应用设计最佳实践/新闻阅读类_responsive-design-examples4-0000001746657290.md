# 新闻阅读类

新闻阅读类应用，本质是信息的聚合。首页、详情页、阅读小说类页面是此类应用的典型核心场景。在宽屏设备中，首页需要进行延伸布局、重复布局等适配，以确保浏览效率更高；详情页使用左右布局往往能获得更舒适的阅读方式，达到边看边评的效果。阅读小说类页面适配时， 页面布局能够根据屏幕尺寸自动调整，保证用户在不同设备的阅读体验。

## 新闻类

### 首页

**首页的响应式布局**

新闻信息流页面，应充分利用宽屏的优势，显示更多内容。可通过延伸布局、重复布局、瀑布插卡流布局等达到更好的宽屏浏览体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/--524aQaRae3iYYiJOdkRg/zh-cn_image_0000002330924842.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=837538F80CE40D05916813FE869D3C22C7BD70D2CC8F0E3868A9898E82FF34F8 "点击放大")

本场景的开发指南，请查阅[一多开发实例（新闻阅读类）- 首页推荐](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-news-read#section14315171817575)。

**顶部文字要闻：**采用挪移布局，将下方的新闻挪到右侧，在折叠屏、平板上依次递增一列 (折叠屏 2 列，平板 3 列)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/bMCJrcKYT8675MwjIZhkLA/zh-cn_image_0000002364843209.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9C40E3C8FF172249857E6B4A94B4AD137CE5BD359E59DAAF9CBB40ABCC72AB9 "点击放大")

挪移布局的开发指南，请参阅[典型布局场景。](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout)

**新闻大图卡片：**

范式 1：采用延伸布局，图片比例可跟随屏幕尺寸自适应变化，同时显示更多卡片数量。

范式 2：折叠屏采用杂志化卡片样式，直接露出新闻标题和摘要，平板可显示更多的宽卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/U22CwyVWSY-4H7QcQVFkFw/zh-cn_image_0000002364803325.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=06AF4D130E3E7415A0DFDFCAF798F30478D6F23E7154CB3C61F17744A2606FC9 "点击放大")

延伸布局的开发指南，请参阅[自适应布局。](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout)

**上文下图：**在折叠屏上保持原有布局，在平板及更宽的设备上重复布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/wUYHVizfQhCGBqHJGwMYqw/zh-cn_image_0000002330765058.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=E06F4080BF66E4B72F84F8D4BCECD97D3D228EDB2AB67FB64BCC2595FE2BDEDF "点击放大")

**左文右图：**手机上的单列信息，在折叠屏和平板上重复布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/PQJvvC-DTFKSx2rYjII0bg/zh-cn_image_0000002330765034.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F49031CABA1DE974C251925BDDBB374B89C3DF17AD04DDBE6B69B0CD0EDBE13 "点击放大")

重复布局的开发指南，请参阅[典型布局场景](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout)。

**竖向视频卡片：**手机上的左图右文卡片，在折叠屏和平板上显示更多列该卡片内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/wp1-0a7OSzWupNZh3Mdeng/zh-cn_image_0000002330765046.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AC0B23AA925871F0B900024268B68C41C14856EE9518054B859B3B58FC6BC1C "点击放大")

**大视频类新闻：**

范式 1：在折叠屏、平板上依次递增一列 (折叠屏 2 列，平板 3 列)，保证屏幕空间利用率。

范式 2：通过在大屏上通过挪移布局和添加摘要的方式，从上下布局自动切换为左右布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/A5fscGOHQ82-IJlYcvmZPw/zh-cn_image_0000002330924874.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=C61CF4C5AF963989BB6F99996F5108C34B4C164C53B629BCB12B7A2464D97586 "点击放大")

**横向滑动小视频：**该结构支持横向滑动，建议采用延伸布局，随着屏幕面积的增加，一屏显示更多小视频数量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/Qs1TV8lnTA29FQ81THARkA/zh-cn_image_0000002330765018.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1EFD06D35D0EBB838AEB6AF971CEA51CB0011C32F3515C3F603D49632D80B51 "点击放大")

**首页的创新布局**

**列表变瀑布流**

手机上的图文列表布局，无论是上文下图还是左文右图，在折叠屏和平板上切换为瀑布流布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/kQtRaNByQ62hNE-8esIsjA/zh-cn_image_0000002330924894.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DA46D0904AEEB352AE1069D755DDF85C83A03AA7A1AFF95378947A87472B7DE "点击放大")

本场景的开发指南，请查阅[一多开发实例（新闻阅读类）- 精选发现](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-news-read#section195858247711)。

**列表变宫格**

手机上的列表结构的新闻，在宽屏设备上切换为宫格布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/9Mn_dKpTTki8h0qVU95vtw/zh-cn_image_0000002330924826.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=349A1489FAED0408D2C97DA175384293C0F7A08E639D39234C4EAFCE8B89FAA9 "点击放大")

**全屏新闻变瀑布流**

刷新闻是近年来出现一种新型新闻阅读模式，可以让用户沉浸地阅读新闻，但在宽屏设备上图片直接放大会导致图片过高，一屏幕内信息量太少的问题。建议针对本场景，可采用手机上的全屏新闻，在宽屏设备上自动切换为瀑布流布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/CbY-5T4yQQ-YRoSiG0GW7Q/zh-cn_image_0000002330924846.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=E34F5A38E346482F7FF976520EF8CE1BF5993C637668F29DCD9537E76C35EC75 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (新闻阅读)-刷新闻](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-news-read#section16811756205811)。

### 新闻详情页

**边看边评**

当用户阅读新闻详情时，为确保沉浸式阅读体验，默认全屏图文显示，保持两侧边距适中，避免图文内容左右留白。同时，为确保更高的屏幕空间利用率建议采用挪移布局，将评论区挪移到新闻右侧，实现边看边评的效果。建议允许用户手动切换布局，提供更自由的新闻阅读体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/YTOo3P9HQ1K9Vc83PH6b8w/zh-cn_image_0000002330924830.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=49719BCD5769C937837D8E4164E1971508D0C97C5E98A37784F70658CEB735DA "点击放大")

折叠屏上建议按照约 6:4 的正文与评论的宽度比例，平板和更大尺寸的屏幕设备上建议右侧评论区固定 480vp 的宽度。

通过按钮切换布局的示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/P6CGoerfT5KmE5FUUc1MhA/zh-cn_image_0000002330765070.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DCE200771CF7A4D06CDC6444DBBE079761A4506C28FE5917A8748604EFE8CB6 "点击放大")

当评论内容少时，评论下方可露出更多相关内容的示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/3ctpSveuTse_lkD8bQfYAA/zh-cn_image_0000002330765022.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=C29469C4DC8DEB4746210B50D68FD2D3DB0770DE05E52503A25B7A0C0DA6F1EE "点击放大")

在折叠屏和平板上，竖向或者方形图片经常出现图片过高导致一屏显示不完整的情况，严重影响浏览效率。针对本情况，建议竖向图片高度约 0.6 倍屏幕高 ( 超长图除外) 。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/UFu5_vtcRHC3ztYfFSiNvQ/zh-cn_image_0000002364843153.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC85470A83DCC1BE0D2DC999B4B646E3225C7A68C7C2F9DF792DA4E5E9D17E09 "点击放大")

本场景的开发指南，请参阅[一多开发实例（新闻阅读类）- 新闻详情](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-news-read#section14945393581)。

**沉浸浏览**

在新闻详情页，建议通过上滑时隐藏标题栏、工具栏，下滑或停留超过一定时长恢复显示标题栏、工具栏的方式，提供更沉浸的浏览体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/2CZHzsntSWeNoOXV7PSdGA/zh-cn_image_0000002623531939.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4F4944549C399BF129A25C1E82FA078E76C408DCEB4AB4F13C4E10AEFB1C72B "点击放大")

**文字大小调节**

在阅读新闻时，为满足不同用户群体对于文字大小和浏览效率的诉求，建议支持通过双指缩放调整文字大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/Iedm6XToQMyyeDMYLE3_Xw/zh-cn_image_0000002623691877.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F5468F1B5678E8D9621F295BBFB2C69EF1AB39864BC04F5AA980A037DE81009 "点击放大")

## 阅读类

在该场景下，需充分考虑多设备兼容性和舒适便捷的阅读体验。针对不同页面场景，我们要找到合适的页面布局，以提升在不同设备上的用户体验。

### 书架

**重复布局**

书架是阅读场景的常用页面，根据不同设备的屏幕尺寸，调整书架的布局和元素大小。在折叠屏及平板上，建议采用重复布局，增加一屏书籍显示数量，以容纳更多的书籍信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/J1USeo6tRWeuucUwf9gH4g/zh-cn_image_0000002593092722.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=80CBAC14E2D6A63DC23A0FFCC377B8660D75CACFD556B3D587C7CAF4B622C78C "点击放大")

**沉浸浏览**

在浏览书籍列表时，建议采用沉浸浏览的方式：上滑时隐藏标题栏、工具栏，下滑或停留超过一定时长恢复显示标题栏、工具栏的方式，提供更沉浸的浏览体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/wNwiiNYITp6cT31AOeZ09A/zh-cn_image_0000002624854917.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5B1F8393A58719DBD73F6B593984505C54891727741DEBEEFC55917B730119F "点击放大")

### 书籍简介

简介提供了书籍的主要内容概述，帮助读者快速了解书籍的主题、风格和故事梗概。在折叠屏和平板上，可以考虑双页显示，即左右两块阅读区域，提高阅读效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/0IljXg7HQLmevmTvWwdVSQ/zh-cn_image_0000002330924838.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=815BDEFA80F38D9FB201C9F4A231D94A151B58E7583C0AB9667053288891138F "点击放大")

### 阅读器

**默认布局**

随着屏幕变宽，阅读内容可以考虑采用双页布局的方式，避免 1 行文本字数过多导致阅读困难。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/lXCEjdzaTc6Ek81d4Zy8LQ/zh-cn_image_0000002591913922.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC3D664CC673F257FAB9DD53A4C2D2C8202A42C67E7F368BE92785AA656AA6E7 "点击放大")

屏幕双边宽度小于 840vp 的设备，建议在竖屏、横屏下统一默认单页布局。

屏幕任意一边宽度大于 840vp 的设备，建议在竖屏下保持单页布局，横屏下默认双页布局，支持手动切换为单页。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/hAFRB2x2TmWZ10_PdrOngA/zh-cn_image_0000002622433489.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8C9E02DA09C8AF68ABF8DE7A1E009887F23CE21751F4716D1105FD3846333CE "点击放大")

**默认字号**

阅读页提供合理的初始默认字号大小以保障舒适的阅读体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/eKyxMF4XQ9SUKIsGPLSeBA/zh-cn_image_0000002622387561.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=4310CCF7FC97663BC2F683D1A3D2B6FC2257B29140457B13603BB5971B8FE1C9 "点击放大")

屏幕双边宽度小于 1140vp 的设备，默认字号 S 级推荐值为 22fp，建议范围 18fp~24fp。

屏幕任意一边宽度大于 1140vp 的设备，默认字号 S 级推荐值为 24fp，建议范围为 20fp~28fp。

**文字大小调节**

在阅读页中，文字大小舒适度至关重要，建议可以通过双指缩放的交互方式，来达到快速切换文字大小档位的目的，提高操作效率。

**对比度**

较高的颜色对比度可以使内容更容易阅读。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/V97cdx-MRzO0ugBn3tjK4A/zh-cn_image_0000002591867978.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=743CFE6EA1A40FBF06E5F5897C6B200DB70A06AF8EEDB01B10E3785E5391F6AC "点击放大")

文字与背景的颜色对比度建议：

浅色背景时对比度大于 3:1，S 级推荐值为 4.5:1。

深色背景时对比度大于 5:1，但不超过 15:1。

**默认行高**

阅读内容时，行高和段间距进行适当留白可以稳定用户连续阅读的视线动向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/lWoSp_uETFyX0I64DaWeYA/zh-cn_image_0000002591867976.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B089BAA80E3EEB314ACFBAFE94C3F775FD38F2AB7F094F4AE20328E55712CB1 "点击放大")

建议行高跟随字号大小线性变化，初始默认行高 S 级推荐值为 1.9 倍字号，建议范围为 1.5 倍字号~2.3 倍字号。

建议段间距跟随行高大小线性变化，取值为行高的一半。

### 搜索

在不同设备上，搜索推荐应能自动调整展示形式。例如，手机和折叠屏上全屏显示推荐内容，平板上则可以考虑窗口化显示，即在搜索框下方以浅层窗口的样式出现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/AX1CAPVaQN2fVZ7fyKP6uA/zh-cn_image_0000002593092812.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE433696BFE50875DD6E1DA44FBA2B6BFC9A6DEC2268E281D822AA1197706B38 "点击放大")
