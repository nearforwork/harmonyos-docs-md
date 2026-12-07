# 申请ACL权限和开放能力

> 注意
>
> * 发布小游戏必须申请JSVM权限和存储空间管理服务。
> * 配置的开放能力和ACL权限信息会写入Profile，建议您在申请Profile前完成所需开放能力的配置。如果您在申请Profile后修改了开放能力配置，请重新下载Profile。

## JSVM权限

### 概述

JSVM权限支持小游戏开启系统JSVM的JIT权限，确保WASM格式小游戏的正常运行，并实现JS代码格式的小游戏的高性能运行，提升玩家的游戏体验。

### 申请JSVM权限

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。
2. 在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"HarmonyOS"。在APP ID列表中找到并点击选择您需要申请权限的小游戏。
3. 选择"ACL权限"页签，搜索"ohos.permission.kernel.ALLOW_EXECUTABLE_FORT_MEMORY"并申请该权限，申请方式请参照[申请ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138#section156171230179)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/UkavXOC5SQ2JUztsQoAjpw/zh-cn_image_0000002748610341.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=B84AE99E2BE9F61E600E370A60582D5C5B54DF0DCE3C217562AAF7F0223F9157)
4. 权限申请通过后，请前往"ID、证书和Profile > Profile"页面点击"添加"，申请包含JSVM权限的Profile，申请方式请参考[申请发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/YlbS9TckTg6JUhRL4lMadw/zh-cn_image_0000002718930446.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F9F06AF7ABCFE9319F10D90623FB0A9EC11AC2279C78EBEF903ADD03B1EE583)

## 存储空间管理服务

> 说明
>
> 如果您在[创建小游戏](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-minigame-0000002434138360)时已申请存储空间管理服务，可跳过此章节。

### 概述

存储空间管理服务支持小游戏申请差异化的存储空间大小，帮助游戏存储更多的缓存数据。

### 申请存储空间管理服务

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。
2. 在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"HarmonyOS"。在APP ID列表中找到并点击选择您需要申请权限的小游戏。
3. 选择"开放能力管理"页签，开始为小游戏申请存储空间管理服务。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/4ZPKOmq7RWe3Mgjw59dwxw/zh-cn_image_0000002719090364.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=1270927F5CCB889F452ECCF94CE48012549102464B672CF649E9C0550B24C31A)

4. 搜索"存储空间管理"，点击对应能力后面的"申请"，打开"新建业务申请"窗口。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/VwkaexMfTpm1w8CGuC_Mww/zh-cn_image_0000002748530265.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CC45A962F2FC9A5616F2A12C57EC4167E6D74E06F138EC6A5B91D292CA3CBB0)

5. 在"新建业务申请"窗口填写申请信息，然后点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/YxSAcyrsTCCH3ousqOZ-IQ/zh-cn_image_0000002748610349.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=C874030254C5607A41150CFE69C901A811E862ED1C7FCE5678F40A3295B16442)

   |配置项|必填/选填|说明|
   |:---|:----|:------------------------------------------------|
   |存储空间|必填|请选择所需的存储空间大小。可选择大小为512MB、1GB、1.5GB和2GB，默认选择512MB。|
   |申请原因|必填|申请存储空间管理的原因，请按照模板填写相关信息，字数不超过512个字符。|
   |上传附件|选填|仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。|

   > 说明
   >
   > 大部分游戏当前推荐申请1GB的存储空间。如果您需要申请更大的存储空间，请提供合理的申请原因，运营将会对您提供的申请原因进行严格的审核。
6. 提交申请后打开互动中心页面，可看到申请已提交的消息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/2WkOUsytQmGxYvMK36TjYw/zh-cn_image_0000002718930444.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=F090BFD8CC17BABE73BBE6D849969C61C3DE6539FCE2C55819AC65C1C84A7C42)

   返回"开放能力管理"页面，存储空间管理显示"申请中"，1-3个工作日反馈申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/UQ7A92OrTwWhXgq6GPZV4A/zh-cn_image_0000002748610347.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=31EF58FCC98EBB75FFFBA17D12FBB861E8F299248623FF935EE81C7D802D7DEA)
7. 申请审批通过后，互动中心将会发送通知给您，同时存储空间管理的能力开关会为您自动开启。如需更改存储空间大小，请点击"申请"重新提交申请。 注意
   >
   > 存储空间管理能力不可关闭。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/HY3IpDoWQ9uGlQC3mVxtrg/zh-cn_image_0000002748610339.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E18C7474484CA91AC62C9CA54466F63B7AE26D3BA52809557D4FBDE9E98846D)
8. 能力申请通过后，请前往"ID、证书和Profile > Profile"页面点击"添加"，申请包含存储空间管理能力的Profile，申请方式请参考[申请发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)。

