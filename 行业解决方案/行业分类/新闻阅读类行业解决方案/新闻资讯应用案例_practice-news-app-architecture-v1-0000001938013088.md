# 新闻资讯应用案例

## 简介

本文档为新闻阅读类HarmonyOS应用的架构设计实践，提供新闻阅读类应用常见的新闻资讯展示、新闻视频播放、用户评论互动等功能，帮助开发者快速构建一款新闻阅读类应用。

* Stage开发模型+声明式UI开发范式。
* 按照应用设备形态，规划一个手机设备Entry类型HAP包。
* 本实践性能优先，应用程序包大小可控，且无单独加载模块场景，业务模块包类型采用HAR包。

## 应用布局

> 说明
>
> 实践应用框架代码运行图，开发者可以基于框架代码替换相关资源文件，以保证应用良好的使用体验。

|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|* 应用首页采用常见页面导航布局。 * 首页底部导航包含新闻、视频、直播、我的四个功能入口，分别对应四个功能模块。 * 新闻页面上部是新闻分类，包括：头条、体育、时政等，用户可以根据自己的喜好进行切换。 * 新闻详情页下面是用户互动区域，用户可以针对新闻进行评论、收藏、点赞、转发等。 * 我的页是用户账号管理，包括：用户账号登录，用户的评论记录、用户的收藏记录等。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/SxK1_qVfSR2GURgEkaQoVA/zh-cn_image_0000002832333961.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=C885D952A2326708A8FCD88409A9F2E504EE883142CB9E5BD10A3D078EDD35BC "单击放大")|

## 应用架构设计

### 模块划分

根据行业应用的功能，按照高内聚、低耦合的原则，常见新闻日报类应用功能以及职责划分模块如下，开发者在实际设计过程中，可以根据模块的复杂程度实际情况再进一步细分：

|模块名称|功能点|
|:---|:---------------------|
|新闻|新闻列表、新闻详情、新闻分类等。|
|视频|视频列表、视频播放等。|
|直播|直播列表等。|
|我的|用户登录、账号管理，用户评论、点赞、收藏等。|
[**表1**模块划分]

### 软件视图设计

应用分层模块类型划分指导，参见[分层模块化实践](https://developer.huawei.com/consumer/cn/doc/architecture-guides/practice-common-app-layered-v1-0000001916033058)。

产品定制层：本实践只涉及手机端，设计为一个HAP，包含页面框架、导航、手机独有资源等。

基础特性层："新闻"、"视频"、"直播"、"我的"等功能模块设计为HAR包，被上层引用。

公共能力层：本实践将"账号"、"网络交互"、"DFX"等基础公共模块打包为HAR包被上层业务组件引用。

**图1**软件视图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/-Dn3lu_-Sa-R08fj9-CkFw/zh-cn_image_0000002832336433.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CE38BE57E0391E84DC6B3CEA9445C97E0C610ABF623F2CE26174F7CB4C0F241 "单击放大")

### 逻辑视图设计

根据本应用功能的模块以及依赖，分解对基础服务以及三方的依赖，逻辑视图如下：

**图2**逻辑视图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/hSX00Ac7RA-e0qERweuW1Q/zh-cn_image_0000002832256741.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD5250F8A8895B929035D405F32334074357672070D0A39445F6AEC6B718EA31 "单击放大")

## 公共关键技术方案

介绍行业应用通用的公共关键技术，详见[公共关键技术方案](https://developer.huawei.com/consumer/cn/doc/architecture-guides/practice-common-app-architecture-v1-0000001944207793)。

## 行业关键技术方案

### 上拉加载下拉刷新技术方案

**功能设计**

通过组件pullToRefresh实现下拉刷新页面，上拉加载更多数据效果。效果如图所示：

**图3**上拉加载下拉刷新效果示意

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/iNFnyNn3SVCunwbL7gYc6Q/zh-cn_image_0000002832259253.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C80631608D28745E712DF93A3E471D5DFDC18BAA9712D2E01D3EC177175D7F0 "单击放大")

**方案设计**

