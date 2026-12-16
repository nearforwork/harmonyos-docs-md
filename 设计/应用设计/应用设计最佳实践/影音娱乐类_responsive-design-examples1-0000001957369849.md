# 影音娱乐类

长视频、短视频、直播、音乐等类型的应用或业务场景很常见。这类场景的核心都是沉浸式的视频播放和互动，围绕此核心场景，此类应用有如下特点：

* 海量视频内容资源 (一应俱全)
* 沉浸式视频播放状态 (持续粘性)
* 简单的信息架构，层级扁平 (适合做特殊设计优化)
* 快捷的手势交互，易学，沉浸感强 (操作流)
* 注重作者与观赏者的互动 (社交因素)
* 探索延展相关业务：多方同台直播、视频内商品推广 (商业机会)

## 长视频

### 沉浸式广告

在视频应用中，首页顶部往往会有广告内容。针对影音场景，使用沉浸式广告图可以达到更好的沉浸式体验效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/YM-y8oDuSomGHmGykpJbMg/zh-cn_image_0000002330765322.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=1384C977F9A8EBBAB0765AC282B6D60E2393CA9FB546FBFF9E54B753E65F6B63 "点击放大")

### 自适应广告卡片

也可以使用卡片样式的广告图，在宽屏设备上广告卡片延伸布局，同时结合设备的物理尺寸适当进行广告卡片的形变，广告图内容自适应裁剪。需要确保卡片样式的广告图在多端都有较好的显示效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/ctpVC8mpTSu7Em5AIIwmVg/zh-cn_image_0000002594850172.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=64B495A1EE8918C78BDD985D7B471294A59926024B520F54B9C1EF5CED1EA0D6 "点击放大")

除了广告卡片的自适应形变外，还可以基于设备物理尺寸进行广告卡片的布局创新。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/JwezRfEJQzm69n192-sqbA/zh-cn_image_0000002594831342.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEA90163B8EA078A362866511F035C499242195CDAA3EFB5EEDDF8A9CDDC4D45 "点击放大")

本场景的开发指南，请参阅[一多开发实例(长视频)-首页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#section109591922155720)。

### 可缩放宫格卡片

视频应用首页通常会有宫格卡片，通常折叠屏和平板竖屏最佳 3 列卡片，平板横屏最佳 5 列卡片。为满足不同用户群体对于卡片大小和浏览效率的诉求，宫格或瀑布流的布局建议支持通过双指缩放进行卡片列数的调整。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/LdHPCFFpSlCuCrpJlopFRg/zh-cn_image_0000002594671474.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=5066C2C271A5284F5565A549CBDD855593C03FEA9E4F6748B9B53F5FCF41A84A "点击放大")

本场景的开发指南，请参阅[一多开发实例(长视频)-首页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#section109591922155720)。

### 长按播放预览

长按视频卡片后，可进行视频内容的播放预览，并针对该视频内容提供一些快捷操作菜单。应用根据业务诉求自定义长按后的菜单项内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/JJBYozF6TTuG2anam_Eyuw/zh-cn_image_0000002625110995.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=235037D0A3FDBBDDE536E07D1489513F1ADB83ADAC0D2B1027C373B2657AFAC1 "点击放大")

本场景的开发指南，请参阅[一多开发实例(长视频)-首页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#section109591922155720)。

### 浅层级搜索

在应用内进行搜索时，建议原页面内容和搜索页面的层级不切换，搜索框一镜到底的变化，提供更轻的搜索体验。同时充分利用搜索推荐页、搜索结果页在宽屏设备上显示面积大的优势，提升搜索效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/l9cGRSeTTYGtIRxX5hdDnA/zh-cn_image_0000002625110999.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=24585844D7C01C52D6472A252AE721439E6207096CB9BF7651EEF08210C55EF6 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/22ONkeMgTyWA_WKpFznhAg/zh-cn_image_0000002625190843.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=E581F9E85C865D7F4B9AA06BDD51C348733DDFC54B4CDF095F3B8043FF30E08E "点击放大")

