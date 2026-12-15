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
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/9N0TVFD7QzifjGNVGSyrvg/zh-cn_image_0000002364802897.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ABB4DF11C6A0216C3465E87E6EDBAA058A2FB9AEA62870BBB43B392BC2C25DF "点击放大")|

### 首页的卡片响应式布局

有多张卡片时，在宽屏设备上采用延伸布局以露出更多卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/5ylCbIygQ2aINSTFOzQt6w/zh-cn_image_0000002330764670.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A425E631976A858DB8DBFD0EDB634A0F314717E1D89D5A2D9892A0C5A183B18 "点击放大")

只有两张卡片时，在更宽的设备上卡片自适应形变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/aZFQ2a8bSFaSVo7m34Tbgw/zh-cn_image_0000002364842801.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=87BA0ADBF928CAF153C1590F1E6141010FCEB980AA9990651470C547325F290F "点击放大")

只有一张卡片时，在宽屏设备上卡片自适应形变 + 挪移布局范式一：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/RM9hS-LOTa69315zTguRAQ/zh-cn_image_0000002330924506.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E277A5E7F5E04975F92F634623EFFF9A4C8FE76E8371E920EF3F2977B22C6D0 "点击放大")

只有一张卡片时，在宽屏设备上卡片自适应形变 + 挪移布局范式二：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Ar8meCyJSaau5hOF6vWxHw/zh-cn_image_0000002364802945.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=7041FC11F43B1BE3E8C42E98DECB8F745A91CFDFBA482DDB4EE85EC42D7A3451 "点击放大")

本场景的开发指南，请参阅[一多开发实例（购物比价）-首页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section1976644133811)。

## 商品分类

商品分类页主要用于快速查找目标商品，在大屏设备上建议通过分栏布局提升查找效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/PzYjpcliQxSedP-XTmpjgA/zh-cn_image_0000002364802901.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BD48A4BA19C3E458AF487AAB18AA0D575BE536484350E13634B92B0081BF85D "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品分类页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section1048762514385)。

## 商品搜索

为了避免进入整屏搜索界面时产生的大面积跳转，同时也为了规避搜索联想词列表的留白问题，在折叠屏/平板上建议采用轻量化搜索体验。当用户点击搜索框/搜索按钮时，原地激活搜索框，使用搜索面板承载推荐内容和搜索联想词，保持界面布局的整体稳定性。
> 说明
>
> **注：应用根据自身业务属性决策是否在首页使用，推荐运用于二级频道页。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/_G-WhmLvTsKIr1WokHUvGg/zh-cn_image_0000002364802857.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E1203A090365EEDDE1F7F50F24AE8A68EF0E4A80A756B5D825742F1DD76EA87 "点击放大")

## 商品详情

商品详情页中通常有顶部的商品图片，在折叠屏上建议通过延伸布局露出更多商品图片，在平板上建议从商品列表到进入商品详情时，提供分栏体验，帮助用户更高效的查找商品。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/g7JsP1NoQX-H2dF-DiGwvQ/zh-cn_image_0000002364802893.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CCEFA6FDD11DE0E3E8A0C4CDFE596A4C0E68C1B0A8BE20DBB3D370AFF4B95EE "点击放大")

平板上分栏布局时，点击全屏按钮，进入全屏，显示全屏的挪移布局。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/VCMusnXZTc2RCORMJo4tEQ/zh-cn_image_0000002364802885.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9775AAD414AFEF277D764F83BA7F3314D44D1F299C68F9F8D80C71086A5B060 "点击放大")

也可以为平板提供默认的全屏体验，点击商品卡片直接进入商品详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/RxQb1ZTqScSazOst2mdFbA/zh-cn_image_0000002330764610.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=A073E0334CD96788CB06C175D40D4586FE1C1E0798F2A05BBDB6C940ED25C49D "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品详情页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section112893356386)。

平板上挪移布局显示商品详情时，查看下一层级内容时，建议使用以下两种范式。

范式一：在商品详情页，点击评论等功能进入下一层级页面时，通过侧边面板显示下一层级内容：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/lvHUW0A5R_-teSszkfgc8Q/zh-cn_image_0000002594923034.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F3F883FB4F80F513E83C0A0DCF967983E328FD311C5EF1589B4F79B40EA9C50 "点击放大")

范式二：在商品详情页，点击评论等功能进入下一层级页面时，原来的全屏界面被缩窄，右侧露出的面板上显示下一层级内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/MfWrabLzRZiSTOPZns3g0g/zh-cn_image_0000002364842753.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9BFCA3F2147F824B59D190C1078F641155F0C74BAE2BB7435A53CBDFB359281 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品详情侧边面板页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section8305102524814)。

## 分屏购物比价

查看商品详情时，在宽屏设备上，可点击应用内"分屏"按钮进行分屏，可满足同时查看两个商品的详细参数进行购物比价的诉求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/5lkMkiZvTGGzyPY1Hd40vQ/zh-cn_image_0000002594749008.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1011DB6D3C4F0E7A05B3B171A9EE17A095FB4A30E62059E187D4ED58445248F "点击放大")

形成分屏后，"分屏"按钮自动切换为"全屏"按钮，可再次点击"全屏"按钮回到当前获焦窗口的全屏，退出另一侧的分屏任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/MbvryFEBTg2TOWBFdY2wwA/zh-cn_image_0000002625349009.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=55CBCC45668BBC937292253ACF4B8EF44D7F4FCF21D87D3E994689A8CDE75922 "点击放大")