* 使用pullToRefresh组件，将列表组件、绑定的数据对象和scroller对象包含进去，并添加上滑与下拉方法。
* 支持LazyForEach的数据作为数据源，使用的List组件需要设置edgeEffect属性为(EdgeEffect.None)。

**代码参考**

代码详情参见[上拉加载下拉刷新实现](#section3250182303610)。

### 首页feed流技术方案

**功能设计**

通过懒加载实现首页feed流快速渲染与流畅滑动。效果如图所示：

**图4**首页feed流效果示意

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/e4o9hmuOSa-0JFvfR7TaMQ/zh-cn_image_0000002804101814.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2A4D09C236AC9240689E1B0F77F73A3C1EFB20DE1351A6030E674434678850D "单击放大")

**方案设计**

新闻应用列表数据往往会达到上万条，针对这类大量数据加载的长列表应用，使用懒加载解决一次性加载长列表数据耗时长、占用过多资源的问题，可以提升页面响应速度，使用LazyForEach对子组件进行渲染。

**代码参考**

代码详情参见[首页feed流实现](#section623617151479)。

## 行业创新设计

> 说明
>
> 结合HarmonyOS生态，针对行业的创新场景设计，开发者可以参考行业创新设计方案，实现创新场景代码。

### 新闻资讯语音播报

**场景说明**

在新闻阅读页面，如果用户不方便看手机，可以点击语音播报按钮，通过听新闻的方式来了解新闻资讯信息。

**创新设计**

通过集成小艺智慧语音Speech Kit，在用户不方便或者无法查看屏幕文字的时候，为用户朗读新闻，提供资讯。

**图5**新闻资讯语音播报示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/PgZvnMZOT96a4B7k-EU2sQ/zh-cn_image_0000002803943628.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E57F1CC38DE6080F89B6B231C65B514E8FE4DAFAA057F74A785ACE1D51F34D0 "单击放大")

**代码参考**

