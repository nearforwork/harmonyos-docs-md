# 在玩服务管理

游戏中心【在玩】专区展示玩家已安装游戏的资讯、攻略、游戏资产、用户数据和小工具等信息。华为游戏中心向您开放自主管理在玩服务页面能力，您可以轻松更新相关内容，让玩家更好地了解和体验您的游戏。

## 展示效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/4-be3u6YQJS_vUMGMff5gA/zh-cn_image_0000002791374358.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2084DD28C06F782ABD52F1FAAF3B895D4107EC97139B146D7DDB78A237EE02DA)

## 前提条件

* 您已成功[创建游戏](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)，支持设备为"手机"。
* 使用[内容场景管理](#section66591944194716)功能需已[开通圈子](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-circle-operation-0000002629889478#section13736124112247)。

## 在玩页面搭建流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/EhL3Wa_gT0OmYIOdCso_8A/zh-cn_image_0000002729391617.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3782FBF79B4D8B5F4789BFED5612AC44B3993B5AC2C986D967789F08E63A39DF)

|步骤|说明|
|:--------------------------------|:--------------------------------|
|[内容创作](#section179510491422)|创建内容作品，用于后续在玩魔方页面搭建时配置使用和场景子内容添加。|
|[场景创建](#section1021293219914)（可选）|创建场景，可用于后续在玩魔方页面搭建时配置使用。|
|[新建在玩页面](#section135935152518)|创建并配置您的在玩页面。|
|[魔方创意页面搭建](#section1184968123215)|使用魔方创意工具搭建在玩页面内容。|

## 战绩资产接入方式

|方法|说明|
|:--------------------------------|:-----------------------|
|[配置URL地址](#section51331312124210)|配置相关URL地址，自动接入玩家战绩或资产数据。|
|[上传游戏资源](#section334820230395)|上传及管理战绩资产相关的游戏资源。|

## 内容创作

您可以在HarmonyOS 开发者中心创建并管理自己游戏相关的内容作品，以用于后续在玩页面的配置。根据主体部分所属类型，内容可分为"图文内容"、"视频内容"与"动态内容"，各自的定义如下：

* 图文内容：主体部分为文章正文，由文本、图片（支持多张）、视频自由组合。
* 视频内容：主体部分为1个视频，正文部分为文本，正文不支持添加视频、图片，支持添加话题与投票。
* 动态内容：主体部分为文章正文，正文部分为文本，正文不支持添加视频、图片，支持添加话题与投票。

### 功能入口

登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击首页上方的搜索按钮，在搜索栏中搜索"内容创作管理"，点击进入"内容创作管理"页面。

### 创建内容

1. 进入"内容创作管理"页面后，点击"内容创作管理 > 内容管理"。
2. 点击右上角"发布"，进入内容编辑页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/mR_AbQoDT7KVOLGgHi2c8A/zh-cn_image_0000002739735972.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEA4EE3EA935C912DEAEB9BAC6E9E581A90416B44A86766330FF5FA40801CE6E)

3. 在内容编辑界面进行内容创作。
   * 发文章 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/7W19GriWRG6j6Ao6IfFmMw/zh-cn_image_0000002697101262.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=578D9DA34F5D7C0BA3D62CF49A5755E02F25527649B3FA065D9F713D48191AE7)

     |参数|说明|
     |:----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     |标题|1~60个字符。 > 说明 > Harmony 4.0及以下版本游戏中心客户端暂不支持展示以下功能：标题式样、背景色、引言、文字对齐和视频。|
     |正文|使用编辑器进行内容主体撰写。最多10000个字符。右侧可预览查看内容展示效果。支持如下功能组件： * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/PPnT1f37RiuO6WVJ8H0Fiw/zh-cn_image_0000002726860597.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=B00CDEBDA985D0652AB18F4303E566F34A113473F32AB1CC42B8367C17FDCF4C) 游戏组件：支持通过AppId搜索游戏插入正文。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/5JHStwi8RPW3L3DFM3EQbw/zh-cn_image_0000002697261158.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B159B2D8A9D99FF3E0AC6FA7EAC0CB1BB596303C784BDF31B7B18D42AD3AC10) 插入活动：支持通过活动ID在正文中插入活动。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/PYtw_MKETTOKDdX9MFlCoQ/zh-cn_image_0000002726980557.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C333448C6AFA377FE8201CD730BF3E9BFF80C40760BCD58E12C10A73B1539BB) 插入投票：支持添加文字类型、图片类型或帖子类型投票。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/sDHI88GwSiit2ZoetDggRQ/zh-cn_image_0000002697101268.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=7845A3F46EA1544611B60A0E2A64B6EF3C825D4DEB705ECBAADE5382DA6C1C52) 插入话题：支持搜索已有话题或新建话题插入正文。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/mE152iN0SmaFv0wPKodIWQ/zh-cn_image_0000002726860601.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FAD91808645774A8664D20D1133FA495C3975082040F0516FAFC354EA9CAAA5) 导入：支持选择docx类型文档导入内容到正文中。 > 说明 > 正文中插入图片不超过三十张。单张图片不超过10M。|
     |封面图片|只能上传1张图片，要求如下： * 尺寸大小不能低于160*160px。 * 单张图片的大小不超过10MB。 * 格式支持jpg、bmp、png、webp。|
     |相关文章|选择相关文章，最多添加10个。|
     |发布至论坛|选择需要发布的论坛。 > 说明 > 内容一旦发布或保存草稿，论坛版块信息不可更新。|
     |发布时间|可选"立即发布"或"定时发布（仅支持指定2h-7天内）"。|
     |-|勾选是否包含AI生产内容。|

   * 发视频 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/xwkVeo8sRlyYAmPmEAh5RQ/zh-cn_image_0000002697261164.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=194537CFC86DC7EEAC8E6CC8B8E8B2F35E3D0F2562E20AE14980613F9C070EFF)

     |参数|说明|
     |:----|:---------------------------------------------------------------------------|
     |标题|1~60个字符。 > 说明 > Harmony 4.0及以下版本游戏中心客户端暂不支持展示以下功能：标题式样、背景色、引言、文字对齐和视频。|
     |视频简介|1~1000个字符。|
     |话题|插入话题。搜索已有话题或新建话题插入视频简介中。|
     |投票|插入投票。支持添加文字类型、图片类型或帖子类型投票。|
     |视频|添加视频，最大支持1GB视频文件，推荐使用mp4、mov格式。|
     |封面图片|只能上传1张图片，要求如下： * 尺寸大小不能低于160*160px。 * 单张图片的大小不超过1MB。 * 格式支持jpg、bmp、png、webp。|
     |相关文章|选择相关文章，最多添加10个。|
     |发布至论坛|选择需要发布的论坛。 > 说明 > 内容一旦发布或保存草稿，论坛版块信息不可更新。|
     |发布时间|可选"立即发布"或"定时发布（仅支持指定2h-7天内）"|
     |-|勾选是否包含AI生产内容。|

   * 发动态

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/6KCZOLe4RkmR3Mo94NHr9Q/zh-cn_image_0000002726980563.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CB54C38BCEA9C2552BE23B9333B477940E51215C7D3379BC3F7532977AEA1E2)

     |参数|说明|
     |:----|:---------------------------------------------------------------------|
     |标题|1~60个字符。 > 说明 > Harmony 4.0及以下版本游戏中心客户端暂不支持展示以下功能：标题式样、背景色、引言、文字对齐和视频。|
     |正文|1~1000个字符。|
     |话题|插入话题。搜索已有话题或新建话题插入动态正文中。|
     |投票|插入投票。支持添加文字类型、图片类型或帖子类型投票。|
     |图片|最多可上传9张图片。|
     |发布至论坛|选择需要发布的论坛。 > 说明 > 内容一旦发布或保存草稿，论坛版块信息不可更新。|
     |-|勾选是否包含AI生产内容。|

