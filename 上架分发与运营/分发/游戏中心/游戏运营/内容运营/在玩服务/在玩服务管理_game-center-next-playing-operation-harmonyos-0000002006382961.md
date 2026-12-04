# 在玩服务管理

游戏中心【在玩】专区展示玩家已安装游戏的资讯、攻略、游戏资产、用户数据和小工具等信息。华为游戏中心向您开放自主管理在玩服务页面能力，您可以轻松更新相关内容，让玩家更好地了解和体验您的游戏。

## 展示效果

|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/I-FPbmYDR1qvXGJQug140Q/zh-cn_image_0000002699632384.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D904FAEBFEF5275CBA135ADA4F04C1C1FC96FBECD2E126E8A6C1187E429E234D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/d5n4zIysQLSO7tQt_bgfZA/zh-cn_image_0000002729271657.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5F5FABC0705F215948297E7AC2054D836A0835097A02881566778304C1D3FE8)|

## 前提条件

* 您已成功[创建游戏](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)，支持设备为"手机"。
* 使用[内容场景管理](#section66591944194716)功能需已[开通圈子](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-circle-operation-0000002629889478#section13736124112247)。

## 在玩页面搭建流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/uTRyw7_fTkmT_PP5BprkOQ/zh-cn_image_0000002729391617.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=01239E5D8702FF85B80D34D7FD6F4F39241B1F24E68AF7286CD43A53A9E48861)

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
2. 点击右上角"发布"，进入内容编辑页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/8jlyzuh7RbKwIsASwZpkFQ/zh-cn_image_0000002739735972.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7E45C24742FEB9E5581313DD9A8B530D00CBF25BD9E015DCF41B8151FA7F5FC)

3. 在内容编辑界面进行内容创作。
   * 发文章 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/_ZYaRmgNQ4SeB48b5Vz1DQ/zh-cn_image_0000002697101262.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=77119060C14ABA056FB7A62E274070C6EA12D5C1B924F5DA1664BC0F74ABF227)

     |参数|说明|
     |:----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     |标题|1~60个字符。 > 说明 > Harmony 4.0及以下版本游戏中心客户端暂不支持展示以下功能：标题式样、背景色、引言、文字对齐和视频。|
     |正文|使用编辑器进行内容主体撰写。最多10000个字符。右侧可预览查看内容展示效果。支持如下功能组件： * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/73miEQHHQrqSwujeLyg52A/zh-cn_image_0000002726860597.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=344EDD36BABDC9A56AD98B50442B03131D650699B5C5AAB12BD7566D878BE17D) 游戏组件：支持通过AppId搜索游戏插入正文。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/NT9XyDNfSdWZVAzHi0gzeQ/zh-cn_image_0000002697261158.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=795BD348DD20BDF608BA6994FBAD2D0CA2D0CD3D0917F9C76FB4EDEE61372C9E) 插入活动：支持通过活动ID在正文中插入活动。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/jyT4kj15R-acvAapR7GxxA/zh-cn_image_0000002726980557.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8225FE915E4926D509DB6CE8CCBA8DE543FFDD15FDB75E3EBA72B3F2A68CB8FF) 插入投票：支持添加文字类型、图片类型或帖子类型投票。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/du5JLezTQG-hCXn96LJ-sw/zh-cn_image_0000002697101268.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B9005F0B3D895003D1C6F0C950992D60788B5C0E868333253407328C73A808E) 插入话题：支持搜索已有话题或新建话题插入正文。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/XIzRryAET_-Vr590kLpGyg/zh-cn_image_0000002726860601.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA5EB3D676DCBFFEE222AE6549CFAB509AC1B2771D441B5E91394AD4515EB716) 导入：支持选择docx类型文档导入内容到正文中。 > 说明 > 正文中插入图片不超过三十张。单张图片不超过10M。|
     |封面图片|只能上传1张图片，要求如下： * 尺寸大小不能低于160*160px。 * 单张图片的大小不超过10MB。 * 格式支持jpg、bmp、png、webp。|
     |相关文章|选择相关文章，最多添加10个。|
     |发布至论坛|选择需要发布的论坛。 > 说明 > 内容一旦发布或保存草稿，论坛版块信息不可更新。|
     |发布时间|可选"立即发布"或"定时发布（仅支持指定2h-7天内）"。|
     |-|勾选是否包含AI生产内容。|

   * 发视频 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/LmXpSZSHTB-fNtbzdlY8Eg/zh-cn_image_0000002697261164.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=874D833A3B3C45AC85D0BB6C5EF57A7715B749012297146328E5CEBA686D65FC)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/9EmV95DuTq-MXhBXjd2niw/zh-cn_image_0000002726980563.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7526146D2E4D7A3B95918B66A4C050CDE836DB3853D5B45CB6C674FC3ACB1801)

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

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击首页上方的搜索按钮，在搜索栏中搜索"内容创作管理"，点击进入"内容创作管理 > 内容管理"页面。
2. 页面展示已创建的内容列表，可切换页签查看动态内容、文章内容和视频内容。点击操作列的"编辑"和"删除"可对内容进行二次编辑或删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/E5XF7Wp3QE29_Xo2AhuQ1g/zh-cn_image_0000002769339599.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E3A12E72445C5281DD8EBA51BFC6EAF8C75A1848AAB8271EDB9B3AFFF26F0ED)