本场景的开发指南，请参阅[一多开发实例(长视频)-搜索页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#section1932711221013)。

### 边看边评

看视频时，经常会有同时看评论的诉求。在折叠屏上，可向上拖动调整评论区高度，提供更大的评论区域；在平板横屏时默认右侧显示评论区域，可向左拖动调整评论区宽度，提供更大的评论区域；在电脑设备上可自由调节视频应用窗口尺寸，视频和评论区域的布局跟随窗口尺寸自适应调整。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/WTz7ptJiTKCIeDOE5Dzfvw/zh-cn_image_0000002594671482.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=394526652D2C1F8B8C57DCF8CB94085BAF19EC347ED9941B1983EBB7F49382DB "点击放大")

本场景的开发指南，请参阅[一多开发实例(长视频)-视频详情页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#section9259381113)。

### 沉浸全屏播放

全屏播放视频，上下有黑边时，弹幕仅在上方黑边区域内显示；上下没有黑边时，建议在视频画面内显示的弹幕不要太多。电脑设备上播放视频时，建议支持沉浸式窗口样式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Ndx17owsQnuK_wT3SCbMTg/zh-cn_image_0000002330925170.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=708116BC10235EC3515202AA297A6A5EB4E7D657CEA16BDFBBB68DEE70EA5BDE "点击放大")

全屏播放视频时，点击选集、倍数等操作，通过侧边或底部面板的方式来呈现临时的操作内容。

在手机横屏、折叠屏折叠态横屏、平板和电脑上，从屏幕右侧触发侧边面板；在折叠屏展开态从屏幕底部触发底部面板，展开态和悬停态的体验一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/Loszv4W6TRSqufyhfBQs8w/zh-cn_image_0000002594671490.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=C93520B873D6160925B8F2E7FBD40EE26F255B5353A798C7421227B6551A0115 "点击放大")

在类似折叠屏展开态这种方形尺寸屏幕的设备上，点击"全屏播放"按钮，视频画面不旋转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/c7eFnhqZQpWWJ8s7_3Qicg/zh-cn_image_0000002594831480.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCF649A388C997F686C27BA02FE85F7DE88B8B31D73A05BE3B576E763C59E019 "点击放大")

### 视频悬停播放

在折叠屏展开态，全屏播放视频或在视频详情页播放视频时，将设备折叠，以上两种情况均自动切换至悬停态的沉浸播放视频体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/SS71i2YuRKa67IajPbmgjw/zh-cn_image_0000002594831484.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=C340EBECCCA1113F99570AB66183B2BB9E7B381A8145009F28AF14A3579B7FAA "点击放大")

本场景的开发指南，请参阅[一多开发实例(长视频)-全屏播放页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-video-app#section2899145416113)。

## 短视频

### 侧边面板边看边评

浏览短视频同时看评论是常见的操作，在宽屏设备上可以通过侧边面板为用户提供更好的边看边评体验。

在手机和折叠屏上，默认全屏显示短视频内容，点击评论按钮后分别在底部或侧边展开评论面板。在平板和电脑上由于屏幕足够宽，可直接显示短视频的评论内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/1et_Jks0QASCuOJg9_F7CA/zh-cn_image_0000002625191103.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=310ED9D1388859FBD59CA2DAAFC6912C9B0E851AD4EB127A750AD0BF06B746A6 "点击放大")

在手机或折叠屏上，点击评论按钮展开评论面板：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/rXKdjBgSTPmMeNA2zvAgOA/zh-cn_image_0000002625209753.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=647D29870F277E9B53A76C067695E2208CC0C11706927E4C6A0B3D17A04C02E2 "点击放大")

查看横向短视频时，点击展开评论：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/2ca3Jyf8Rea8T8N7SMapgQ/zh-cn_image_0000002594671824.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3CDED472B1D8A36DC0BC05237CEDDC81D3E887BCE4D6902C0EF5642D4CF632F "点击放大")

同时显示短视频和评论时，建议支持继续上滑切换短视频内容：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/pLRTcwm-THuoh1Ws8TU-7w/zh-cn_image_0000002594831758.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=91DA2A347A617022E420ED9E79E4F636426CCADCC1F8BC9393DE6A4DBAF5B27F "点击放大")

