# 电商购物类

购物、买菜等服务类型的应用或业务场景，旨在让用户享受高效的浏览和互动。这类场景的核心是浏览商品、商品比价、直播购，因此，在大屏设备上可以向用户展示更多的商品选择，提供更轻便高效的交互体验。此类应用有如下特点：

* 界面布局舒适美观
* 展示更多的商品信息
* 高效的详情对比
* 快捷流畅的界面交互
* 关键信息无干扰

## 首页

### 首页的沉浸广告

|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|在电商购物应用中，首页通常会有入口图标和商品卡片等丰富的商品信息。通过对入口图标进行挪移或延展，商品卡片增加列数的方式高效适配多端设备尺寸，从而提升大屏设备上界面布局的舒适性、美观性和浏览效率。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/9N0TVFD7QzifjGNVGSyrvg/zh-cn_image_0000002364802897.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=29E5836185F562B9B8E5FC502D475A7FE6ED2F5741561406147D938B91DAEE62 "点击放大")|

### 首页的卡片响应式布局

有多张卡片时，在宽屏设备上采用延伸布局以露出更多卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/5ylCbIygQ2aINSTFOzQt6w/zh-cn_image_0000002330764670.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=D04E648DB621FD39965A88A36A0A694EAE288EFB1D3EF95EC916A3C6992F6CA7 "点击放大")

只有两张卡片时，在更宽的设备上卡片自适应形变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/aZFQ2a8bSFaSVo7m34Tbgw/zh-cn_image_0000002364842801.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB2F75A6E30D5C8307B4AD54D1DC3CD58DC22190D6121A49C0E40417D002C0C "点击放大")

只有一张卡片时，在宽屏设备上卡片自适应形变 + 挪移布局范式一：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/RM9hS-LOTa69315zTguRAQ/zh-cn_image_0000002330924506.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BBC684C14479B78EDC9067BCBB005471160E4E31CEF84C032775A5050AF6285 "点击放大")

只有一张卡片时，在宽屏设备上卡片自适应形变 + 挪移布局范式二：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Ar8meCyJSaau5hOF6vWxHw/zh-cn_image_0000002364802945.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F13C07FCC5BBD9BBD965BA7A99BC2385C0CD124FF70541C3091E9C46F18B5AD "点击放大")

本场景的开发指南，请参阅[一多开发实例（购物比价）-首页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section1976644133811)。

## 商品分类

商品分类页主要用于快速查找目标商品，在大屏设备上建议通过分栏布局提升查找效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/PzYjpcliQxSedP-XTmpjgA/zh-cn_image_0000002364802901.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=04DAA6B817AC5402904242330051EA2732BF3F95FB96FA4B5DE5B7C36F9FEC82 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品分类页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section1048762514385)。

## 商品搜索

为了避免进入整屏搜索界面时产生的大面积跳转，同时也为了规避搜索联想词列表的留白问题，在折叠屏/平板上建议采用轻量化搜索体验。当用户点击搜索框/搜索按钮时，原地激活搜索框，使用搜索面板承载推荐内容和搜索联想词，保持界面布局的整体稳定性。
> 说明
>
> **注：应用根据自身业务属性决策是否在首页使用，推荐运用于二级频道页。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/_G-WhmLvTsKIr1WokHUvGg/zh-cn_image_0000002364802857.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=C050B2F63CEE82FBA15785F1CFE03312F66812F48BFD32C62767FA518C4EF751 "点击放大")

## 商品详情

商品详情页中通常有顶部的商品图片，在折叠屏上建议通过延伸布局露出更多商品图片，在平板上建议从商品列表到进入商品详情时，提供分栏体验，帮助用户更高效的查找商品。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/g7JsP1NoQX-H2dF-DiGwvQ/zh-cn_image_0000002364802893.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC2AB18E8DAE6A1E547EFC10AA708FF5538AF47C3225E50DF45A6A571716CEB7 "点击放大")

平板上分栏布局时，点击全屏按钮，进入全屏，显示全屏的挪移布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/VCMusnXZTc2RCORMJo4tEQ/zh-cn_image_0000002364802885.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3756C4D1B264D0E4FD3F8656C34C05C5EB955BC162FB2BAB9DB35D123BD3CB1 "点击放大")

也可以为平板提供默认的全屏体验，点击商品卡片直接进入商品详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/RxQb1ZTqScSazOst2mdFbA/zh-cn_image_0000002330764610.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=437D6C8484B9426AAF27B9350942D27980BAD114D0079AF9A4D465DEC926DCBB "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品详情页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section112893356386)。

平板上挪移布局显示商品详情时，查看下一层级内容时，建议使用以下两种范式。

范式一：在商品详情页，点击评论等功能进入下一层级页面时，通过侧边面板显示下一层级内容：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/lvHUW0A5R_-teSszkfgc8Q/zh-cn_image_0000002594923034.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=701F1081F8F9B9F260BAB7EB3D7727F25FF2552CEBC3904DC139B2AE2B70AAEC "点击放大")

范式二：在商品详情页，点击评论等功能进入下一层级页面时，原来的全屏界面被缩窄，右侧露出的面板上显示下一层级内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/MfWrabLzRZiSTOPZns3g0g/zh-cn_image_0000002364842753.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=D72150C21AFF6D8C08B4816C4F0316082C1CCCBD64D5B830A4FBB50050EA4E88 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品详情侧边面板页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section8305102524814)。

## 分屏购物比价