4. 点击"保存草稿"将已编辑内容保存，或点击"发表"将内容提交审核。

### 管理内容

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击首页上方的搜索按钮，在搜索栏中搜索"内容管理"，点击进入"内容创作管理 > 内容管理"页面。
2. 页面展示已创建的内容列表，可切换页签查看动态、文章和视频内容。点击操作列的"编辑"和"删除"可对内容进行二次编辑或删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/MUTN2NfESLaoZONBrKeqGw/zh-cn_image_0000002796307894.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DA0D6A055FAE31AE3C04A9A7E991715706C759E881F696609A1906FE139E07C)

## 内容场景管理

内容场景管理支持配置场景和对应的子内容，提升在玩服务页面的内容深度。在页面搭建时选择组件进行场景ID关联，可自动获取并展示该场景下配置的子内容。

### 新建内容场景

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/OotwjqkCRrOggMYk7bMPEQ/zh-cn_image_0000002767549487.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=224C04B086B2A0E476FA148102790F4F207C4CE891288AAFF9F062066F51D14C)，在筛选列表中选择需要新建内容场景的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 内容场景管理"，点击"创建内容场景"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/RNiChwJLTaGH7SfflcaVmQ/zh-cn_image_0000002762402780.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BB0F279354D359783BD153DDF4A8361D79212C591781CAB12F204ED434AD693)

