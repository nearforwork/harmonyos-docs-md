# 新闻阅读类

新闻阅读类应用，本质是信息的聚合。首页、详情页、阅读小说类页面是此类应用的典型核心场景。在宽屏设备中，首页需要进行延伸布局、重复布局等适配，以确保浏览效率更高；详情页使用左右布局往往能获得更舒适的阅读方式，达到边看边评的效果。阅读小说类页面适配时， 页面布局能够根据屏幕尺寸自动调整，保证用户在不同设备的阅读体验。

## 新闻类

### 首页

**首页的响应式布局**

新闻信息流页面，应充分利用宽屏的优势，显示更多内容。可通过延伸布局、重复布局、瀑布插卡流布局等达到更好的宽屏浏览体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/--524aQaRae3iYYiJOdkRg/zh-cn_image_0000002330924842.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=16E900A02B449438EB455ED1B3A424705F1BCD9252858F0F97C608548A1DD88C "点击放大")

本场景的开发指南，请查阅[一多开发实例（新闻阅读类）- 首页推荐](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-news-read#section14315171817575)。

**顶部文字要闻：**采用挪移布局，将下方的新闻挪到右侧，在折叠屏、平板上依次递增一列 (折叠屏 2 列，平板 3 列)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/bMCJrcKYT8675MwjIZhkLA/zh-cn_image_0000002364843209.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0582E67FCF39294031C5BA92297E283C404A84BDD91EE5ACA94D72101A78D67 "点击放大")

挪移布局的开发指南，请参阅[典型布局场景。](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout)

**新闻大图卡片：**

范式 1：采用延伸布局，图片比例可跟随屏幕尺寸自适应变化，同时显示更多卡片数量。

范式 2：折叠屏采用杂志化卡片样式，直接露出新闻标题和摘要，平板可显示更多的宽卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/U22CwyVWSY-4H7QcQVFkFw/zh-cn_image_0000002364803325.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=03431670E1900CD6436D0C38F453C822BA43D8DABDBD36D0113BBEA7F36CF981 "点击放大")

延伸布局的开发指南，请参阅[自适应布局。](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout)

**上文下图：**在折叠屏上保持原有布局，在平板及更宽的设备上重复布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/wUYHVizfQhCGBqHJGwMYqw/zh-cn_image_0000002330765058.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=80E02DF9525770CAF124AA6C6513BA8733FBD47C6267EFD6C5BAA36F2BFFA3B7 "点击放大")

**左文右图：**手机上的单列信息，在折叠屏和平板上重复布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/PQJvvC-DTFKSx2rYjII0bg/zh-cn_image_0000002330765034.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB8B29E4DA40748051B074C5766FA9A66555ACEB2C05C8B696218DCF7141FB24 "点击放大")

重复布局的开发指南，请参阅[典型布局场景](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-page-layout)。

**竖向视频卡片：**手机上的左图右文卡片，在折叠屏和平板上显示更多列该卡片内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/wp1-0a7OSzWupNZh3Mdeng/zh-cn_image_0000002330765046.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0F5406E01EFA2AA3F09C2769CBACA2887541892D38A4938AE65D104BDC58276 "点击放大")

**大视频类新闻：**

范式 1：在折叠屏、平板上依次递增一列 (折叠屏 2 列，平板 3 列)，保证屏幕空间利用率。

范式 2：通过在大屏上通过挪移布局和添加摘要的方式，从上下布局自动切换为左右布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/A5fscGOHQ82-IJlYcvmZPw/zh-cn_image_0000002330924874.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC72E43BBD16A7E5E78E95E15095C07F3D23536702EF9B6859479DADED271FC7 "点击放大")

**横向滑动小视频：**该结构支持横向滑动，建议采用延伸布局，随着屏幕面积的增加，一屏显示更多小视频数量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/Qs1TV8lnTA29FQ81THARkA/zh-cn_image_0000002330765018.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17ED127BEEFEB61165712248D57C7D2A2AC0177D401A261EB3DE071C8E954D5 "点击放大")

**首页的创新布局**

**列表变瀑布流**

手机上的图文列表布局，无论是上文下图还是左文右图，在折叠屏和平板上切换为瀑布流布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/kQtRaNByQ62hNE-8esIsjA/zh-cn_image_0000002330924894.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=085B0FAF87B11268EDE5DF84FF4EB0FB40A45FC00265311EBBF2BAF3ACAAB870 "点击放大")