多端的应用内分屏购物比价效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/cGbsFsGtQFC6i3WmvzX2WA/zh-cn_image_0000002364802913.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D542FE1E1D2AB4773E11D83973FF9C6E86B9A14A93AC926B9C1B37ABE8BF70A "点击放大")

## 侧边面板咨询客服

在查看商品详情时，经常会有咨询客服的诉求，可采用侧边辅助面板显示客服对话等辅助信息，从而提升浏览效率，实现边看商品详情边聊天咨询的体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/z4I9llyvTKesGDBp95OYXA/zh-cn_image_0000002625282805.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=408E83635FACDDA04F7D06DE4F35E62712816AE120D214CC36D7D3CBBACCCFCC "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/EMnsDREuRP6ll5ch8iiKfw/zh-cn_image_0000002625363443.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8B2E251ADB1C7E9DE273FAC5F04DF4890EFC3BEC0C430C538AC4BB2A7B1C04B "点击放大")

侧边面板同样可用于更多场景，例如在商品详情页临时打开购物车、查看评论、查看店铺信息等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/t4TIq_WpTjmMtDWlDwfF3w/zh-cn_image_0000002364802905.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFCEA55E14D359F70E0745C1CE241F34CA4738C8EDA11610BB44FC0DA4BC3ED1 "点击放大")

## 购物车

购物车页面通常用于快速查看并支付待购买的商品。折叠上可全屏适配显示更多关键参数信息，平板和更大尺寸的屏幕设备的显示区域较大，为避免界面留白较多信息过疏，建议采用重复布局、露出辅助信息等方式确保页面的使用效率。

范式一：重复布局

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/dT-mEFD6SB28XWJDUwTgBw/zh-cn_image_0000002364802853.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AB72FF6FF4EE89FE77AC1E37717C035D0E1B32EFD1B22FFCA7FE022B4F6601C "点击放大")

范式二：右侧露出辅助信息

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/ul0-2xp8RB-tWKIN8kpm-Q/zh-cn_image_0000002330924494.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=874CD427BEED1AC32E227E0EB6DE2589B0CF286099227904DA88D958243A10EB "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-购物车页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section49871612174810)。

|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|范式三：从列表变卡片 查看商品详情时，有需要临时查看购物车内待支付商品的诉求，可利用侧边辅助面板显示购物车页面，提升浏览效率。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/A_m_RNtOTve36eKl-VDj6g/zh-cn_image_0000002330764598.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DDA3A1F377D9D0D1FC7A8552558D59B13657B041BFB4F128F508D5A75382595 "点击放大")|
|  |

## 浅层窗口支付

全屏商品详情支付时，采用浅层窗口可以有效避免大面积的页面跳转带来的体验中断。平板和折叠屏上调用居中的半模态控件；手机上调用底部半模态控件，来实现浅层窗口体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/4AiiWPqeQNCNF3yi8d3tHg/zh-cn_image_0000002330924446.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B6039A0883C4D4FE30224BA04755552FF192A39E6F8FA79C7C50998211FF76E "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-商品支付页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section1965713469388)。

## 直播购物

直播购物在电商购物场景中很常见。

### 全屏直播间

直播画面和推荐的商品信息，在多端基于设备屏幕尺寸进行响应式适配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/itcQJu2WS3Oz-sZ4KE9kOw/zh-cn_image_0000002330764666.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A23B23B9D7910A535025F09676DA3A6521A6037E1D1A8C7792917A3B0B196AB "点击放大")

同一设备上，可根据直播画面比例进行自适应的布局适配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/UDQCbTuJRWaufVceA08lwA/zh-cn_image_0000002330764662.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=0558E23AF964EF9B7B8F9F591A7E328BF668654A9F19C2CB6A6266BC50239A6C "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-直播间页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section838561613490)。

### 边看边买

**直播 + 商品详情**

在看直播时，经常需要一边听商品讲解一边浏览商品信息，可利用侧边辅助面板查看商品详情，提升购买决策效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/Y-Nuf43CSlezRLPpDww6nQ/zh-cn_image_0000002330764658.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EA8EDCFBE2B72DBCE95C4D42628FCD3098285390490F02E9EBD3ABD561B9FAD "点击放大")

**直播 + 直播间购物袋**

看直播时，会有临时查看直播间中直播商品的诉求，通过侧边辅助面板可快速查看直播间购物袋直播商品，提高浏览效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/aytvI9iZR9GkPRNux788rw/zh-cn_image_0000002364802869.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFFB8D298DB5FB6BDEF31A25E194C63A33342C7422F2CD86A07A52237A854A6A "点击放大")

**直播 + 支付**

^看直播时，可以通过侧边辅助面板直接进行支付，确保任务不会被中断和支付效率。^

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/KS3ACo1zQrCg-P7iYSpc2g/zh-cn_image_0000002364802889.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E49ED51D90EAC5AE24FCFDB53CA9606C889CFC791F8EDFD7BA3800A9C2355D2 "点击放大")

本场景的开发指南，请参阅[一多开发实例 (购物比价)-直播侧边面板页](https://developer.huawei.com/consumer/cn/doc/best-practices/multi-shopping-price-comparison#section972591693910)。