本场景的开发指南，请参阅[一多开发实例(短视频)-评论页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-short-video-app#section093743919159)。

### 侧边面板个人详情

还可以在侧边面板显示个人详情页，提供快速切换视频的体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/t9m5-uh8SAKQfNFmkpt9Wg/zh-cn_image_0000002625191201.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=F90159EF7309F97FA4089DAA34766EE6508E8CF543CA36934ED5F7D5BBF4B72D "点击放大")

多端的个人详情页面：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/DLaMbT9SRbiyl0G79yKjCQ/zh-cn_image_0000002625191407.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A741326096B2ADCDA240DA977F3E71E55DF505312FE23BFED5615AA052F760E "点击放大")

本场景的开发指南，请参阅[一多开发实例(短视频)-个人作品页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-short-video-app#section1911216483325)。

### 侧边面板快捷手势

在通过宫格瀑布流界面点击进入的视频播放页中，可以提供全局滑动手势，帮助用户实现更浅层的浏览、筛选体验。

* 在屏内右滑，调出左侧侧边面板，呈现上一级的宫格瀑布流，切换其他视频播放；
* 在屏内左滑，调出右侧侧边面板，呈现下一级的个人详情页，挑选该博主的其他视频播放。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/mZta6j9dTr-W-OpNs2v3dg/zh-cn_image_0000002594672088.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=B021AE8205D5A3E9712B6FDA7BBF1C09FBBF7AEBEFF016ED9DF9F71D428B54D1 "点击放大")

需注意，应用在划分快捷手势热区时，需避开全局系统返回手势热区。

系统返回手势在屏幕两侧的热区宽度均为 16vp，多端保持一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/fQf0tPqLQ7CQwQS43xueUA/zh-cn_image_0000002625111595.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=64A88C26135C652D45E75F087ED7D768799D5A47C235C1DF5B14EB1326315E17 "点击放大")

多端的宫格瀑布流页面：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/IQFA4euXSVaxQ2575qX-xQ/zh-cn_image_0000002625111605.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FC4856CEDA3E30047E51441489FA5088B2EC3D6C299C1D2693DA7B05F55AA23 "点击放大")

### 画中画体验

建议支持画中画能力，用户可在浏览其他内容的同时通过悬浮小窗继续观看视频。

* 开启方式一：点击视频播放页的画中画按钮，调起悬浮小窗；
* 开启方式二：点击返回键或使用全局返回手势，在返回上一级界面的同时调起悬浮小窗。
* 首次使用时，建议直接调起授权弹窗，引导用户开启画中画权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/brLhEZ7ES5-v8nhFqUNwyw/zh-cn_image_0000002594672104.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E446ECE6E011B0D181722342EFA9E05F22B8F048FAA974D383955F7939CEE7 "点击放大")

### 半模态窗口分享

在应用内进行分享等快捷操作时，可以通过系统的半模态控件，实现更轻的分享体验，避免大面积的页面跳转，也可以直接调用系统提供的分享能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/0Qsv_8x2RCqY1072hi4Syg/zh-cn_image_0000002594832024.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=484980AD0809329FF9D642DF14908592020E6CAF1DCA4F5250E9A6F06F56EE74 "点击放大")

### 短视频悬停

短视频场景需要适配悬停体验，在上半屏显示短视频内容和相关的文本信息，下半屏显示操作类功能。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/bbVxQndATBO2KLCdUPgBhQ/zh-cn_image_0000002625191471.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3BBD8DB714237065673E343DACC0906E8BCAB3F5260B2F0C2BAD16306052F13 "点击放大")

### 短视频沉浸式

短视频沉浸是一种通过全屏展示、弱化界面干扰，让用户专注于视频内容的呈现模式。针对主流的9:16比例视频进行处理，结合屏幕比例尺寸、系统控件布局、视频裁剪等技术，以增强视觉沉浸感。开发者可参考 adaptive_video 使用说明进行适配与快速上手，短视频浏览区域将综合考虑页面窗口尺寸、视频比例、Tab导航栏高度等信息，根据沉浸规则计算沉浸式布局方案。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/cpyIP54UQGqNrfcq4DesxQ/zh-cn_image_0000002624498717.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=D56FEE9068DD6C750AE1DC23D18173B4B1AF38A2737C408578C9C6D65FC1A5D1 "点击放大")

