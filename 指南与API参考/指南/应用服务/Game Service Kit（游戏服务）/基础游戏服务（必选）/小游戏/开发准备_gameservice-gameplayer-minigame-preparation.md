# 开发准备

## 创建小游戏

在华为应用市场发布小游戏，要求前往AppGallery Connect创建小游戏类元服务，具体操作请参见[创建小游戏](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-minigame-0000002434138360)。其中：

* "应用类型"：选择"元服务"。

* "应用分类"：选择"小游戏"。

> 说明
>
> 用于正式上架的游戏包名建议不要包含test、dev等信息。

## 申请版署实名认证

按照版署《关于开展网络游戏防沉迷实名认证系统接口对接工作的通知》，各游戏出版运营企业均要求在2021年6月1日前完成接入[网络游戏防沉迷实名认证系统](https://wlc.nppa.gov.cn/fcm_company/index.html#/login?redirect=/)，并获取"bizID（游戏备案识别码）"，再将bizID配置到AppGallery Connect，华为将为游戏自动对接国家新闻出版署的实名认证系统并开启强制实名认证，开发者无需进行额外的开发。具体操作请参见[版署实名认证申请](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-identification-applyfor-0000002660208647)。

## 申请备案

请参考[APP核准（APP备案）指引](https://developer.huawei.com/consumer/cn/doc/App/50130)、[快游戏核准（备案）指南](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-filing-guide-0000002318138840)和[国产游戏小程序核准（备案）准备](https://developer.huawei.com/consumer/cn/doc/games-guides/quickgame-filing-chinese-preparation-0000001979934858)完成小游戏备案，并保存好备案信息。

## 申请JSVM权限和存储空间管理开放能力

小游戏上架必须申请JSVM权限和存储空间管理开放能力，具体操作请参见[申请ACL权限和开放能力](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-acl-and-ability-0000002425276004)。

## 生成签名证书

数字证书和Profile文件等签名信息可以确保小游戏的完整性：

* 调试阶段，配置签名信息的具体操作请参见[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。

* 发布阶段，配置签名信息的具体操作请参见[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)。

## 配置签名证书指纹

AppGallery Connect会自动生成证书对应的公钥信息，并计算出对应的SHA256指纹。开发者前往AppGallery Connect获取并配置SHA256指纹，且每个游戏至多添加4个签名证书指纹，配置签名证书指纹的具体操作请参见[配置公钥指纹](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cert-fingerprint-0000002278002933)。
> 说明
>
> 请在调试阶段添加调试证书对应的指纹，在发布阶段添加发布证书对应的指纹。

## 配置APP ID、Client ID和权限信息

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，在"开发与服务"下选择项目及项目下的小游戏，获取"应用"下的APP ID和Client ID。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/gqiP_Ce7QvGutrYhsryUZA/zh-cn_image_0000002834466083.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=E795B4B17ADC04DD276B35F6ADF8C27583B8844577AB1FACA321B4859F02E7C1)
2. 在工程的entry模块module.json5文件中，新增metadata并配置client_id和app_id，同时新增requestPermissions以配置ACL权限和开放能力。如下所示：

   ```JSON5
   {
     "module": {
       "name": "entry",
       "type": "entry",
       "description": "$string:module_desc",
       "mainElement": "EntryAbility",
       "deviceTypes": [
         // ...
       ],
       // ...
       "pages": "$profile:main_pages",
       "abilities": [
         // ...
       ],
       "requestPermissions": [
         {
           "name": "ohos.permission.INTERNET" // 配置网络权限
         },
         {
           "name": "ohos.permission.kernel.ALLOW_EXECUTABLE_FORT_MEMORY"
         },
         {
           "name": "ohos.permission.atomicService.MANAGE_STORAGE"
         }
       ],
       "metadata": [ // 配置如下信息
         {
           "name": "client_id",
           "value": "xxx" // 配置为前面步骤中获取的Client ID
         },
         {
           "name": "app_id",
           "value": "xxx" // 配置为前面步骤中获取的APP ID
         }
       ]
     }
   }
   ```

## 配置APP ID映射关系

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，在"开发与服务"下选择项目及项目下的小游戏，左侧菜单选择"构建 > 游戏服务"，在右侧点击"新增配置"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/Z2ByyLgrQIqtQXrnI5rZew/zh-cn_image_0000002806146332.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C1327152EB82E22555ED911F36DECB016C6FEEC72FDCB1BFC892C4856645FC0)
2. 在弹出的"新增配置信息"窗口中填写信息，完成后点击"下一步"。

   > 说明
   >
   > 请正确配置HAP小游戏与RPK快游戏的映射关系。若开发者配置错误类型的游戏，将会提示重新选择游戏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/zTZc9GtKTw-CBnnJfBoi0A/zh-cn_image_0000002834386091.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C550EB9CA6A4F4259A51E9930DD15296EAA18CC46A53C2F507E56619C2926F4)

   |信息项|说明|
   |:-----------------|:-----------------|
   |HarmonyOS 5.0及以上游戏|请选择待上架的HAP小游戏。|
   |HarmonyOS 4及以下游戏|请选择已上架或草稿态的RPK快游戏。|

3. （可选）填写开发者服务器的回调地址，完成后点击"确定"提交APP ID映射关系的审批申请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/aVR_GOfYSaWmsaSTQJR2hQ/zh-cn_image_0000002805986404.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=3910B9B5C309BA2201BFBFFEFB479C8E9F2487544A6D0BF5EABC810B81A38915)
4. 若出现异常情况（例如在架状态不符合要求），将在提示框以红字提醒，建议点击"取消"并重新配置映射关系。若忽略异常情况点击"确定"继续提交申请，可能会造成映射关系审批不通过。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/s2YpjtmLS9KJNDepRE2j6A/zh-cn_image_0000002834466085.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=407E7E5D70672C275D9DD3545D2DDE293063A6193621D382A3C072703DCBFFE0)
5. 提交申请后，华为工作人员完成审核需要1-3个工作日，请耐心等待。APP ID映射关系生效后如需重新配置，请先提交映射关系的删除申请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/onUJ82YBRq60HYEAFchs3w/zh-cn_image_0000002806146334.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E21BFC6FDBBC4AD4636F7F8293D9F8FB5530175CF7882A37A9685A6444ACFDC)

   配置/删除APP ID映射关系的审核结果将通过互动中心或邮件进行通知。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/N-cfysEjT727kErKs0z9BQ/zh-cn_image_0000002834386093.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=F37C5FAB6C57D68D11FFC25D17D2497505A23C56A6DEB5FC8C4F85A13B259AA4)

