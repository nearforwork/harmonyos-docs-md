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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/9N0TVFD7QzifjGNVGSyrvg/zh-cn_image_0000002364802897.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3F49C76C2D865D54AE6D5342D9DF42DE7BD733045E22D4306C87E2F5AAC4826 "点击放大")|

### 首页的卡片响应式布局

有多张卡片时，在宽屏设备上采用延伸布局以露出更多卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/5ylCbIygQ2aINSTFOzQt6w/zh-cn_image_0000002330764670.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AAF9ED52AEF30D33FE94338C12250F09532EBF4C62763DB03A3D0A575E71F0C "点击放大")

只有两张卡片时，在更宽的设备上卡片自适应形变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/aZFQ2a8bSFaSVo7m34Tbgw/zh-cn_image_0000002364842801.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=7110209820E70611B7021A481D5FDB748978C43F5CD6E1D2567CD3A42B13AD2E "点击放大")

只有一张卡片时，在宽屏设备上卡片自适应形变 + 挪移布局范式一：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/RM9hS-LOTa69315zTguRAQ/zh-cn_image_0000002330924506.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=711B3E6769B9706FFA5FA3B2C409F87D6B18E6F94E088771C21A2D10D1780CE5 "点击放大")

只有一张卡片时，在宽屏设备上卡片自适应形变 + 挪移布局范式二：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Ar8meCyJSaau5hOF6vWxHw/zh-cn_image_0000002364802945.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=A611A23C73DD14E38357A7716034173F92F727CCF8694C9C8D2B03149E65C814 "点击放大")

本场景的开发指南，请参阅[一多开发实例（购物比价）-首页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section1976644133811)。

## 商品分类

商品分类页主要用于快速查找目标商品，在大屏设备上建议通过分栏布局提升查找效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/PzYjpcliQxSedP-XTmpjgA/zh-cn_image_0000002364802901.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFBDF8D7727E3AD55C8974F3267C1977FAF71197E80FBF62B2EC2E5EB4C1AC3E "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品分类页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section1048762514385)。

## 商品搜索

为了避免进入整屏搜索界面时产生的大面积跳转，同时也为了规避搜索联想词列表的留白问题，在折叠屏/平板上建议采用轻量化搜索体验。当用户点击搜索框/搜索按钮时，原地激活搜索框，使用搜索面板承载推荐内容和搜索联想词，保持界面布局的整体稳定性。
> 说明
>
> **注：应用根据自身业务属性决策是否在首页使用，推荐运用于二级频道页。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/_G-WhmLvTsKIr1WokHUvGg/zh-cn_image_0000002364802857.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E8045D9ECEB2D256AFF52E7243BE1418A4A9A18C2F69ECDA45F297A1EAA9EAA "点击放大")

## 商品详情

商品详情页中通常有顶部的商品图片，在折叠屏上建议通过延伸布局露出更多商品图片，在平板上建议从商品列表到进入商品详情时，提供分栏体验，帮助用户更高效的查找商品。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/g7JsP1NoQX-H2dF-DiGwvQ/zh-cn_image_0000002364802893.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A70BF68DFFD16A9D4451C427521A6EB6192EAE2B45A40BBD3FDCDE5F88E1C66 "点击放大")

平板上分栏布局时，点击全屏按钮，进入全屏，显示全屏的挪移布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/VCMusnXZTc2RCORMJo4tEQ/zh-cn_image_0000002364802885.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FD54116B3C0C49676372DF56F793BA2F1ABD6B8F3B840B759B061A97FDBAB9A "点击放大")

也可以为平板提供默认的全屏体验，点击商品卡片直接进入商品详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/RxQb1ZTqScSazOst2mdFbA/zh-cn_image_0000002330764610.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=C958DBE1264AD916A63C583B6A19A9236D97C944E804195CF107D8D9A0EF4142 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品详情页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section112893356386)。

平板上挪移布局显示商品详情时，查看下一层级内容时，建议使用以下两种范式。

范式一：在商品详情页，点击评论等功能进入下一层级页面时，通过侧边面板显示下一层级内容：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/lvHUW0A5R_-teSszkfgc8Q/zh-cn_image_0000002594923034.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0EB2F4A4493E9DB62732840F883E596807FAFD88C6EF8B354C1E5CEA6C62D8C "点击放大")

范式二：在商品详情页，点击评论等功能进入下一层级页面时，原来的全屏界面被缩窄，右侧露出的面板上显示下一层级内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/MfWrabLzRZiSTOPZns3g0g/zh-cn_image_0000002364842753.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=5663F0519DCE0640E87C6983D0AAC16927981D601E3B417873133B9A81EDCD2E "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品详情侧边面板页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section8305102524814)。

## 分屏购物比价

查看商品详情时，在宽屏设备上，可点击应用内"分屏"按钮进行分屏，可满足同时查看两个商品的详细参数进行购物比价的诉求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/5lkMkiZvTGGzyPY1Hd40vQ/zh-cn_image_0000002594749008.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=B98315770AB1440C93B981765DB5A712D870071B335F9EAB19FB66DBA0ECA699 "点击放大")

形成分屏后，"分屏"按钮自动切换为"全屏"按钮，可再次点击"全屏"按钮回到当前获焦窗口的全屏，退出另一侧的分屏任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/MbvryFEBTg2TOWBFdY2wwA/zh-cn_image_0000002625349009.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=08DE68F8A89F10E2FBAC735BBFCBF701D53E80F985402A67BCB0B2246E2CE280 "点击放大")