本场景的开发指南，请查阅[一多开发实例（新闻阅读类）- 精选发现](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-news-read#section195858247711)。

**列表变宫格**

手机上的列表结构的新闻，在宽屏设备上切换为宫格布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/9Mn_dKpTTki8h0qVU95vtw/zh-cn_image_0000002330924826.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=E15809A43C3D3D4B4B54C874E129D980F4E7E98C0AC10A942483B65199427F33 "点击放大")

**全屏新闻变瀑布流**

刷新闻是近年来出现一种新型新闻阅读模式，可以让用户沉浸地阅读新闻，但在宽屏设备上图片直接放大会导致图片过高，一屏幕内信息量太少的问题。建议针对本场景，可采用手机上的全屏新闻，在宽屏设备上自动切换为瀑布流布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/CbY-5T4yQQ-YRoSiG0GW7Q/zh-cn_image_0000002330924846.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=559DB5D68721B52B49376A9FB820BDB244DE06936284674A6D6D44B5B7F80BE5 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (新闻阅读)-刷新闻](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-news-read#section16811756205811)。

### 新闻详情页

**边看边评**

当用户阅读新闻详情时，为确保沉浸式阅读体验，默认全屏图文显示，保持两侧边距适中，避免图文内容左右留白。同时，为确保更高的屏幕空间利用率建议采用挪移布局，将评论区挪移到新闻右侧，实现边看边评的效果。建议允许用户手动切换布局，提供更自由的新闻阅读体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/YTOo3P9HQ1K9Vc83PH6b8w/zh-cn_image_0000002330924830.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=29F9F04D5D0A1B4338B18B5808694A12F388C65DC7839F5F114E7E7A3252F12A "点击放大")

折叠屏上建议按照约 6:4 的正文与评论的宽度比例，平板和更大尺寸的屏幕设备上建议右侧评论区固定 480vp 的宽度。

通过按钮切换布局的示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/P6CGoerfT5KmE5FUUc1MhA/zh-cn_image_0000002330765070.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=F52D8D088E49DCE5E0A6007F81C2FFC03C98741298BD4479DC23E777525E3276 "点击放大")

当评论内容少时，评论下方可露出更多相关内容的示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/3ctpSveuTse_lkD8bQfYAA/zh-cn_image_0000002330765022.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=D636CFA8D9518D1C0DE452FAD61937BC793B356510EC818E618AB42E9572DB47 "点击放大")

在折叠屏和平板上，竖向或者方形图片经常出现图片过高导致一屏显示不完整的情况，严重影响浏览效率。针对本情况，建议竖向图片高度约 0.6 倍屏幕高 ( 超长图除外) 。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/UFu5_vtcRHC3ztYfFSiNvQ/zh-cn_image_0000002364843153.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=0909B8B392ED87D83F2EFE4578A73C6064434F0496681DF5A0CA10E73109E47B "点击放大")

本场景的开发指南，请参阅[一多开发实例（新闻阅读类）- 新闻详情](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-news-read#section14945393581)。

**沉浸浏览**

在新闻详情页，建议通过上滑时隐藏标题栏、工具栏，下滑或停留超过一定时长恢复显示标题栏、工具栏的方式，提供更沉浸的浏览体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/2CZHzsntSWeNoOXV7PSdGA/zh-cn_image_0000002623531939.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=627E729C1CC62A649696BEBF197A44E19BD1BF741DBF72B7AB7280DECFEE21B0 "点击放大")

**文字大小调节**

在阅读新闻时，为满足不同用户群体对于文字大小和浏览效率的诉求，建议支持通过双指缩放调整文字大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/Iedm6XToQMyyeDMYLE3_Xw/zh-cn_image_0000002623691877.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=D032888F022D4C0C8B55EDB86AB5378503B369181E7F5BE58E91F967ECFBDB61 "点击放大")

## 阅读类

在该场景下，需充分考虑多设备兼容性和舒适便捷的阅读体验。针对不同页面场景，我们要找到合适的页面布局，以提升在不同设备上的用户体验。

### 书架

**重复布局**

