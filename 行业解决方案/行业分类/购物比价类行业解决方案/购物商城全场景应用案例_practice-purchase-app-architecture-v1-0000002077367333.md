# 购物商城全场景应用案例

## 简介

本文档为购物比价类HarmonyOS应用的架构设计实践，提供常见的商品列表、商品详情、购物车以及支付下单等功能，帮助开发者快速构建一款购物比价类应用。

* Stage开发模型+声明式UI开发范式。
* 基于自适应布局和响应式布局，实现购物应用在手机、折叠屏、平板等不同屏幕尺寸设备上按不同设计显示。
* 本实践性能优先，应用程序包大小可控，且无单独加载模块场景，业务模块包类型采用HAR包。

## 应用布局

> 说明
>
> 实践应用框架代码运行图，开发者可以基于框架代码替换相关资源文件，以保证应用良好的使用体验。

|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|* 应用首页采用常见页面导航布局，首页页面上部是搜索框及商品Banner轮播图，中间是快捷入口和商品列表瀑布流，瀑布流以卡片的形式展示，应用底部导航包含"首页"，"消息"，"购物车"，"我的"四个主要的功能入口。 * 点击商品列表中的商品卡片可以展开卡片，进入商品详情页。商品详情页整体由轮播图、商品信息、底部按钮栏组成，通过响应式布局能力的栅格布局，实现不同设备类型显示不同的效果，并通过自适应布局的拉伸能力，设置flexGrow属性使按钮位于底部。 * 购物车标签页，由购物车列表和商品列表组成，商品列表实现逻辑同主页的商品列表，购物车列表使用自适应布局的均分能力实现。 * 我的标签页主要由个人信息、我的订单、文字图片按钮，使用自适应布局的均分能力，Flex布局设置主轴上的对齐方式为FlexAlign.SpaceAround。|**图 1 应用主要页面与布局** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/NOG-lsv0QkGCp4TmhEK0NA/zh-cn_image_0000002818540690.png?HW-CC-KV=V1&HW-CC-Date=20261230T090700Z&HW-CC-Expire=31536000000&HW-CC-Sign=C90D745E25C183FE3C49D8F67C9747CFB771043A13E80C4FC7AA78D53D98E798 "单击放大")|

## 应用架构设计

### 模块划分

根据行业应用的功能，按照高内聚，低耦合的原则，常见购物比价类应用功能以及职责划分模块如下，开发者在实际设计过程中，可以根据模块的复杂程度实际情况再进一步细分。

**表 1 模块划分**

|模块名称|功能点|
|:---|:------------------------------|
|首页|轮播图、搜索、扫码、以图识物、商品列表|
|商品详情|分享、加入购物车、购买|
|购物车|查看商品、删除商品、修改数量|
|订单|详情、支付|
|我的|订单管理、收货地址、隐私声明、关于、登录/退出|
|消息|查看消息、删除消息|
|登录|密码登录、短信验证码登录、滑块/语音人机验证、注册、登录态保持|

### 软件视图设计

应用分层模块类型划分指导，参见[分层模块化实践](https://developer.huawei.com/consumer/cn/doc/doccenter-architecture/bpta-layered-architecture-design)。

产品定制层：本实践设备包含手机/平板，由于功能完全相同，仅仅是UI不同，所以设计为一个HAP，包含页面框架、导航、资源等。

基础特性层："首页"、"购物车"等功能模块设计为HAR包，被上层引用。

公共能力层：本实践将"路由"、"基础工具"、"DFX"等基础公共模块打包为HAR包被上层业务组件引用，其中路由管理划分到公共组件。

**图 2 软件视图**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/81VgaemWT3WyftwL7KY8Yw/zh-cn_image_0000002846540511.png?HW-CC-KV=V1&HW-CC-Date=20261230T090700Z&HW-CC-Expire=31536000000&HW-CC-Sign=54682E958AE285F9DB773F5107CBF31870890525EDC2081F5BAA90DB5F0A1982 "单击放大")

### 逻辑视图设计

根据本应用功能的模块以及依赖，分解对基础服务以及三方的依赖，逻辑视图如下：

**图 3 逻辑视图**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/dYmQg9-pRC-GwRBIlQZM9Q/zh-cn_image_0000002818380996.png?HW-CC-KV=V1&HW-CC-Date=20261230T090700Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD821A31E4055EB413C333F92B73035C8C763B74E3FA0A974124D3A0CE3E4225 "单击放大")

## 公共关键技术方案