3. 在" 创建内容场景"弹窗中填写"场景名称"，点击"确定"完成创建。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/blE-LXUWT2-aCGcdbJHjug/zh-cn_image_0000002699632394.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F580F6B498AEE2CC394BC3E99D6B24860DD498B928B9BC8F727E219B0607022D)

### 编辑子内容

创建好内容场景后，您可在该内容场景下添加、删除子内容。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/xZydGlQbRFyAjGeK5nMytw/zh-cn_image_0000002738191530.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBBCF2975CF8482CD28248C4E6E29D6F1C087BB575E06286220969B68DA1B880)，在筛选列表中选择需要编辑子内容的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 内容场景管理"，在内容场景列表"操作"列点击"编辑子内容"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/3554QxkATzCCfyW_JNzzuQ/zh-cn_image_0000002791804181.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=12C21A56E54DC2DBD30B08E34D4730979981288C704E06F9F46B21608DC532F0)

3. 在"编辑子内容"页面可通过"查询添加"和"导入"两种方式添加子内容。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/SisvZnHgTXq7BtaAwDvAkA/zh-cn_image_0000002733785464.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7E303F66BD9ACB270A034FFD7B06FFFCAFFE11551A26862271F726FA19DBEC7)

   * 查询添加 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/cQUzE305Rdu42h09HTeDOw/zh-cn_image_0000002763185149.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D46E214F797444967392D3C98F00EFB5368CCD8A82E10364AC58715594FFBCA3)

     支持通过内容发布时间、内容ID等条件查询子内容，点击列表"操作"列"添加"添加单条子内容或勾选多条后点击"批量添加"。


   * 导入 在页面下载Excel模板，按要求填写内容。点击"导入"上传已填写模板文件，完成批量导入。

## 页面样式管理

页面样式管理是在玩服务的基础配置，通过上传素材、拖选组件，来搭建整体页面框架。

### 新建在玩页面

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/Pof2PMBhSlCYdQnvBXebVA/zh-cn_image_0000002725034992.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFBA4817E01E040573D2CFC23C34D02FD7E6C008C5854E3AEF1FD828FFDDF068)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 页面样式管理"，点击"创建在玩服务页面"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/SmX6R1FjT-OMFv6kVbEcCQ/zh-cn_image_0000002762566480.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B971850BDFCA25F060A460D2CEBEE623A3F4DCD3338D1104E2DA9CCA0D77C64)

3. 在"页面样式管理"详情页按照提示填写信息，完成后点击"提交审核"或者"保存草稿"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/WcoKRAn_SqiWHQ4dw_qLng/zh-cn_image_0000002763185183.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACF5EB7D51BADB66B17406DFFBAACDF45D1D400617D1F6FB1B4F3D303BF85376)

   |参数||说明|
   |:-|-|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |头图素材||头图素材要求如下： * 格式：JPG、JPEG、PNG * 尺寸：宽高比16:9，建议1280*720px * 大小：200KB以内 * 图片需要做蒙层处理，蒙层占卡片1/2高，与卡片底对齐，由上至下100%不透明至0%不透明，示例及蒙层处理方式见下文 * 最多可上传1张图片 > 说明 > 该素材可能会被其他资源位关联使用。|
   |在玩服务内容区域||点击"前往创建"进入魔方创意页面。 > 说明 > 前往编辑并保存编辑页后，需要返回到当前页完成提交，否则修改不生效。具体魔方创意操作请参见[在玩服务魔方创意](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-creatives-ideas-0000001429732169)。|

   头图示例：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/wW_EmzaJR-mnOMhsH9C9lg/zh-cn_image_0000002729391623.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=464FE01024994EF065563A65C12B082A56D0D7D7DBEE458AEE571C3F28E220AF)

   头图蒙层如何处理？
   1. 取头图主色为C1(H1,S1,B1)
   2. 根据C1的色相(H1)，来判断使用的颜色C ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/LLQELhv3QbiZ3ouIyK7tLA/zh-cn_image_0000002699792292.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCD7548EF7646936C0D0C20BC3390297BB2962EB68D92A583EA9518F1349C1DF)

   3. 根据颜色C做渐变蒙层
