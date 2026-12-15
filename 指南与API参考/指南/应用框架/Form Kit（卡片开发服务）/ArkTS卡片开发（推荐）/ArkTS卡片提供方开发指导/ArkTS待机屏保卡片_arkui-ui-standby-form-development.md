# ArkTS待机屏保卡片

从API version 23开始，Form Kit提供在设备待机屏保界面（即横屏充电锁屏状态下显示的界面）上显示卡片的能力，用以展示重要信息，旨在待机下也可陪伴用户。待机屏保卡片用于展示天气、日历等信息，并支持用户个性化定制。

本文介绍了待机屏保卡片的使用步骤、约束限制，并给出开发指导。
> 说明
>
> 在待机屏保界面下默认为深色模式不会跟随系统。

## 亮点/特征

* 丰富待机显示，提供个性美观的待机显示页面，打造全场景、个性化的"百变"心灵陪伴。
* 提供情感陪伴和情绪价值，在工作的时候，日程待办，提升工作效率；在学习的时候，作为时钟摆台，陪伴学习。

## 约束和限制

1. 待机屏保卡片只支持 2*2尺寸的卡片。
2. 待机屏保卡片不推荐展示用户个人隐私敏感数据。
3. 待机屏保卡片有明确的UX设计规范。具体请参考设计指南中的[待机屏保](https://developer.huawei.com/consumer/cn/doc/doccenter-ux-design/system-features-service-widget-0000002087671904#section15977111914538)。
4. 待机屏保卡片只支持Phone中的部分机型。

## 开启方式

待机屏保功能在系统上默认是开启的，功能开关路径"设置>桌面和个性化>待机屏保设置"，开关界面如下图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/xy7xDTLuSKeiuyStc5wmtQ/zh-cn_image_0000002834465317.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2C82EBFD83260A2BC803D3D3A6272585B448AF295C903B143A8CF2D022BC18E "单击放大")

## 使用步骤

待机屏保支持卡片展示与卡片编辑功能（添加、移除），具体操作步骤如下：

1. 进入待机屏保界面：插入充电器或开启"不充电可显示" 开关，设备横屏锁屏并与桌面夹角45°~90°稳定摆放（折叠机需切换为外屏；同时折叠机支持帐篷模式显示），即可进入待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/HxsOirmXSqe7dM8ILdvG8g/zh-cn_image_0000002806145568.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=534D6D42F2D01EC456A88C9F5A858ADA0ED88FC392FB2EB96A276A5D3ECDBD1C "单击放大")
2. 进入待机屏保编辑界面：在待机屏保界面长按或双指捏合即可进入编辑界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/L5bO3MuERSyKZvgnx6q0zg/zh-cn_image_0000002834385325.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD21E0B2444EF07E6A522E959EADBF561713005B247A4ABB6574347B47B0F31A "单击放大")
3. 进入待机屏保卡片中心界面：在待机屏保编辑界面，上滑左侧或右侧列表至最后，点击"+"弹出卡片管理页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/Vl1J1-lfTsqCEAnGxWWCjA/zh-cn_image_0000002805985636.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEFA4290F4DAAEEA0F38514740EE808794CF11B996D99F04ED6E1DED0B14754E "单击放大")
4. 进入待机屏保卡片管理页面：在待机屏保卡片中心点击"建议"会显示推荐的卡片，或者点击应用列表中的应用，弹出对应的卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/eTNAYpqAQDukXEl9Kek5zg/zh-cn_image_0000002834465319.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FEB28C89BB71FD424F28F6E286B2B16DC1A4CF87B7C80EB41318BFD4F58F4CF "单击放大")
5. 添加卡片：在待机屏保卡片管理页面，选择好卡片后，点击"添加"按钮即可添加到待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/ZhAFZ-TJSyqRoIeyVQt2lA/zh-cn_image_0000002806145570.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=90356693BE8E1711818AE58C96D8F42ABF7E4D3819CB4C58D57B2A19D10B98FB "单击放大")
6. 移除卡片：进入待机屏保编辑界面，点击卡片右上角的"-"即可移除卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/x3P1x1_KSmiUgTkk9VQZDg/zh-cn_image_0000002834385327.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC0C9681D2C2E8E3EBA4A23BE93E96B2AF194E8BF9C63725134B27FFE89CC0DF "单击放大")