介绍行业应用通用的公共关键技术，详见[公共关键技术方案](https://developer.huawei.com/consumer/cn/doc/doccenter-industry-solutions/practice-common-app-architecture-v1_1-0000002317481234)。

## 行业关键技术方案

### 自定义扫码

**功能设计**

商品条码、快递码和取件码扫码是购物比价类应用常见的能力。常见页面路径：首页-扫码，如下图所示：

**图 4 购物比价类应用扫码功能入口**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/MgYlpl7XRSqX_Pa-f9JcEA/zh-cn_image_0000002846580789.png?HW-CC-KV=V1&HW-CC-Date=20261230T090700Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBE4CE05F4047DA37439BC06978940DC815DA319B308430ABBE3A989CF1EF2E4 "单击放大")

**方案设计**

使用[Scan Kit（统一扫码服务）](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/scan-customscan)能力，本示例代码使用自定义界面扫码能力。自定义界面扫码能力提供了相机流控制接口，可根据自身需求自定义扫码界面，适用于对扫码界面有定制化需求的应用开发。

**表 2 方案对比参考**

|能力|限制条件|
|:-------------------|:-------------------------------------------|
|scanBarcode (默认界面扫码)|系统体验一致的扫码体验，系统预授权，暂不支持悬浮屏、分屏场景；相册扫码只支持单码识别。|
|customScan (自定义界面扫码)|适用对扫码有定制需求的开发，需要授权使用相机权限；需要开发者自行实现扫码的人机交互界面。|

**代码参考**

代码详情参见[商品扫码代码实现](#section1568113210817)。

### 以图识物

**功能设计**

以图识物是购物比价类应用常见的能力。常见页面路径：首页-以图识物，如下图所示：

**图 5 以图识物功能页面**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/DAP54hD8SRyKgrZ3dWyUuQ/zh-cn_image_0000002818541160.png?HW-CC-KV=V1&HW-CC-Date=20261230T090700Z&HW-CC-Expire=31536000000&HW-CC-Sign=58A340B4F94AE1ADD6DC5F25A617C95E71661439E96FC9D4ACB7278F5069D707 "单击放大")

**方案设计**

使用HarmonyOS [Vision Kit（场景化视觉服务）](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/vision-kit-guide)中的AI识图能力，实现以图识物能力。AI识图是通过聚合OCR（Optical Character Recognition）、主体分割、实体识别、多目标识别等AI能力，提供场景化的文本识别、主体分割、识图搜索功能。

**代码参考**

代码详情参见[以图识物代码实现](#section149631440245)。

### 消息清除

**功能设计**

消息清除是购物比价类应用常见的能力。常见页面路径：首页-消息，如下图所示：

**图 6 消息消除功能页面**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/4N-yI2eeQmCETLZH4X242A/zh-cn_image_0000002846541201.png?HW-CC-KV=V1&HW-CC-Date=20261230T090700Z&HW-CC-Expire=31536000000&HW-CC-Sign=015BA7E25DC078237875FFC8E407D344F96FD97B7869A8FE7A56EC8D2D83C785 "单击放大")

**方案设计**

使用[类属性变化观测](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-state-management-trace)，使被装饰的类和属性具有深度观测能力，即能够深度观测嵌套消息对象中属性值的变化，并触发UI自动刷新，适用于需要精确观测和管理类属性变化状态的场景。

**代码参考**

代码详情参见[消息消除代码实现](#section14304488591)。

### 无障碍适配

**功能设计**

本案例所有页面均已适配无障碍屏幕朗读能力，各页面交互组件均按ArkUI无障碍规范提供朗读焦点、朗读文本与自定义朗读操作，关键操作后主动播报状态变化。本节介绍其中的典型适配案例：

* 聊天页面（位于消息模块）：文本、图片、语音消息气泡按消息类型朗读发送方与内容/时长；
* 购物车列表页：列表项朗读选中状态并提供"选择/取消选择、加数量、减数量、删除"自定义朗读操作；
* 商品详情页视频播放器：屏幕朗读开启时常显播放按钮与控制条，播放/暂停切换后主动播报；
* 相机页面："扫码/识物"页签聚合为朗读焦点并可切换；
* 登录模块：针对视障人群推出语音验证功能，常见页面路径：我的-登录-短信验证码登录，进入语音验证后通过设备TTS逐位朗读四位数字验证码，输入匹配后通过验证并发送短信验证码，如下图所示：

**图 7 登录模块语音验证功能页面**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/j7sFYQUTRLi8YKLlV1pZjw/zh-cn_image_0000002846581495.png?HW-CC-KV=V1&HW-CC-Date=20261230T090700Z&HW-CC-Expire=31536000000&HW-CC-Sign=7202537E136DB7C20CBD3528A4F71F8C245D3B35A228C693732DDBEA7AFE4532 "单击放大")