书架是阅读场景的常用页面，根据不同设备的屏幕尺寸，调整书架的布局和元素大小。在折叠屏及平板上，建议采用重复布局，增加一屏书籍显示数量，以容纳更多的书籍信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/J1USeo6tRWeuucUwf9gH4g/zh-cn_image_0000002593092722.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=29B3339B480E4D0F860B2610C6E66AAD1B98A7E7E69AE632DD76C0D9C019D3B2 "点击放大")

**沉浸浏览**

在浏览书籍列表时，建议采用沉浸浏览的方式：上滑时隐藏标题栏、工具栏，下滑或停留超过一定时长恢复显示标题栏、工具栏的方式，提供更沉浸的浏览体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/wNwiiNYITp6cT31AOeZ09A/zh-cn_image_0000002624854917.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=A162D3D8116758E91D114C10450E32F3DBB39441C5F5BD199589CC78F1DC3F19 "点击放大")

### 书籍简介

简介提供了书籍的主要内容概述，帮助读者快速了解书籍的主题、风格和故事梗概。在折叠屏和平板上，可以考虑双页显示，即左右两块阅读区域，提高阅读效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/0IljXg7HQLmevmTvWwdVSQ/zh-cn_image_0000002330924838.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A2490517BF155A7F06023122587FD7A825B23D6A25103D7DF2007EA2D56132F "点击放大")

### 阅读器

**默认布局**

随着屏幕变宽，阅读内容可以考虑采用双页布局的方式，避免 1 行文本字数过多导致阅读困难。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/lXCEjdzaTc6Ek81d4Zy8LQ/zh-cn_image_0000002591913922.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AA338E7BF7362A3FDFD60E6C6AAFC4EF18E26D1CD1EC96FC56D6D79C8AE3F2A "点击放大")

屏幕双边宽度小于 840vp 的设备，建议在竖屏、横屏下统一默认单页布局。

屏幕任意一边宽度大于 840vp 的设备，建议在竖屏下保持单页布局，横屏下默认双页布局，支持手动切换为单页。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/hAFRB2x2TmWZ10_PdrOngA/zh-cn_image_0000002622433489.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=0103CD68EFBEB25552F671840481E68B716B670C3741525A2C4E36CE05104016 "点击放大")

**默认字号**

阅读页提供合理的初始默认字号大小以保障舒适的阅读体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/eKyxMF4XQ9SUKIsGPLSeBA/zh-cn_image_0000002622387561.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=27A4CC1C65A9E39A7AD87C0E107AE7952470493A422DA39824C228D1EBC405D3 "点击放大")

屏幕双边宽度小于 1140vp 的设备，默认字号 S 级推荐值为 22fp，建议范围 18fp~24fp。

屏幕任意一边宽度大于 1140vp 的设备，默认字号 S 级推荐值为 24fp，建议范围为 20fp~28fp。

**文字大小调节**

在阅读页中，文字大小舒适度至关重要，建议可以通过双指缩放的交互方式，来达到快速切换文字大小档位的目的，提高操作效率。

**对比度**

较高的颜色对比度可以使内容更容易阅读。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/V97cdx-MRzO0ugBn3tjK4A/zh-cn_image_0000002591867978.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=F30FBB37FF46F4559D78010D7467B20156DB68BAA51E53782D5111C1C9EAEA67 "点击放大")

文字与背景的颜色对比度建议：

浅色背景时对比度大于 3:1，S 级推荐值为 4.5:1。

深色背景时对比度大于 5:1，但不超过 15:1。

**默认行高**

阅读内容时，行高和段间距进行适当留白可以稳定用户连续阅读的视线动向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/lWoSp_uETFyX0I64DaWeYA/zh-cn_image_0000002591867976.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=3011167E7DF2C4F5B08C2EE6D123C6B2CDAA0890492474B8D2D92FA37916EE92 "点击放大")

建议行高跟随字号大小线性变化，初始默认行高 S 级推荐值为 1.9 倍字号，建议范围为 1.5 倍字号~2.3 倍字号。

建议段间距跟随行高大小线性变化，取值为行高的一半。

### 搜索

在不同设备上，搜索推荐应能自动调整展示形式。例如，手机和折叠屏上全屏显示推荐内容，平板上则可以考虑窗口化显示，即在搜索框下方以浅层窗口的样式出现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/AX1CAPVaQN2fVZ7fyKP6uA/zh-cn_image_0000002593092812.jpg?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=64CC0A461929FD94406AC08A22F79D4C3FFA4975D122786A112E071BF2EFF1D7 "点击放大")