## 内容场景管理

内容场景管理支持配置场景和对应的子内容，提升在玩服务页面的内容深度。在页面搭建时选择组件进行场景ID关联，可自动获取并展示该场景下配置的子内容。

### 新建内容场景

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/kotwXiPsSn-OD3qotevuew/zh-cn_image_0000002767549487.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=F876E91C099DACD607F711A56AC3A123428F17A7AA9D52B57192A736FA861292)，在筛选列表中选择需要新建内容场景的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 内容场景管理"，点击"创建内容场景"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/NPNFHCbKQlezy4wOGdvvqw/zh-cn_image_0000002762402780.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4301381C4C97F1AFB2A43952DB52BCC3DB5071D680A19D36E2E575A376B37D8F)

3. 在" 创建内容场景"弹窗中填写"场景名称"，点击"确定"完成创建。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/YJb4hvArSAy04KPMYm8F_A/zh-cn_image_0000002699632394.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FB41FC6D48B62A14C57B99AE833C40F3E6936A0AE9B6E2C489C955BC89C7744)

### 编辑子内容

创建好内容场景后，您可在该内容场景下添加、删除子内容。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/MTApYJsMQSqWGNrIxFsQ-w/zh-cn_image_0000002738191530.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D6A25FA91E70DCED7B14A3B36F5B49D729EEF80EAF826D9C8B0A03767AC307A)，在筛选列表中选择需要编辑子内容的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 内容场景管理"，在内容场景列表"操作"列点击"编辑子内容"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/AvmHxrP0QP-AS4LpToun0A/zh-cn_image_0000002791804181.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=416C6D360BEE7229588E722595984013FB46A3FE1FFFFB1E0FEEE95EAE3848A4)

3. 在"编辑子内容"页面可通过"查询添加"和"导入"两种方式添加子内容。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/ieqFsY9xQ5KNOT0b0IRBag/zh-cn_image_0000002733785464.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCC336081EEAC915E85C717D1843DA6927E5BC694DB4FEA7B9EA9D16352D27A3)

   * 查询添加 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/X3d6FC38Snyg6PzxDtnI1Q/zh-cn_image_0000002763185149.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=137CB829AC9682D2E41EA4C24087BCFBFC0D4B21F66A4183561D85AD47301D24)

     支持通过内容发布时间、内容ID等条件查询子内容，点击列表"操作"列"添加"添加单条子内容或勾选多条后点击"批量添加"。


   * 导入 在页面下载Excel模板，按要求填写内容。点击"导入"上传已填写模板文件，完成批量导入。

## 页面样式管理

页面样式管理是在玩服务的基础配置，通过上传素材、拖选组件，来搭建整体页面框架。

### 新建在玩页面

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/kTjjFj6uQUKKoiw3IOwuTg/zh-cn_image_0000002725034992.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE4846A766AADC5CEB4471D851F4405BEADB6B87734FECE7F5D46848B7EE5063)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 页面样式管理"，点击"创建在玩服务页面"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/Ueyx31EcSnaCYyzOgdDUxA/zh-cn_image_0000002762566480.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=94C73F156656AC91DBF2E1C4121B6F9AF1AD878324648D56DA54B82F359C4203)

3. 在"页面样式管理"详情页按照提示填写信息，完成后点击"提交审核"或者"保存草稿"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/FzR6ful5SPyT11SbcVUwKg/zh-cn_image_0000002763185183.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=73A2BFEF6163AA10165C0A9E5F59436061129724FB0AED441413971CA68006AE)

   |参数||说明|
   |:-|-|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |头图素材||头图素材要求如下： * 格式：JPG、JPEG、PNG * 尺寸：宽高比16:9，建议1280*720px * 大小：200KB以内 * 图片需要做蒙层处理，蒙层占卡片1/2高，与卡片底对齐，由上至下100%不透明至0%不透明，示例及蒙层处理方式见下文 * 最多可上传1张图片 > 说明 > 该素材可能会被其他资源位关联使用。|
   |在玩服务内容区域||点击"前往创建"进入魔方创意页面。 > 说明 > 前往编辑并保存编辑页后，需要返回到当前页完成提交，否则修改不生效。具体魔方创意操作请参见[在玩服务魔方创意](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-creatives-ideas-0000001429732169)。|

   头图示例：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/rqadulXeTLef2jDMQakkrw/zh-cn_image_0000002729391623.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=98D14ABEAE83AC93DFEF028A1CCE03D84F136462A4217424A2FC3336E307834F)

   头图蒙层如何处理？
   1. 取头图主色为C1(H1,S1,B1)
   2. 根据C1的色相(H1)，来判断使用的颜色C ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/wdPvJbdHQ9a98TL8YUjbtw/zh-cn_image_0000002699792292.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CB81E937B01A9938A5C783FAA1FDCACFA33523A4A48535F37C6927A4E857568)

   3. 根据颜色C做渐变蒙层