查看商品详情时，在宽屏设备上，可点击应用内"分屏"按钮进行分屏，可满足同时查看两个商品的详细参数进行购物比价的诉求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/5lkMkiZvTGGzyPY1Hd40vQ/zh-cn_image_0000002594749008.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=DED43274A395A5C43FE8AE41C229C1CB9402CF636CA826798439589D38451654 "点击放大")

形成分屏后，"分屏"按钮自动切换为"全屏"按钮，可再次点击"全屏"按钮回到当前获焦窗口的全屏，退出另一侧的分屏任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/MbvryFEBTg2TOWBFdY2wwA/zh-cn_image_0000002625349009.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=107F20D4FAFA21A0C3500B45E448813D26D240CF24B1BC03CEED0B926A622B67 "点击放大")

多端的应用内分屏购物比价效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/cGbsFsGtQFC6i3WmvzX2WA/zh-cn_image_0000002364802913.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=9211B27670EC228108D67F98F1CE8A8D9C4221F5359FA9773052A8246DB6217E "点击放大")

## 侧边面板咨询客服

在查看商品详情时，经常会有咨询客服的诉求，可采用侧边辅助面板显示客服对话等辅助信息，从而提升浏览效率，实现边看商品详情边聊天咨询的体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/z4I9llyvTKesGDBp95OYXA/zh-cn_image_0000002625282805.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C9C0D1DA23A32C3E93D03B4C977EAF5EB47C85604D5ADC07202D68EB768BAA8 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/EMnsDREuRP6ll5ch8iiKfw/zh-cn_image_0000002625363443.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=7974EF361F197B25995CD64D3E932CA6EF7454EFB90FB6A6B7DD2CD255CAE1F7 "点击放大")

侧边面板同样可用于更多场景，例如在商品详情页临时打开购物车、查看评论、查看店铺信息等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/t4TIq_WpTjmMtDWlDwfF3w/zh-cn_image_0000002364802905.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=82EDE2C8EF0A3C7383FFADC7F2B8146E621E6DB0FE6EAFB894D6EFCB990BDE0E "点击放大")

## 购物车

购物车页面通常用于快速查看并支付待购买的商品。折叠上可全屏适配显示更多关键参数信息，平板和更大尺寸的屏幕设备的显示区域较大，为避免界面留白较多信息过疏，建议采用重复布局、露出辅助信息等方式确保页面的使用效率。

范式一：重复布局

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/dT-mEFD6SB28XWJDUwTgBw/zh-cn_image_0000002364802853.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=B20C85E84227E4037537FC8416E6BD9289BE3B31FC01297880F96ADEAFFBDF11 "点击放大")

范式二：右侧露出辅助信息

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/ul0-2xp8RB-tWKIN8kpm-Q/zh-cn_image_0000002330924494.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E09C2DAC8EA55B339F0768744FC5DBA4AE469BBBC5918EE08E369F7C1509006 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-购物车页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section49871612174810)。

|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|范式三：从列表变卡片 查看商品详情时，有需要临时查看购物车内待支付商品的诉求，可利用侧边辅助面板显示购物车页面，提升浏览效率。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/A_m_RNtOTve36eKl-VDj6g/zh-cn_image_0000002330764598.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=11935A251D336B83E769DBC10BA5376436C278B06D3CD3C8E0D61B4FAA2F705B "点击放大")|
|  |

## 浅层窗口支付

全屏商品详情支付时，采用浅层窗口可以有效避免大面积的页面跳转带来的体验中断。平板和折叠屏上调用居中的半模态控件；手机上调用底部半模态控件，来实现浅层窗口体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/4AiiWPqeQNCNF3yi8d3tHg/zh-cn_image_0000002330924446.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF692977B4CC871DC57A84740E13F50518E4FB6BEBDDC8FE70DCF32B99C1733E "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品支付页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section1965713469388)。

## 直播购物

直播购物在电商购物场景中很常见。

### 全屏直播间

直播画面和推荐的商品信息，在多端基于设备屏幕尺寸进行响应式适配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/itcQJu2WS3Oz-sZ4KE9kOw/zh-cn_image_0000002330764666.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=02B6F12877E7BB8F18F8F3FF609AAD2712B6072C36C3A63859910FB97316609E "点击放大")

同一设备上，可根据直播画面比例进行自适应的布局适配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/UDQCbTuJRWaufVceA08lwA/zh-cn_image_0000002330764662.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1C51D88D4236A4CC0E63D2A0FE70C8000B220D4356CD35778362604FC490CD1 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-直播间页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section838561613490)。

### 边看边买

**直播 + 商品详情**

在看直播时，经常需要一边听商品讲解一边浏览商品信息，可利用侧边辅助面板查看商品详情，提升购买决策效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/Y-Nuf43CSlezRLPpDww6nQ/zh-cn_image_0000002330764658.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6200B2F1D19A8688950C16C47FF426CB1D7539626B262ABC9485D39EEBFB412 "点击放大")

**直播 + 直播间购物袋**

看直播时，会有临时查看直播间中直播商品的诉求，通过侧边辅助面板可快速查看直播间购物袋直播商品，提高浏览效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/aytvI9iZR9GkPRNux788rw/zh-cn_image_0000002364802869.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B9E61F19AFDAAC01B0DE01D076A2ECAC6A90F14835049367447B478B5548B4 "点击放大")

**直播 + 支付**

^看直播时，可以通过侧边辅助面板直接进行支付，确保任务不会被中断和支付效率。^

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/KS3ACo1zQrCg-P7iYSpc2g/zh-cn_image_0000002364802889.png?HW-CC-KV=V1&HW-CC-Date=20261202T112300Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC5EB86828539080933BFE145793398D0E8046F916BB583890BAF038EB073681 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-直播侧边面板页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section972591693910)。