以下是adaptive_video 使用的沉浸布局计算规则

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/WR_5qkj1RUquDwuOSSbvWA/zh-cn_image_0000002624618679.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5492AAC4E1034247227BBAA361269C8D4D3BEAB646842BEFF654FE6579991F1 "点击放大")

|序号|窗口宽高比X|沉浸规则描述|
|:-|:----------------|:-------------------------------------------------------------------------------------------------------|
|1|X < 9:20|窗口高度减去底部导航栏高度，状态栏高度后，等比例缩放视频至视频可视区域宽高比为 9:17.8，并居中显示在剩余区域，左右超出窗口部分裁剪|
|2|9:20 ≤ X < 9:18|窗口高度减去底部导航栏高度后，视频内容缩放至剩余区域高度撑满，左右超出部分裁剪；状态栏沉浸、底部tab不沉浸|
|3|9:18 ≤ X < 9:14.4|9:18 ≤ X < 9:16 视频缩放至窗口高度撑满，左右超出窗口部分裁剪状态栏和底部tab都沉浸 9:16 ≤ X < 9:14.4 视频缩放至将窗口宽度撑满，上下超出窗口部分裁剪状态栏和底部tab都沉浸|
|4|9:14.4 ≤ X|视频将窗口高度撑满，视频宽等比例缩放，状态栏和底部tab都沉浸|

## 音乐听书

### 沉浸广告

音乐听书类应用中，比如音乐厅页面，顶部沉浸式广告，建议在直板机和折叠屏上可保持沉浸体验，在平板和电脑上可变为自适应卡片创新布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/qO2-phJnS-CPApq5WEAQ9Q/zh-cn_image_0000002625111899.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCA3FC2A08E3E841C752AA1B93623757706346B3E8DDBB2C595A4DE5D57AC7D8 "点击放大")

### 浅层级搜索

搜索页是音乐听书类应用的典型页面，建议在直板机和折叠屏上全屏显示，平板和电脑上可考虑在搜索框下方以浅层窗口的样式出现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/hfL8d0MXQ2ecbIH7HXcplQ/zh-cn_image_0000002625191803.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEAA95B14BB08C40CDA9F693BCB6E49529AEB0F3A8F21C3207A9EA2FAE05BB4D "点击放大")

搜索后结果列表，在直板机上单列呈现，在折叠屏、平板和电脑上双列，可呈现更多信息，提升用户获取信息的效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/BdkGRqpERn2PPIOu1VK2RA/zh-cn_image_0000002625111947.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D91458DF8DB5C159DBDF447562808E933709AC1D8E318F1F906A38104BD113C "点击放大")

### 左右布局播放

播放页面，在折叠屏、平板和电脑上左右布局，左侧歌曲配图和播放按钮右侧歌词（或音频正文内容），提高屏幕的使用效率，避免图片或留白过大。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/sNS9ZIMrSHiTeTdXh9F2Gw/zh-cn_image_0000002594672442.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2C2C4ACA9B5D9A81898123CE9340F8E9779C7818F226ACBCE2161CDFBEE8B3D "点击放大")

### 浅层窗口列表

在播放页切换歌曲的场景直板机上半模态列表，在折叠屏、平板和电脑上可调用半模态窗口，实现更轻的歌曲切换，避免页面大面积跳转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/6muuxfUPSI2c1Fewuu6Drw/zh-cn_image_0000002594832392.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=2298E97258C1DFBB62346BE3F5639E30EC8C04F8B7FBC89147D711D8E84078CF "点击放大")

### 排行榜

排行榜页面，在直板机上一般单列，建议在折叠屏、平板和电脑上重复布局，单列变为双列。宽屏显示更多的内容，提升用户获取信息效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/J44MYq14TAyEEqF3j3JnXg/zh-cn_image_0000002625111993.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EF6A5F3FCF5C3AC2E2398F1269C6977869579FB4A8A40B5AB1B1CFBD9683DDB "点击放大")