多端的应用内分屏购物比价效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/cGbsFsGtQFC6i3WmvzX2WA/zh-cn_image_0000002364802913.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A0C42DC67E009E78848222EC790362C760B14DDBF5C2B8D2DD5D06BCC0EAEB5 "点击放大")

## 侧边面板咨询客服

在查看商品详情时，经常会有咨询客服的诉求，可采用侧边辅助面板显示客服对话等辅助信息，从而提升浏览效率，实现边看商品详情边聊天咨询的体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/z4I9llyvTKesGDBp95OYXA/zh-cn_image_0000002625282805.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5B10F833F77A693E9185D35990E874EE0CB98FCD2E4980A6ADB2974BAD660C7 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/EMnsDREuRP6ll5ch8iiKfw/zh-cn_image_0000002625363443.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=E90EA821906077673ACCAD0018A99E9C84954F3B258DDE365B926E15DB06A0C6 "点击放大")

侧边面板同样可用于更多场景，例如在商品详情页临时打开购物车、查看评论、查看店铺信息等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/t4TIq_WpTjmMtDWlDwfF3w/zh-cn_image_0000002364802905.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=86E14FAC20BA56F569BEB44F299410D209167E5B5DC9D4D158495B94CD4AA531 "点击放大")

## 购物车

购物车页面通常用于快速查看并支付待购买的商品。折叠上可全屏适配显示更多关键参数信息，平板和更大尺寸的屏幕设备的显示区域较大，为避免界面留白较多信息过疏，建议采用重复布局、露出辅助信息等方式确保页面的使用效率。

范式一：重复布局

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/dT-mEFD6SB28XWJDUwTgBw/zh-cn_image_0000002364802853.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC19330D2EB25B74D4BB45A024948A7BAF713D978388017D13E47FC1E88C3767 "点击放大")

范式二：右侧露出辅助信息

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/ul0-2xp8RB-tWKIN8kpm-Q/zh-cn_image_0000002330924494.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=550D87AB7CA7575D7376E982D5F773207AE73D33E30DFED9E411EB04947E841F "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-购物车页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section49871612174810)。

|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|范式三：从列表变卡片 查看商品详情时，有需要临时查看购物车内待支付商品的诉求，可利用侧边辅助面板显示购物车页面，提升浏览效率。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/A_m_RNtOTve36eKl-VDj6g/zh-cn_image_0000002330764598.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=96C5B984FA91BD5A768556D5DC5DAA2D43C4F66D0F0512EF5DA7FA40F0A38242 "点击放大")|
|  |

## 浅层窗口支付

全屏商品详情支付时，采用浅层窗口可以有效避免大面积的页面跳转带来的体验中断。平板和折叠屏上调用居中的半模态控件；手机上调用底部半模态控件，来实现浅层窗口体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/4AiiWPqeQNCNF3yi8d3tHg/zh-cn_image_0000002330924446.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=761DBB93F55FB44FB2545DB1851151F86CF1219C6C0FDA8507CFE92A6CFD1B9E "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品支付页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section1965713469388)。

## 直播购物

直播购物在电商购物场景中很常见。

### 全屏直播间

直播画面和推荐的商品信息，在多端基于设备屏幕尺寸进行响应式适配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/itcQJu2WS3Oz-sZ4KE9kOw/zh-cn_image_0000002330764666.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=A611D29034EBA3ACCB368596DE8A1CFA5CED194B2A49C284FC9917546C8EAE5F "点击放大")

同一设备上，可根据直播画面比例进行自适应的布局适配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/UDQCbTuJRWaufVceA08lwA/zh-cn_image_0000002330764662.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=D45DAD0C4EEDC9AF8C92ACA999798FF60C7CCE92B4F4020ED0E7CF26C53C7164 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-直播间页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section838561613490)。

### 边看边买

**直播 + 商品详情**

在看直播时，经常需要一边听商品讲解一边浏览商品信息，可利用侧边辅助面板查看商品详情，提升购买决策效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/Y-Nuf43CSlezRLPpDww6nQ/zh-cn_image_0000002330764658.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFA6B851D1AF0C5F78C711C94FC9161A30F848B876E8B6DEC2D82E20AB0EFBC5 "点击放大")

**直播 + 直播间购物袋**

看直播时，会有临时查看直播间中直播商品的诉求，通过侧边辅助面板可快速查看直播间购物袋直播商品，提高浏览效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/aytvI9iZR9GkPRNux788rw/zh-cn_image_0000002364802869.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3A69C335FB23F89642FAF9578288E8B130DF851E1D1FA1FB10E99640550EC9A "点击放大")

**直播 + 支付**

^看直播时，可以通过侧边辅助面板直接进行支付，确保任务不会被中断和支付效率。^

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/KS3ACo1zQrCg-P7iYSpc2g/zh-cn_image_0000002364802889.png?HW-CC-KV=V1&HW-CC-Date=20261216T115330Z&HW-CC-Expire=31536000000&HW-CC-Sign=E13902AAD6317980FEA7B65A9A6C74463989B7EF8FA17371E6BAC84FFC8FDD5D "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-直播侧边面板页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section972591693910)。