4. 提交审核后，华为工作人员审核预计需要2~5个工作日，请耐心等待。审核结果可在列表查看，如果审核通过，页面将会直接在客户端展示上线。审核中如需修改内容可点击"撤回"后再重新编辑。

### 编辑在玩页面

您可对不处于审核状态的已创建在玩页面进行编辑，更新已填写内容。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/fl3JJlajRaWcVfTN_WBOEw/zh-cn_image_0000002725046064.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EDFFBC4EF2A016691595DC3E1325BF915E392373CAC9A8F1AB304FD455272CE)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 页面样式管理"，在页面列表"操作"列点击"编辑"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/Miucf63bRWiQyLvQVYUxJw/zh-cn_image_0000002762569674.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D95220D968EC530EFFD6DAACFED196B06D50FBB6FC37A2290ED444B6245EB33)

### 页面状态

* 草稿 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/cI_l8Pm0S3O22EXrHogjwQ/zh-cn_image_0000002729271671.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=702787B3133B72B09136ED7B64D18DBA578C22D578848D3BC936A78BEFA67BEB)

  创建页面编辑后点击"保存草稿"，页面为"草稿"状态，可再次进行编辑。
* 审核中 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/QIGjng1DTOSbRK9lcE6oaQ/zh-cn_image_0000002729391625.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=76CB0198793C2269B1BF4A4E7D0B0BCD960FF7463EA18CF10798D390A9200FC4)

  页面"提交审核"后为"审核中"状态，如需修改内容可点击"撤回"后再重新编辑。


* 审核通过 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/mqO5xv5kRIWuhDDt7ePaVw/zh-cn_image_0000002699792294.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1069A787F4C8247730034148A2A6812F92BABD5B58794CB34794856107A25736)

  审核通过，页面将会直接在客户端展示上线。
* 审核未通过 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/GRmwjrc4Sd6dF6y3lDfGBg/zh-cn_image_0000002699632400.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=10479B693E8840C6A91BD3594695B16BE9061A174F54FF9062DCEA92B6348300)

  若审核未通过，您需重新编辑内容后再提交。
* 更新 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/YlcidMwpRC2TT5byoF_l8Q/zh-cn_image_0000002729271673.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A56EE8CF658C2A39D5B4D2F987C34556EB040CE75088B4C032FDF1097A69C6A7)

  已有审核通过上线的页面情况下可再次新建草稿在玩页面，提交审核通过后替换当前已上线在玩页面。
* 已下线 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/_SY7cACpS-ejT4CZpWFWJw/zh-cn_image_0000002729391627.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DF29E0F244F8D1B176E50C926553CD44AD4973366A41C8430102B9FD83148B9)

  已上线的页面如果发现问题，运营会进行下架操作，您可以根据下线意见修改后重新提交。

## 战绩资产接入

战绩资产接入是通过接入玩家的战绩或资产数据，将玩家的战绩、资产在"游戏中心 > 在玩tab"进行展示。

### 配置URL地址

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/Tr6TDQWSQUesnm81IFG9fw/zh-cn_image_0000002725206000.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17F49C76A0D8CE669D481FFD0E1EC46B8BAC26ABF6B7200B2D78DB27C447BFC)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 战绩资产接入"，选择"url地址配置 > 数据拉取"。在"url地址配置"按照提示填写信息，填写完成后点击"下一步"到测试期。 说明
   >
   > 填写的URL地址要求以https://开头的有效的URL，不可以携带端口号，且不可以包含".."、"@"等特殊字符。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/gpsFekawS-OmUkT_oATnFQ/zh-cn_image_0000002733785652.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=B527A525F7FA7DAF508409289589CD4662F3A7CC9A76D42D638537F268EBA52A)

   |参数|说明|
   |:-----------------------------------------------------------------------------------------------------------------------------|:------------------------------------------|
   |[查询游戏概要信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-summary-0000002022225249)|请填写可以查询到玩家在游戏内概要信息的URL地址，主要包括玩家基本信息和战绩信息总览。|
   |[查询战绩筛选标签](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-label-0000001985625670)|请填写可以查询到当前游戏内可用于筛选的战绩标签的URL地址。|
   |[分页查询玩家战绩](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-scores-0000001985465938)|请填写可以分页查询玩家战绩信息的URL地址。|
   |[查询资产概要](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-asset-summary-0000002022105729)（可选）|请填写可以查询到玩家在游戏内资产概要信息的URL地址。|
   |[查询资产明细](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-asset-details-0000002022225253)（可选）|请填写可以查询到玩家在游戏内资产的具体信息的URL地址。|
   |[批量查询玩家基本信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-basic-info-0000002038975322)|请填写可以批量查询玩家在游戏内全部账号基本信息的URL地址。|
   |[批量查询玩家角色信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-role-info-0000002075016173)（可选）|请填写可以批量查询到玩家在游戏内角色信息的URL地址。|