4. 提交审核后，华为工作人员审核预计需要2~5个工作日，请耐心等待。审核结果可在列表查看，如果审核通过，页面将会直接在客户端展示上线。审核中如需修改内容可点击"撤回"后再重新编辑。

### 编辑在玩页面

您可对不处于审核状态的已创建在玩页面进行编辑，更新已填写内容。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/hpOkKL7jTHG-mUosVqQvKg/zh-cn_image_0000002725046064.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B451D87F4BE35D344080C074FF72CD3CD096DC38F2EB87FD7DF24608C5B0F6AC)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 页面样式管理"，在页面列表"操作"列点击"编辑"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/WmaURneWTPulj9S-qM3yMg/zh-cn_image_0000002762569674.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DC764F7F6011263001A6552DCB53134BFFC611D7F8863FC82A6EB6156CF23CC)

### 页面状态

* 草稿 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/YWSPmTSPQEK7FE10DGwgYA/zh-cn_image_0000002729271671.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B60EC5CA1F963D6D499DB5809050D95CF0648FA1D498E0BA5537503E5251F81)

  创建页面编辑后点击"保存草稿"，页面为"草稿"状态，可再次进行编辑。
* 审核中 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/tZSmS7-lTqublGh5B0CwsQ/zh-cn_image_0000002729391625.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAC96477AF3925AE92F0F81E96E566C7CBFD740A02642ABC5E80AB0B0F297592)

  页面"提交审核"后为"审核中"状态，如需修改内容可点击"撤回"后再重新编辑。


* 审核通过 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/RGKNpCy3RT-M66C7xtXfcg/zh-cn_image_0000002699792294.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF76E5BD4A0E1A80743AECE22FF1CE0E13E51A6308F548DF4F9308971AD8FE3C)

  审核通过，页面将会直接在客户端展示上线。
* 审核未通过 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/dfXmBcpjSLisdokxEbycrg/zh-cn_image_0000002699632400.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=13AA33D442F0495685AA923D74BAC2579C9EB98B84061776D80F5B0475997439)

  若审核未通过，您需重新编辑内容后再提交。
* 更新 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/4HcQ-GgFSpivdt2l0ad2DQ/zh-cn_image_0000002729271673.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3228257A93368F9B52698973B9ACD8E93FC45B4055C9855BF7EC0D1FFE9F88EF)

  已有审核通过上线的页面情况下可再次新建草稿在玩页面，提交审核通过后替换当前已上线在玩页面。
* 已下线 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/i_NNNbUrT0WeIY1oCYvyjA/zh-cn_image_0000002729391627.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4C12365E3E1D0CB4E06173A6F82DA594CA3300EC0C8D642A2D5306581ACFEF3)

  已上线的页面如果发现问题，运营会进行下架操作，您可以根据下线意见修改后重新提交。

## 战绩资产接入

战绩资产接入是通过接入玩家的战绩或资产数据，将玩家的战绩、资产在"游戏中心 > 在玩tab"进行展示。

### 配置URL地址

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/gjAPr6--Qd-_ovEao7uqng/zh-cn_image_0000002725206000.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=83156357B3A622AD2369A976B29BE10CDA5934BA6E3F6D7CA6322BC52CF8F259)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 战绩资产接入"，选择"url地址配置 > 数据拉取"。在"url地址配置"按照提示填写信息，填写完成后点击"下一步"到测试期。 说明
   >
   > 填写的URL地址要求以https://开头的有效的URL，不可以携带端口号，且不可以包含".."、"@"等特殊字符。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/znTkKulZSLWVbQX_dmRd8w/zh-cn_image_0000002733785652.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A41DA98743BFB5BAA9576425D026801701A3914030978B52E5D7E151BEFD544)

   |参数|说明|
   |:-----------------------------------------------------------------------------------------------------------------------------|:------------------------------------------|
   |[查询游戏概要信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-summary-0000002022225249)|请填写可以查询到玩家在游戏内概要信息的URL地址，主要包括玩家基本信息和战绩信息总览。|
   |[查询战绩筛选标签](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-label-0000001985625670)|请填写可以查询到当前游戏内可用于筛选的战绩标签的URL地址。|
   |[分页查询玩家战绩](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-scores-0000001985465938)|请填写可以分页查询玩家战绩信息的URL地址。|
   |[查询资产概要](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-asset-summary-0000002022105729)（可选）|请填写可以查询到玩家在游戏内资产概要信息的URL地址。|
   |[查询资产明细](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-asset-details-0000002022225253)（可选）|请填写可以查询到玩家在游戏内资产的具体信息的URL地址。|
   |[批量查询玩家基本信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-basic-info-0000002038975322)|请填写可以批量查询玩家在游戏内全部账号基本信息的URL地址。|
   |[批量查询玩家角色信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-role-info-0000002075016173)（可选）|请填写可以批量查询到玩家在游戏内角色信息的URL地址。|