代码详情参见[新闻资讯语音播报实现](#section610512141572)。

## 应用框架代码

> 说明
>
> 本篇代码非应用的全量代码，只包括应用的部分框架代码。
>
> **框架代码中登录验证，只是UI能力，手机号输入满11位，任意密码可登录，开发者自行补齐相关鉴权认证**。

### 代码运行环境

环境准备

* 本示例基于DevEco Studio 7.0.0 Release版本进行编译运行。
* 本示例基于API Version 26 Release版本进行开发与验证。
* 本示例基于HarmonyOS 7.0.0 Release版本进行开发。

环境搭建

* 安装DevEco Studio，详情请参考[使用指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-tools-overview)。

### 代码结构解读

本篇代码非应用的全量代码，只包括脱敏后的应用的框架代码，开发者可以通过链接下载全量的框架的代码。

结构图中展示了应用的部分HAR模块结构。

整个框架代码结构分为多HAR，所有的HAR在同一个IDE工程中维护开发。

```ts
├── AppScope/                              // 应用全局配置与资源
├── common/                                // 公共HAR模块
│   ├── Index.ets                          // 模块导出入口
│   └── src/main/ets/
│       ├── constants/                     // 常量定义
│       │   ├── BreakpointConstants.ets    // 断点常量
│       │   ├── CommonConstants.ets        // 公共常量
│       │   └── StyleConstants.ets         //样式常量
│       ├── utils/                         //工具类
│       │   ├── BreakpointSystem.ets       // 断点监听
│       │   ├── BreakpointType.ets         //断点类型
│       │   ├── CommonDataSource.ets       // 列表数据源封装
│       │   ├── Logger.ets                 // 日志封装
│       │   └── SystemBarUtils.ets         // 状态栏字色设置
│       └── viewmodel/                     // 公共数据模型
│           ├── NewsDataSource.ets         // 新闻列表数据源
│           ├── VideoModel.ets             // 视频数据模型
│           └── ViewData.ets               // 视图数据模型
├── features/                              //业务HAR模块
│   ├── live/                              // 直播模块
│   │   ├── Index.ets                      // 模块导出入口
│   │   └── src/main/ets/components/
│   │       └── Live.ets                   // 直播页面
│   ├── news/                              // 新闻模块
│   │   ├── Index.ets                      // 模块导出入口
│   │   └── src/main/ets/components/
│   │       ├── AllClass.ets               // 分类编辑页
│   │       ├── Comment.ets                // 评论页
│   │       ├── NewsContent.ets            // 新闻详情页
│   │       └── PullToRefreshNews.ets      //新闻列表页
│   ├── personal/                          //个人中心模块
│   │   ├── Index.ets                      // 模块导出入口
│   │   └── src/main/ets/
│   │       ├── components/
│   │       │   ├── MyComment.ets          // 我的评论页
│   │       │   └── Personal.ets           // 个人中心页
│   │       └── viewmodel/
│   │           └── QuitLoginDialog.ets    // 退出登录弹窗
│   ├── service/                           //服务模块（未接入构建）
│   │   ├── Index.ets                      // 模块导出入口
│   │   └── src/main/ets/components/
│   │       └── Service.ets                // 服务页面
│   └── video/                             // 视频模块
│       ├── Index.ets                      // 模块导出入口
│       └── src/main/ets/components/
│           ├── VideoPage.ets              // 视频页
│           └── VideoPlayer.ets            // 视频播放器
└── product/phone/src/main/ets/            // 手机入口模块代码区
    ├── constants/
    │   ├── CommonConstants.ets            // 公共常量
    │   └── PageConstants.ets              // 页面常量
    ├── database/
    │   ├── tables/
    │   │   └── AccountTable.ets           // 账号表
    │   └── Rdb.ets                        // 关系型数据库封装
    ├── entryability/
    │   └── EntryAbility.ets               // 应用入口
    ├── entrybackupability/
    │   └── EntryBackupAbility.ets         // 备份恢复入口
    ├── pages/
    │   ├── LoginPage.ets                  // 登录页
    │   ├── MainPage.ets                   // 主页面
    │   ├── SplashPage.ets                 // 启动页
    │   └── VerifyPage.ets                 // 验证码页
    └── viewmodel/
        ├── AccountInfo.ets                // 账号信息
        ├── ConstantsInterface.ets         // 常量接口
        └── MainPageData.ets               // 主页数据
```

### 上拉加载下拉刷新实现

```ts
PullToRefresh({
data: $newsData,
scroller: this.scroller,
customList: () => {
  this.getListView();
},
onRefresh: () => {
  return new Promise<string>((resolve) => {
    setTimeout(() => {
      const mockDataRes: Resource = this.mockFlag ? MOCK_DATA_TWO_RES : MOCK_DATA_ONE_RES;
      this.replaceNewsData(mockDataRes);
      this.mockFlag = !this.mockFlag;
      resolve((this.getUIContext().getHostContext() as Context)
        .resourceManager.getStringSync(NEWS_RESOLVE_SUCCESS.id));
    }, NEWS_REFRESH_TIME);
  });
},
onLoadMore: () => {
  return new Promise<string>((resolve) => {
    setTimeout(() => {
      let newsModelMockData: ViewData[] =
        getNews(this.getUIContext().getHostContext() as Context, MOCK_DATA_ONE_RES);
      for (let j = CommonConstants.ZERO; j < Math.min(NEWS_MOCK_DATA_COUNT, newsModelMockData.length); j++) {
        this.newsData.pushData(newsModelMockData[j]);
      }
      resolve((this.getUIContext().getHostContext() as Context)
        .resourceManager.getStringSync(NEWS_RESOLVE_SUCCESS.id));
    }, NEWS_REFRESH_TIME);
  });
},
customLoad: null,
customRefresh: null
})
```

### 首页feed流实现

使用LazyForEach对子组件进行渲染：

```ts
List({ space: CommonConstants.LIST_SPACE, scroller: this.scroller }) {
  this.CustomSwiper();
  this.FastNews();
  LazyForEach(this.newsData, (item: ViewData, index: number) => {
    ListItem() {
      NewsItem({
        newsTitle: item.newsTitle,
        newsContent: item.newsContent,
        newsTime: item.newsTime,
        newsImage: item.newsImage
      }).reuseId(this.getReuseIdByIndex(index))
        .accessibilityRole(AccessibilityRoleType.BUTTON)
          .accessibilityText($r('app.string.news'))
          .onClick(() => {
          this.pageStack.pushPathByName('NewsContent', null);
        });
    }
    .backgroundColor($r('app.color.list_view_color'))
    .margin({
      left: new BreakpointType($r('app.float.page_col_padding_sm'), $r('app.float.page_col_padding_md'),
        $r('app.float.page_col_padding_lg')).getValue(this.currentBreakpoint),
      right: new BreakpointType($r('app.float.page_col_padding_sm'), $r('app.float.page_col_padding_md'),
        $r('app.float.page_col_padding_lg')).getValue(this.currentBreakpoint)
    })
    .borderRadius($r('app.integer.news_list_border_radius'));
  }, (item: ViewData) => `${item.newsId}_${this.systemLanguage}`);
}
.cachedCount(4)
.onScrollIndex((first: number) => {
  this.firstIndex = first;
})
.width($r('app.string.news_list_width'))
.height('100%')
.backgroundColor(Color.White)
.edgeEffect(EdgeEffect.None);
```

### 新闻资讯语音播报实现

```ts
private speak() {
  const requestGeneration: number = ++speechGeneration;
  let extraParam1: Record<string, Object> =
    { 'style': 'interaction-broadcast', 'locate': 'CN', 'name': 'EngineName' };
  let initParamsInfo: textToSpeech.CreateEngineParams = {
    language: getSpeechLanguage(this.systemLanguage),
    person: getSpeechPerson(this.systemLanguage),
    online: TTS_ONLINE_ENGINE,
    extraParams: extraParam1
  };

  // Set the engine creation parameters
  let speakListener: textToSpeech.SpeakListener = {
    // Callback when broadcast starts
    onStart(requestId: string, response: textToSpeech.StartResponse) {
      // ...
    },
    // Callback when broadcast completes
    onComplete(requestId: string, response: textToSpeech.CompleteResponse) {
      // ...
    },
    // Callback when stop completes, triggered after the stop method is called and finished
    onStop(requestId: string, response: textToSpeech.StopResponse) {
      // ...
    },
    // Return the audio stream
    onData(requestId: string, audio: ArrayBuffer, response: textToSpeech.SynthesisResponse) {
      // ...
    },
    // Report speech synthesis and playback errors
    onError(requestId: string, errorCode: number, errorMessage: string) {
      // ...
    }
  };

  // Call the createEngine method
  createSpeechEngine(initParamsInfo,
    (errorCode: number, errorMessage: string, engine: textToSpeech.TextToSpeechEngine | null) => {
      if (requestGeneration !== speechGeneration) {
        if (engine) {
          releaseSpeechEngine(engine);
        }
        return;
      }
      if (engine) {
        // ...
        // Receive the created engine instance
        ttsEngine = engine;
        // Set the listener
        ttsEngine.setListener(speakListener);
        // Set broadcast related parameters
        let extraParam: Record<string, Object> = {
          'queueMode': TTS_QUEUE_MODE,
          'speed': TTS_SPEED_DEFAULT,
          'volume': TTS_VOLUME_DEFAULT,
          'pitch': TTS_PITCH_DEFAULT,
          'languageContext': getSpeechLanguage(this.systemLanguage),
          'audioType': 'pcm',
          'soundChannel': TTS_SOUND_CHANNEL,
          'playType': TTS_PLAY_TYPE
        };
        let speakParams: textToSpeech.SpeakParams = {
          requestId: '123456789-b',
          extraParams: extraParam
        };
        // Call the speak method to start broadcast
        ttsEngine.speak(this.webResult, speakParams);
      } else {
        // Engine creation can fail when resources are unavailable
        // ...
        if (isSpeechNetworkError(errorCode, errorMessage)) {
          this.getUIContext().getPromptAction().showToast({
            message: $r('app.string.news_tts_network_unavailable')
          });
        }
        this.speechDialogController.close();
      }
    });

};
```

### 示例代码

[新闻资讯应用案例示例代码](https://gitcode.com/scenario_samples/NewsSolutionDemo)