3. 点击"新增账号"，在弹出的提示框内输入用于测试的华为账号的手机号或邮箱，点击"确认"添加测试账号。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/KHQuIqkZTC2unEJKHuDV2Q/zh-cn_image_0000002764919083.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2656A5E9005DBF5C39CFDE52E3B50F95E8C554A19CDB66FDE8A2FC6228BBBBAF)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/FFbWVRrTSAS8NudSxMaBKA/zh-cn_image_0000002764919127.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD9173C706A612F74F9C68D610C6B2F1F1853679C692D73E48F4509464C9C4AF)
4. 点击"提交测试"，提交用于测试的华为账号。点击提交测试账号后，至多等待15分钟，可以在登录测试账号的华为手机上检查您的游戏上线战绩页面后的效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/Vn1S1-oSR0KID7K0Xzoiww/zh-cn_image_0000002724879556.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB25E3F3F42796F25C661ECA59B221C1DD9E1159D43CB50F69F0C89ED0C3BFA2)

5. 在游戏中心客户端验证页面效果没有问题后，在HarmonyOS 开发者中心"战绩资产接入 > url地址配置 > 数据拉取"页面中点击"已验证OK，正式上线"将当前战绩资产页面提交上线。如果出现问题需要进行调整，请点击"返回"回到配置期重新填写URL地址信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/GBdsgmyhSreWAM8S1TIrRw/zh-cn_image_0000002724879586.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=433C4327BFABB17D53410F1DFE746AEA0E3FD8428F2BC1043FF264519FF3A099)

6. 正式上线后，您可以前往游戏中心客户端"在玩tab > 头部卡片"进行查看。如需重新配置相关地址，请在HarmonyOS 开发者中心"战绩资产接入 > url地址配置 > 数据拉取"页面中点击"一键返回"，返回配置期重新配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/YLaf6_GzRTK4wN-jBL3MkQ/zh-cn_image_0000002754439547.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D99579AADF8973CA590539815B9578E817DBD82C5EEBDFE3A4E0FA7E639F19DB)

   > 说明
   >
   > 如果对战绩资产页面接入有疑问，请先咨询华为平台运营人员。

### 上传游戏资源

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/fJWPsB1dTZ-fzItgNUg31w/zh-cn_image_0000002754645711.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=8422C26A8158FFFBDE39211854FFC379BFD91D6970E965BC4C76EC47588B0163)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 战绩资产接入"，选择"游戏资源管理"。点击"上传资源"，在窗口内选择需要上传的资源。 说明
   > * 可批量上传多个文件，上传的资源名称重复时会对已有资源进行更新。
   > * 仅支持上传图片，大小不超过500KB，格式支持JPG、JPEG、BMP、PNG。用于右上角勋章展示的图片需均保持相同的尺寸和1:1的宽高比，否则页面展示可能会失真。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/yIRYBeZWRPS6WPgzfHUf3w/zh-cn_image_0000002733785862.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9186A3E6F5882645B904736DB2BCBFCA998E4EC67FDCDB92F146DAB0851853B)
3. 资源上传完成后，您可以在游戏资源管理页面查看资源信息和机审结果，以及对资源进行更换、删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/X-EpQqz0TtaD9WufPkbXog/zh-cn_image_0000002729271677.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D7917775B22F603D3CDA31DD74D8FB5F6AE7D0A70075704DF438A95F636240E)

## 定期维护说明

如果您的在玩页面长期没有更新，我们会进行下线操作。

## 魔方创意

在玩编辑页面点击"前往创建"会打开魔方创意页面，魔方创意指导手册请参见[在玩服务魔方创意](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-creatives-ideas-0000001429732169)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/THlBO8NMQH690SiV7UKFpQ/zh-cn_image_0000002763185553.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=C60BF643E5CDCF6A45891A4B3D5FE7E76A6A0CE1A21FD650B6312179A56936C4)