3. 点击"新增账号"，在弹出的提示框内输入用于测试的华为账号的手机号或邮箱，点击"确认"添加测试账号。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/mf3CGeD_Sa2p_ibLJxxbXg/zh-cn_image_0000002764919083.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5BD694D2342AE0344E7896FBBB4553241E15E7AB3C4C04D76F09F405D784F3D)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/VlS3mFSfRBW9kTe31wcihw/zh-cn_image_0000002764919127.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=37D53CEBC716DF95D5A0B73CE392636B7A66214347050DF03BE5FC8F2C7D274E)
4. 点击"提交测试"，提交用于测试的华为账号。点击提交测试账号后，至多等待15分钟，可以在登录测试账号的华为手机上检查您的游戏上线战绩页面后的效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/Stsr7qUvRXC8o8waLxBJwQ/zh-cn_image_0000002724879556.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=201E2E388A9C57FE609639C767DED2D4C16CC12BA3B1CAF811518662C67216FB)

5. 在游戏中心客户端验证页面效果没有问题后，在HarmonyOS 开发者中心"战绩资产接入 > url地址配置 > 数据拉取"页面中点击"已验证OK，正式上线"将当前战绩资产页面提交上线。如果出现问题需要进行调整，请点击"返回"回到配置期重新填写URL地址信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/7RBHJCCdQmuLoWhB9tM65w/zh-cn_image_0000002724879586.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D5DAD84FBEC9D36BAAA78693D17E28168303BD61E3A82258927254E645DEDC3)

6. 正式上线后，您可以前往游戏中心客户端"在玩tab > 头部卡片"进行查看。如需重新配置相关地址，请在HarmonyOS 开发者中心"战绩资产接入 > url地址配置 > 数据拉取"页面中点击"一键返回"，返回配置期重新配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/kf6d6HP2Sdyh3wm2vz7upg/zh-cn_image_0000002754439547.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=255ABBB040F3B62C021B8C854F0D31E05F4671A4C969B5FFB96E873C2FE5C75F)

   > 说明
   >
   > 如果对战绩资产页面接入有疑问，请先咨询华为平台运营人员。

### 上传游戏资源

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/16dW39upTymXMyaRsvisXw/zh-cn_image_0000002754645711.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A11AF2B4FF0342892681EC06556043A80393EC629A6171E7367959084801A8F)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 战绩资产接入"，选择"游戏资源管理"。点击"上传资源"，在窗口内选择需要上传的资源。 说明
   > * 可批量上传多个文件，上传的资源名称重复时会对已有资源进行更新。
   > * 仅支持上传图片，大小不超过500KB，格式支持JPG、JPEG、BMP、PNG。用于右上角勋章展示的图片需均保持相同的尺寸和1:1的宽高比，否则页面展示可能会失真。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/korND0JMTOGfUpkkP-LDJQ/zh-cn_image_0000002733785862.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AD286A0910CD1DE78CB25BE46BCADAD59AEA2242D9506C3C8B0B771736A9EE8)
3. 资源上传完成后，您可以在游戏资源管理页面查看资源信息和机审结果，以及对资源进行更换、删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/MqV5J_pnQTClIMth8gK4GQ/zh-cn_image_0000002729271677.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=405E6FAC4B1AD72206464AB7A53DCE6A0F66F4142E5BC5DE14B035EDDDEC5D76)

## 定期维护说明

如果您的在玩页面长期没有更新，我们会进行下线操作。

## 魔方创意

在玩编辑页面点击"前往创建"会打开魔方创意页面，魔方创意指导手册请参见[在玩服务魔方创意](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-creatives-ideas-0000001429732169)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/JC6RErZARkS3GlboVEkTeQ/zh-cn_image_0000002763185553.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA0B2C82154E6AECF0AC5F242EC0A31255EF86673BFCEF7ED6A8136BFD398593)

