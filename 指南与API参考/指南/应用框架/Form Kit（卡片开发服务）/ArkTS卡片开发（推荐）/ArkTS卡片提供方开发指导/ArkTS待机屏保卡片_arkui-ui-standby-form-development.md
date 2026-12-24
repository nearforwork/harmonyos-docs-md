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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/yBSi_87LR9S5mn_HQFVlVA/zh-cn_image_0000002812745256.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=43CD4056D1BBC81D407C71C59030F54FCBF9354884840586F9089921BC82CEB8 "单击放大")

## 使用步骤

待机屏保支持卡片展示与卡片编辑功能（添加、移除），具体操作步骤如下：

1. 进入待机屏保界面：插入充电器或开启"不充电可显示" 开关，设备横屏锁屏并与桌面夹角45°~90°稳定摆放（折叠机需切换为外屏；同时折叠机支持帐篷模式显示），即可进入待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/Ru-V-pvNTsKGX4jTm0Z1hg/zh-cn_image_0000002840745101.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A83B2AB4245CE8F395544FDCB5DF429D3D72F4BC5BB75B5663FE475DB3C41B3 "单击放大")
2. 进入待机屏保编辑界面：在待机屏保界面长按或双指捏合即可进入编辑界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/Fi0sol4ETQaYjeNABfekLA/zh-cn_image_0000002840625111.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFCBD8D6E40B60D22787157A40866E51327BD5A6FB05F0FD9542DB27232FFB0B "单击放大")
3. 进入待机屏保卡片中心界面：在待机屏保编辑界面，上滑左侧或右侧列表至最后，点击"+"弹出卡片管理页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/rMmjT4jlRwCGvjT0wlAJJQ/zh-cn_image_0000002812585256.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B53F1248892330BC82F4C6A8BF36E59BEF4C2A65F1F7D1C4B0D74C9E42C10E2 "单击放大")
4. 进入待机屏保卡片管理页面：在待机屏保卡片中心点击"建议"会显示推荐的卡片，或者点击应用列表中的应用，弹出对应的卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/6gsB_3Z1RvSZiMN0mK56Yw/zh-cn_image_0000002812745258.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E496C8159A2ABD05F0238589A6688C81DAE6D596727715885BB5658BF244E0 "单击放大")
5. 添加卡片：在待机屏保卡片管理页面，选择好卡片后，点击"添加"按钮即可添加到待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/0-onLZsHSW6mtXQqb2DY3g/zh-cn_image_0000002840745103.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=77E3C4322ED7B02E0C2D957A82654FA4176316C1907AF4EF9449CB6BEF0745B2 "单击放大")
6. 移除卡片：进入待机屏保编辑界面，点击卡片右上角的"-"即可移除卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/cpoJ_pF5RTus7kSmLeAhBw/zh-cn_image_0000002840625113.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=A64C2871CEF1AE71FFDFD5D3C53649D59E35C75F00A1F0DB00945FBA2E8F4F71 "单击放大")

## 开发准备

### 待机屏保开放能力申请

待机屏保卡片会展示在设备的待机屏保界面，开发者需申请上架开放能力，用以保护数据隐私安全。

因此在应用调试或发布时，必须使用[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)，并在手动签名[申请Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)过程中[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)，创建应用时参考如下指导为应用接入开放能力。

1. 登录AppGallery Connect，选择"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/pG_yhylNToq4-J3z5kWlRw/zh-cn_image_0000002812745252.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=D27DC46B15974640E5FC8960DBCB59C2F269DADE8C5B8B07DEF4A9D06DD75428 "单击放大")
2. 在项目列表中找到您的项目，并点击选择需开启开放能力的应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/XM2UJrH4QUGVnFtDvy31lQ/zh-cn_image_0000002840745097.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4F7342F79F23B9B50A499E6E07A4D624974C3D058AF42EC244B74B1731CEA14 "单击放大")
3. 在"开放能力管理"页面，点击待机屏保卡片对应的申请按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ZrOm24kdTH6Cnd5vM2agPw/zh-cn_image_0000002812585258.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8DBCA5E8684E389CAF28032CD24B6A7BB0D3D64AD23028E4CF43E94D57DFF81 "单击放大")
4. 在"新建业务申请"窗口填写申请信息，然后点击"提交"。

   申请原因：必填，包括应用介绍、使用场景、申请用途，不超过512个字符。

   上传附件：选填，提供对应卡片UI设计释义材料，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/fWuQ0zzBTai_4ZPJAmi-WQ/zh-cn_image_0000002812745260.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=24936FD02F35C5396B5B4CE92261633B29A01DFAB9C580E472B9148885E719F0 "单击放大")
5. 返回"开放能力管理"页面，原"申请"按钮变为置灰显示的"申请"，待机屏保卡片的能力开关已勾选。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/0aKWCbivQFOYNhUMhYEqIA/zh-cn_image_0000002840745105.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFE3930C38A91A8CDE21E994F089638D1CB933D1445F4103D54D48B7037CE09F "单击放大")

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