**方案设计**

基于ArkUI组件无障碍能力为屏幕朗读器提供焦点聚合、朗读文本与自定义操作；公共模块AccessibilityAnnouncer封装无障碍事件发送，在关键操作后主动播报状态变化；ScreenReaderMonitor监听屏幕朗读开关状态并写入AppStorage，视频播放器据此在屏幕朗读开启时调整控件可见性策略。

登录模块语音验证基于[Core Speech Kit](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/core-speech-introduction)的文本转语音能力，TtsService封装TTS引擎的创建、朗读与释放，逐位朗读验证码数字。

**代码参考**

代码详情参见[无障碍适配代码实现](#section1359743664819)。

## 行业创新设计

> 说明
>
> 结合HarmonyOS生态，针对行业的创新场景设计，开发者可以参考行业创新设计方案，实现创新场景代码。

### 地址信息填充

**场景说明**

收件人信息涉及到多个字段：所在区域、详细地址、收货人姓名和手机号，可以通过点击按钮直接获取通讯录手机号、当前定位信息。

**创新设计**

* 通过[联系人](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-contact#contactselectcontacts10-2)拉起通讯录窗口，根据选择的手机号码自动填入表单对应位置。
* 通过[位置服务](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-geolocationmanager#geolocationmanagergetcurrentlocation-2)快速获取当前定位信息并填入对应表单对应位置。

## 应用框架代码

> 说明
>
> 本篇代码非应用的全量代码，只包括应用的部分框架代码。

### 代码运行环境

**软件要求**

* DevEco Studio版本：DevEco Studio 26.0 Release及以上。
* HarmonyOS SDK版本：HarmonyOS SDK 26.0.0（API 26 Release）及以上。

**硬件要求**

* 设备类型：手机。
* HarmonyOS系统：HarmonyOS 26.0.0及以上。
* 特殊硬件：摄像头。

**环境搭建**

* 安装DevEco Studio，详情请参考[使用指南](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-tools-overview)。

**历史工程迁移**

开发者使用HarmonyOS 26.0.0及以上版本导入代码，使用一体化的[历史工程迁移能力](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/agc-harmonyos-project-migration)，帮助开发者快速完成工程转换。

### 代码结构解读

本篇代码非应用的全量代码，只包主要应用框架代码，开发者可以通过链接下载全量的框架代码。

整个框架代码结构分为10个HAR包，所有的HAR在同一个IDE工程中维护开发。

**图 8 包结构图**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/18wdYi1PTOeBNzb0VKei4w/zh-cn_image_0000002818542398.png?HW-CC-KV=V1&HW-CC-Date=20261230T090700Z&HW-CC-Expire=31536000000&HW-CC-Sign=18AFABBEFB6DB47FDB302E0A0744B9767D660949875E8235A288F6A1BCC96F8B)

10个HAR分别为common，camera，commoditydetail，conversation，home，login，orderdetail， personal，search，shopcart。

```ts
├── common/src/main/ets                                //公共模块
│   ├── components
│   │   ├── AddressFormPage.ets                        // 地址表单页
│   │   ├── CommodityList.ets                          //商品列表组件
│   │   ├── CounterProduct.ets                         // 数量加减组件
│   │   ├── DetailAddressView.ets                      // 地址详情视图
│   │   ├── EmptyComponent.ets                         // 空页面组件
│   │   └── ShippingAddress.ets                        // 收货地址页
│   ├── constants
│   │   ├── BreakpointConstants.ets
│   │   ├── CameraConstants.ets
│   │   ├── GridConstants.ets
│   │   └── StyleConstants.ets
│   ├── service
│   │   └── AlbumService.ets                           // 相册选图服务
│   ├── utils
│   │   ├── AccessibilityAnnouncer.ets                 // 无障碍播报工具
│   │   ├── BreakpointSystem.ets                       // 断点监听系统
│   │   ├── CommonDataSource.ets
│   │   ├── LocalDataManager.ets                       //本地数据管理
│   │   ├── LocationManager.ets
│   │   ├── Logger.ets
│   │   ├── PermissionsRequest.ets
│   │   ├── ScreenReaderMonitor.ets                    // 屏幕朗读开关监听
│   │   └── Utils.ets                                  //通用工具（joinSpecValues等）
│   └── viewmodel
│       ├── AddressData.ets                            //预设地址数据
│       ├── CommodityModel.ets
│       ├── OrderModel.ets
│       ├── ProductModel.ets
│       └── ShopData.ets                               //本地化种子数据
├── features
│   ├── camera/src/main/ets                            //扫码/识图模块
│   │   ├── accessibility
│   │   │   └── CameraPageAccessibility.ets            // 相机页无障碍辅助
│   │   ├── components
│   │   │   ├── CameraPage.ets
│   │   │   ├── CustomCamera.ets                       // 自定义拍照识图
│   │   │   ├── CustomScan.ets                         // 自定义扫码
│   │   │   └── SearchSimilarDialog.ets                // 找相似弹窗
│   │   └── service
│   │       └── CameraService.ets                      // 相机服务封装
│   ├── commoditydetail/src/main/ets                   // 商品详情模块
│   │   ├── accessibility
│   │   │   └── VideoPlayerViewAccessibility.ets       // 视频播放器无障碍辅助
│   │   ├── components
│   │   │   ├── CapsuleGroupButton.ets
│   │   │   ├── CommodityDetail.ets
│   │   │   ├── CommodityDetailPage.ets
│   │   │   ├── SpecificationDialog.ets                // 规格选择弹窗
│   │   │   └── VideoPlayerView.ets                    //视频播放器
│   │   ├── constants
│   │   │   └── CommodityConstants.ets
│   │   ├── utils
│   │   │   └── ShareOperations.ets                    // 分享能力
│   │   └── viewmodel
│   │       ├── CommodityDetailData.ets
│   │       ├── TypeModel.ets
│   │       └── VideoPlayerController.ets              // 视频播放控制器
│   ├── conversation/src/main/ets                      // 消息模块
│   │   ├── accessibility
│   │   │   ├── ConversationListAccessibility.ets      //消息列表无障碍辅助
│   │   │   ├── MessageBubbleAccessibility.ets         // 消息气泡无障碍辅助
│   │   │   └── VoiceComponentAccessibility.ets        // 语音组件无障碍辅助
│   │   ├── components
│   │   │   ├── ButtonWithWaterRipples.ets
│   │   │   ├── ConversationDetail.ets
│   │   │   ├── ConversationDetailBottom.ets
│   │   │   ├── ConversationDetailItem.ets
│   │   │   ├── ConversationDetailNone.ets
│   │   │   ├── ConversationDetailTopSearch.ets
│   │   │   ├── ConversationItem.ets
│   │   │   ├── ConversationList.ets
│   │   │   ├── HomeTopSearch.ets
│   │   │   ├── IntroduceText.ets
│   │   │   ├── MessageBubble.ets
│   │   │   ├── NormalText.ets
│   │   │   ├── SimpleImageViewer.ets                  //图片查看器
│   │   │   ├── StandardIcon.ets
│   │   │   └── VoiceComponent.ets
│   │   ├── constant
│   │   │   └── HomeConstants.ets
│   │   ├── utils
│   │   │   └── Util.ets
│   │   └── viewmodel
│   │       ├── AudioRecorder.ets
│   │       ├── AVPlayer.ets
│   │       ├── ConversationModel.ets                  //会话模型
│   │       └── ConversationViewModel.ets
│   ├── home/src/main/ets                              // 首页模块
│   │   ├── components
│   │   │   ├── AIImage.ets
│   │   │   └── Home.ets                               // 首页
│   │   ├── utils
│   │   │   └── PictureRecognize.ets
│   │   └── viewmodel
│   │       └── HomeData.ets
│   ├── login/src/main/ets                             // 登录模块
│   │   ├── accessibility
│   │   │   └── LoginAccessibility.ets                 //登录无障碍辅助
│   │   ├── components
│   │   │   ├── Login.ets                              //登录页
│   │   │   └── Register.ets                           // 注册页
│   │   └── viewmodel
│   │       ├── AccountDataBase.ets
│   │       ├── AccountManager.ets                     // 账号管理
│   │       └── TtsService.ets                         //TTS语音合成服务
│   ├── orderdetail/src/main/ets                       // 订单模块
│   │   ├── components
│   │   │   ├── AddressInfo.ets
│   │   │   ├── CommodityOrderItem.ets
│   │   │   ├── CommodityOrderList.ets
│   │   │   ├── ConfirmOrder.ets
│   │   │   ├── ConfirmOrderPage.ets
│   │   │   ├── HeaderBar.ets
│   │   │   ├── OrderDetailList.ets
│   │   │   ├── OrderDetailListPage.ets
│   │   │   ├── OrderListContent.ets
│   │   │   ├── Payment.ets
│   │   │   ├── PayOrder.ets
│   │   │   └── PayOrderPage.ets
│   │   ├── constants
│   │   │   └── OrderDetailConstants.ets
│   │   └── viewmodel
│   │       └── OrderData.ets
│   ├── personal/src/main/ets                          //我的模块
│   │   ├── components
│   │   │   ├── IconButton.ets
│   │   │   ├── Personal.ets
│   │   │   └── Setting.ets
│   │   ├── constants
│   │   │   └── PersonalConstants.ets
│   │   └── viewmodel
│   │       ├── IconButtonModel.ets
│   │       └── PersonalData.ets
│   ├── search/src/main/ets                            // 搜索模块
│   │   ├── components
│   │   │   └── SearchPage.ets
│   │   ├── constants
│   │   │   └── SearchConstants.ets
│   │   └── viewmodel
│   │       └── SearchHistoryViewModel.ets             // 搜索历史管理
│   └── shopcart/src/main/ets                          //购物车模块
│       ├── accessibility
│       │   └── ShopCartAccessibility.ets              // 购物车无障碍辅助
│       ├── components
│       │   └── ShopCart.ets
│       └── constants
│           └── ShopCartConstants.ets
└── product/phone/src/main/ets                         //入口模块
    ├── constants
    │   └── PageConstants.ets
    ├── entryability
    │   └── EntryAbility.ets
    ├── pages
    │   ├── Index.ets
    │   ├── MainPage.ets
    │   └── SplashPage.ets
    └── viewmodel
        └── MainPageData.ets
```

### 商品扫码代码实现

使用[Scan Kit（统一扫码服务）](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/scan-kit-guide)实现扫码能力。本示例采用自定义界面扫码能力，支持对条形码、二维码等进行扫码识别，获得码类型、码值等信息。开发者集成自定义界面扫码能力可以自行定义扫码的界面样式。

1. 扫码页通过XComponent承载相机预览流，加载完成后获取surfaceId：

   ```ts
   XComponent({
     type: XComponentType.SURFACE,
     controller: this.mXComponentController
   })
     .onLoad(async () => {
       // Obtain the surface ID of the XComponent
       this.surfaceId = this.mXComponentController.getXComponentSurfaceId();
       // ...
       this.init();
     })
     .width(this.cameraWidth)
     .height(this.cameraHeight)
     .position({ x: this.offsetX, y: this.offsetY });
   ```

2. 初始化扫码选项并调用customScan.init初始化扫码能力：

   ```ts
   init() {
     if (!this.userGrant) {
       return;
     }
     let options: scanBarcode.ScanOptions = {
       scanTypes: [scanCore.ScanType.ALL],
       enableMultiMode: false,
       enableAlbum: true
     };
     // Step 2 of custom startup: set the preview stream layout size
     this.setDisplay(this.getUIContext());
     try {
       // Step 3 of custom startup: initialize the scanning capability
       customScan.init(options);
     } catch (error) {
       hilog.error(0x0001, TAG, `Failed to init customScan. Code: ${error.code}, message: ${error.message}`);
     }
     this.initCamera();
   }
   ```

3. 调用customScan.start传入ViewControl启动扫码，通过Promise接收识别结果；识别成功后暂停并释放相机流，弹出找相似服务弹窗：

   ```ts
   initCamera() {
     // ...
     this.scanResult = [];
     let viewControl: customScan.ViewControl = {
       width: this.cameraWidth,
       height: this.cameraHeight,
       surfaceId: this.surfaceId
     };
     try {
       // Step 4 of custom startup: start scanning and receive the result through a promise callback
       customScan.start(viewControl)
         .then(async (result: Array<scanBarcode.ScanResult>) => {
           // ...
           if (result.length) {
             // Save the code value and open the result dialog
             this.scanResult = result;
             // Pause the camera stream after the scan result is obtained
             await this.customScanStop();
             await this.customScanRelease();
             this.dialogController.open();
           }
         })
         .catch((err: BusinessError) => {
           hilog.error(0x0001, TAG, `Failed to start customScan. error: ${err}`);
         });
     } catch (error) {
       hilog.error(0x0001, TAG, `Failed to start customScan. Code: ${error.code}, message: ${error.message}`);
     }
   }
   ```

   开发者需要申请相机权限，需要在配置文件module.json5里添加ohos.permission.CAMERA，参见[应用权限列表](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/app-permissions)。

### 以图识物代码实现

使用HarmonyOS [Camera Kit（相机服务）](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/camera-shooting)能力。

1. 识图页通过XComponent承载相机预览流，加载完成后获取surfaceId，并按屏幕尺寸计算预览流布局：

   ```ts
   XComponent({
     type: XComponentType.SURFACE,
     controller: this.xcomponentController
   })
     .onLoad(async () => {
       this.surfaceId = this.xcomponentController.getXComponentSurfaceId();
       this.setDisplay(this.getUIContext());
       this.init();
     })
     .width(this.cameraWidth)
     .height(this.cameraHeight)
     .position({ x: this.offsetX, y: this.offsetY });
   ```

2. init中调用CameraService.initCamera打开相机会话，识别完成后弹出找相似服务弹窗：

   ```ts
   async init() {
     this.url = '';
     await CameraService.initCamera(this.surfaceId, this.getUIContext().getHostContext() as common.BaseContext, () => {
       this.dialogController.open();
     });
   }
   ```

开发者可以基于此示例代码，使用[AI识图](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/vision-imageanalyzer)能力，实现识图搜索功能。

### 消息消除代码实现

1. 会话模型ConversationModel维护会话列表与未读总数，提供单条消除、一键全部清除与删除会话三类消除操作。单条消除与删除会话均先做索引边界校验，每次操作后调用statisticMessage重新汇总未读总数：

   ```ts
   @ObservedV2
   export class ConversationModel {
     @Trace conversationList: ConversationData[] = [];
     @Trace totalUnread: number = 0;

     // ...

     /**
      * Clean the unread count of the conversation by index.
      *
      * @param index index of the conversation
      */
     cleanSingleMessageByIndex(index: number): void {
       if (index < 0 || index >= this.conversationList.length) {
         return;
       }
       this.conversationList[index].numbers = 0;
       this.statisticMessage();
     }

     /**
      * Clean the unread counts of all conversations.
      */
     cleanAllUnread(): void {
       this.conversationList.forEach((item: ConversationData) => {
         item.numbers = 0;
       });
       this.statisticMessage();
     }

     /**
      * Delete the conversation by index.
      *
      * @param index index of the conversation
      */
     deleteConversationByIndex(index: number): void {
       if (index < 0 || index >= this.conversationList.length) {
         return;
       }
       this.conversationList.splice(index, 1);
       this.statisticMessage();
     }
   }
   ```

2. 消息列表标题栏提供一键清除入口：当前无未读消息时弹出轻提示，存在未读时调用cleanAllUnread清除全部会话的未读角标，标题栏高度按断点自适应：

   ```ts
   HomeTopSearch({
     title: HomeConstants.CONVERSATION_TITLE,
     onCleanClick: (): void => {
       if (this.conversationModel.totalUnread === 0) {
         this.getUIContext().getPromptAction().showToast({ message: $r('app.string.no_unread_message') });
       } else {
         this.conversationModel.cleanAllUnread();
       }
     }
   })
     .height(new BreakPointType({
       sm: '11%',
       md: '11%',
       lg: '10%'
     }).getValue(this.currentBreakpoint));
   ```

   聊天页面支持录制语音消息，录制前需要动态申请麦克风权限，并在配置文件module.json5里添加ohos.permission.MICROPHONE，参见[应用权限列表](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/app-permissions)。

### 无障碍适配代码实现

本案例所有页面均已适配无障碍屏幕朗读能力，本节介绍聊天页面（位于消息模块）、购物车列表页、商品详情页视频播放器、相机页面的屏幕朗读适配，以及登录模块针对视障人群推出的语音验证功能。

1. 聊天页面屏幕朗读适配
   1. 消息气泡按消息类型提供朗读文本，文本消息朗读"发送方+内容"，图片消息朗读"发送方"，语音消息聚合为单个朗读焦点并朗读"发送方+时长"：

      ```ts
      @Builder
      MessageContent() {
        if (this.type === HomeConstants.CONTENT_TYPE_WORD) {
          Text(this.content)
            // ...
            .accessibilityText(MessageBubbleAccessibility
              .getTextA11yText(this.getUIContext().getHostContext(), this.content, this.isReceived));
        } else if (this.type === HomeConstants.CONTENT_TYPE_IMAGE) {
          Image(this.content)
            // ...
            .onClick(() => {
              this.onPreviewImg(this.content);
            })
            .accessibilityText(this.isReceived ? $r('app.string.peer_message') : $r('app.string.your_message'));
        } else if (this.type === HomeConstants.CONTENT_TYPE_VOICE) {
          Row() {
            Image($r('app.media.ic_public_voice'))
              .width($r('app.float.voice_record_dynamic_effect_width_image'))
              .height($r('app.float.voice_record_dynamic_effect_height_image'));
            Text(`${this.content}"`)
              .fontSize($r('app.float.voice_record_dynamic_effect_font_size_text'))
              .margin($r('app.float.voice_record_message_margin'));
          }
          // ...
          .onClick(() => {
            if (this.voicePath.length > 0) {
              this.avPlayer.playRecord(this.voicePath);
            }
          })
          .accessibilityGroup(true)
          .accessibilityText(MessageBubbleAccessibility
            .getVoiceMessageA11yText(this.getUIContext().getHostContext(), this.content, this.isReceived));
        } else {
          Blank();
        }
      }
      ```


   2. 辅助类MessageBubbleAccessibility按消息类型构建朗读文本，将本地化的发送方文案与消息内容或语音时长拼接：

      ```ts
      export class MessageBubbleAccessibility {
        /** Builds the spoken text for a text message bubble: sender plus content. */
        static getTextA11yText(context: common.Context | undefined, content: string, isReceived: boolean): string {
          if (!context) {
            return `${content}`;
          }
          return `${context.resourceManager.getStringSync(isReceived ? $r('app.string.peer_message').id : $r('app.string.your_message').id)} ` + `${content}`;
        }

        /** Builds the spoken text for a voice message bubble: sender plus duration. */
        static getVoiceMessageA11yText(context: common.Context | undefined, content: string, isReceived: boolean): string {
          if (!context) {
            return `${content}"`;
          }
          return `${context.resourceManager.getStringSync(isReceived ? $r('app.string.peer_message').id : $r('app.string.your_message').id)} ` + `${context.resourceManager.getStringSync($r('app.string.voice_message_duration').id, Number(content))}`;
        }
      }
      ```

2. 购物车列表页屏幕朗读适配
   1. 列表项聚合为一个朗读焦点，通过accessibilityChecked朗读选中状态，并通过accessibilityNextFocusId保证删除条目后焦点顺序正确：

      ```ts
      .accessibilityLevel('yes')
      .accessibilityGroup(true, { accessibilityPreferred: true })
      .id(`CartItem${index}`)
      .accessibilityNextFocusId(ShopCartAccessibility.getNextFocusId(index, this.products.length,
        this.hasSelectedProduct()))
      .accessibilityCustomActions(ShopCartAccessibility.getCartCustomActions(
        this.getUIContext().getHostContext(), this.isItemSelected(item),
        this.getCounterController(item.id),
        (): void => {
          this.toggleSelect(item);
        },
        (): number => {
          this.products = this.localDataManager.deleteShopCart([item.id]);
          return this.products.length;
        }))
      .accessibilityChecked(this.isItemSelected(item));
      ```

   2. 购物车列表项暴露"选择/取消选择、加数量、减数量、删除"自定义朗读操作，数量变化与选中变化后主动播报：

      ```ts
      static getCartCustomActions(context: common.Context | undefined, isSelected: boolean,
        controller: CounterProductController, onToggleSelect: () => void,
        onDelete: () => number): AccessibilityCustomAction[] {
        const actions: AccessibilityCustomAction[] = [];
        actions.push({
          name: isSelected ? $r('app.string.deselect_item') : $r('app.string.select_item'),
          onAction: (): void => {
            onToggleSelect();
            AccessibilityAnnouncer.announce(context,
              isSelected ? $r('app.string.address_unchecked') : $r('app.string.address_checked'));
          }
        });
        actions.push({
          name: $r('app.string.quantity_increase'),
          onAction: (): void => {
            controller.increase();
            ShopCartAccessibility.announceQuantity(context, controller.getCount());
          }
        });
        if (controller.getCount() > 1) {
          actions.push({
            name: $r('app.string.quantity_decrease'),
            onAction: (): void => {
              controller.decrease();
              ShopCartAccessibility.announceQuantity(context, controller.getCount());
            }
          });
        }
        actions.push({
          name: $r('app.string.delete'),
          onAction: (): void => {
            ShopCartAccessibility.announceQuantity(context, onDelete());
          }
        });
        return actions;
      }
      ```

3. 商品详情页视频播放器屏幕朗读适配
   1. 视频播放器监听屏幕朗读开关，开启时中央播放按钮常显（随时可聚焦发起播放），控制条保持可见，避免依赖"点击唤出"的隐式交互：

      ```ts
      isCenterButtonVisible(): boolean {
        // Screen reader on: always visible so playback can be started/focused
        // at any time; original auto-hide logic when it is off.
        if (this.isScreenReaderOn) {
          return true;
        }
        return !this.hasStarted || !this.isPlaying || this.showControls;
      }

      isBottomRowVisible(): boolean {
        if (this.isScreenReaderOn) {
          return this.hasStarted;
        }
        return this.hasStarted && (!this.isPlaying || this.showControls);
      }
      ```

   2. 视频播放/暂停切换后，通过辅助类主动播报当前状态：

      ```ts
      static togglePlayAnnounce(context: common.Context | undefined, isPlaying: boolean): void {
        AccessibilityAnnouncer.announce(context,
          isPlaying ? $r('app.string.video_pause_playback') : $r('app.string.video_start_playing'));
      }
      ```

4. 相机页面屏幕朗读适配
   1. "扫码/识物"两个页签分别聚合为朗读焦点，以accessibilityChecked播报选中态并暴露切换自定义操作：

      ```ts
      Row() {
        Text($r('app.string.scan_code'))
          .fontColor(this.currentIndex === 0 ? '#E6000000' : '#99FFFFFF')
          .fontSize(14)
          .fontWeight(this.currentIndex === 0 ? 500 : 400)
          .textAlign(TextAlign.Center)
          .width(134);
      }
      .width(243)
      .justifyContent(FlexAlign.Start)
      .accessibilityGroup(true)
      .accessibilityLevel('yes')
      .accessibilityChecked(this.currentIndex === 0)
      .accessibilityCustomActions(CameraPageAccessibility.getScanCodeActions(
        this.getUIContext().getHostContext(), this.tabsController, this.currentIndex));

      Row() {
        Text($r('app.string.identify_image'))
          .fontColor(this.currentIndex === 1 ? '#E6000000' : '#99FFFFFF')
          .fontSize(14)
          .fontWeight(this.currentIndex === 1 ? 500 : 400)
          .textAlign(TextAlign.Center)
          .width(134);
      }
      .width(243)
      .justifyContent(FlexAlign.End)
      .accessibilityGroup(true)
      .accessibilityLevel('yes')
      .accessibilityChecked(this.currentIndex === 1)
      .accessibilityCustomActions(CameraPageAccessibility.getIdentifyImageActions(
        this.getUIContext().getHostContext(), this.tabsController, this.currentIndex))
      .accessibilityNextFocusId(this.currentIndex === 0 ? 'album_scan' : 'album_camera');
      ```

   2. 相机页辅助类构建"切换到扫码/识物"自定义朗读操作，切换完成后主动播报：

      ```ts
      static getScanCodeActions(context: common.Context | undefined, tabsController: TabsController,
        currentIndex: number): AccessibilityCustomAction[] {
        if (currentIndex === 0) {
          return [];
        }
        return [{
          name: $r('app.string.switch_to_scan_code'),
          onAction: (): void => {
            CameraPageAccessibility.switchToScanCode(context, tabsController, currentIndex);
          }
        }];
      }

      static getIdentifyImageActions(context: common.Context | undefined, tabsController: TabsController,
        currentIndex: number): AccessibilityCustomAction[] {
        if (currentIndex === 1) {
          return [];
        }
        return [{
          name: $r('app.string.switch_to_identify_image'),
          onAction: (): void => {
            CameraPageAccessibility.switchToIdentifyImage(context, tabsController, currentIndex);
          }
        }];
      }
      ```

5. 登录模块语音验证
   1. 进入语音验证后生成四位随机数字，点击"播放语音"可重复朗读，输入匹配后通过验证：

      ```ts
      startVoiceCaptcha(): void {
        this.clearVerifyTimer();
        this.captchaStep = CAPTCHA_STEP_VOICE;
        this.voiceDigits = this.generateVoiceDigits();
        this.voiceInput = '';
      }

      async replayVoice(): Promise<void> {
        await this.speakVoiceDigits();
      }

      confirmVoiceCaptcha(): void {
        if (this.voiceDigits !== '' && this.voiceInput === this.voiceDigits) {
          LoginAccessibility.announceVoiceVerified(this.getUIContext().getHostContext());
          this.passCaptcha();
          return;
        }
        this.showToast($r('app.string.voice_verify_failed'));
        this.voiceDigits = this.generateVoiceDigits();
        this.voiceInput = '';
      }
      ```

   2. TtsService封装Core Speech Kit文本转语音引擎，逐位朗读验证码数字：

      ```ts
      /**
       * Speaks the given text. Any speech in progress is stopped first.
       * Resolves false when the engine is unavailable or speaking fails.
       */
      async speak(text: string): Promise<boolean> {
        const ready = await this.ensureEngine();
        if (!ready || this.engine === undefined) {
          return false;
        }
        this.stop();
        this.requestSeq++;
        try {
          this.engine.speak(text, {
            requestId: `tts${Date.now()}${this.requestSeq}`
          });
          return true;
        } catch (error) {
          const err = error as BusinessError;
          console.error(`tts speak failed, code: ${err.code}, message: ${err.message}`);
          return false;
        }
      }
      ```

### 示例代码

[购物商城全场景应用案例示例代码](https://gitcode.com/scenario_samples/MultiShopping)