## 开发准备

### 待机屏保开放能力申请

待机屏保卡片会展示在设备的待机屏保界面，开发者需申请上架开放能力，用以保护数据隐私安全。

因此在应用调试或发布时，必须使用[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)，并在手动签名[申请Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)过程中[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)，创建应用时参考如下指导为应用接入开放能力。

1. 登录AppGallery Connect，选择"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/yrOt3gaWRA-gXGNcLHXtmA/zh-cn_image_0000002834465313.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8BB09FB230BAAFFB9A0BF8E25C1D6A3D60DE6E5E69BB6C1D3C003D773BE6E1B "单击放大")
2. 在项目列表中找到您的项目，并点击选择需开启开放能力的应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/dRO0MJSuQUm-FzMYoda_tg/zh-cn_image_0000002806145564.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=832FDF7554FCBE454E88508A134E5B3B0E0CAB47EB0DB4B14F0CED261D937BF0 "单击放大")
3. 在"开放能力管理"页面，点击待机屏保卡片对应的申请按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/I00D9YxpTa21WDmjCprV5Q/zh-cn_image_0000002805985638.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2FAD6DC8E822AAA6B7A7147CF5095D24EF87B6C74708DB3405DC7D699002EF5 "单击放大")
4. 在"新建业务申请"窗口填写申请信息，然后点击"提交"。

   申请原因：必填，包括应用介绍、使用场景、申请用途，不超过512个字符。

   上传附件：选填，提供对应卡片UI设计释义材料，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/xnWf-z0wT1636oMfY-F5sg/zh-cn_image_0000002834465321.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=01C0F0CF5618A17907352259ED6DD1B915D15CB74123949C18D0DF9049DD6162 "单击放大")
5. 返回"开放能力管理"页面，原"申请"按钮变为置灰显示的"申请"，待机屏保卡片的能力开关已勾选。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/YWA400IYTryW_HhZduvVJg/zh-cn_image_0000002806145572.png?HW-CC-KV=V1&HW-CC-Date=20261215T061729Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CD1596AFE3A2308806B7648A1397888F0B7DBE91685B38D50E04EECA91DB95E "单击放大")

   至此，您的应用已成功开通待机屏保开放能力。

## 开发步骤

下面给出示例，实现待机屏保卡片展示。

1. [创建卡片](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-creation)。

2. 配置卡片在待机屏保界面展示。

   如果卡片不需要展示在待机屏保界面，配置isSupported字段为false;如果卡片已适配待机屏保卡片UX规范，配置isAdapted字段为true，系统会把卡片布局组件中backgroundImage移除；如果卡片涉及隐私敏感信息，需要配置isPrivacySensitive字段为true，用户将卡片添加到待机屏保界面则会有蒙版覆盖。具体参考[配置文件字段说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-configuration#配置文件字段说明)。

```ts
  // entry/src/main/resources/base/profile/form_config.json
  {
    "forms": [
      {
        "name": "widget",
        "displayName": "$string:widget_display_name",
        "description": "$string:widget_desc",
        "src": "./ets/widget/pages/WidgetCard.ets",
        "uiSyntax": "arkts",
        "isDynamic": true,
        "isDefault": true,
        "updateEnabled": false,
        "scheduledUpdateTime": "10:30",
        "renderingMode": "autoColor",
        "updateDuration": 1,
        "defaultDimension": "1*2",
        "supportDimensions": [
          "1*2",
          "2*2"
        ],
        "standby": {
          "isSupported": true,
          "isAdapted": true,
          "isPrivacySensitive": false
        }
      }
    ]
  }
```

