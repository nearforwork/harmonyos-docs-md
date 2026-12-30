# 在玩服务管理

游戏中心【在玩】专区展示玩家已安装游戏的资讯、攻略、游戏资产、用户数据和小工具等信息。华为游戏中心向您开放自主管理在玩服务页面能力，您可以轻松更新相关内容，让玩家更好地了解和体验您的游戏。

## 展示效果

|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/1yg21E9VTJW4xBe8SHEQBw/zh-cn_image_0000002699632384.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5780EAB3A2B08189740BF09C1230547A655C0657AE3F6EEB16DFAB69209D34E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/HFk1iRJHTUOw6VFU2mx-Lw/zh-cn_image_0000002729271657.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BB82E8E6099DB5A11B690788B2BDFF89423A0BCDFD0E39BE917DCC7A9123B0D)|

## 前提条件

* 您已成功[创建游戏](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)，支持设备为"手机"。
* 使用[内容场景管理](#section66591944194716)功能需已[开通圈子](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-circle-operation-0000002629889478)。

## 在玩页面搭建流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/JRsIfRatRF2EXklFd7TphQ/zh-cn_image_0000002729391617.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CD33765CF6007ECA0B9956BC4514198031457CB290EC18F8BEEA49BC3FDA8CC)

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
2. 点击右上角"发布"，进入内容编辑页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/chKJasm5Twqd37dubOzrkw/zh-cn_image_0000002739735972.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D961DE04565EBF280A65418081319D75E8D8BA0A9C6BAFD853EAC993ECE620A)

3. 在内容编辑界面进行内容创作。
   * 发文章 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/RI8-0o-sQtSBoZJDWz8dSw/zh-cn_image_0000002697101262.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D9D891B0CA742CA12B7F77FA09BDDA1FB4EF352736FF9CA8C88D438D86A8595)

     |参数|说明|
     |:----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     |标题|1~60个字符。 > 说明 > Harmony 4.0及以下版本游戏中心客户端暂不支持展示以下功能：标题式样、背景色、引言、文字对齐和视频。|
     |正文|使用编辑器进行内容主体撰写。最多10000个字符。右侧可预览查看内容展示效果。支持如下功能组件： * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/UZLzfmtPQIieiBwL_F50IQ/zh-cn_image_0000002726860597.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2D10082FC9E30CDE7E408C1E5672589CE80772FDCE4FE96EF081C829CFDE125) 游戏组件：支持通过AppId搜索游戏插入正文。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/yINw-MG9SLWa8NWph7Tx3A/zh-cn_image_0000002697261158.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=61869D0D1129335837E37B0C6DB6F9074C4839148815D6B033AF5585C6F37886) 插入活动：支持通过活动ID在正文中插入活动。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/vh5KoHNCQOm3Bnj5slp6yQ/zh-cn_image_0000002726980557.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=853E16E99B7376CE5E189E7BFEEF0F524F7DDFB9544BF7261438BB6C1E970C44) 插入投票：支持添加文字类型、图片类型或帖子类型投票。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/9dzkz56lRr6MhHwbicJ3nQ/zh-cn_image_0000002697101268.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=29C8963378CF26CC3772E1435D750D87468FDA48C9B1AAE96C4E059A32CD3405) 插入话题：支持搜索已有话题或新建话题插入正文。 * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/eeMdVMKdTVyc_ThwWvNCUw/zh-cn_image_0000002726860601.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B623926BC7B730746FE7BDDC89978FB60958D97D72D744C103D655AAE596FE5) 导入：支持选择docx类型文档导入内容到正文中。 > 说明 > 正文中插入图片不超过三十张。单张图片不超过10M。|
     |封面图片|只能上传1张图片，要求如下： * 尺寸大小不能低于160*160px。 * 单张图片的大小不超过10MB。 * 格式支持jpg、bmp、png、webp。|
     |相关文章|选择相关文章，最多添加10个。|
     |发布至论坛|选择需要发布的论坛。 > 说明 > 内容一旦发布或保存草稿，论坛版块信息不可更新。|
     |发布时间|可选"立即发布"或"定时发布（仅支持指定2h-7天内）"。|
     |-|勾选是否包含AI生产内容。|

   * 发视频 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/rKpx8r0ESvyugODXedzQyA/zh-cn_image_0000002697261164.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C7C180C325D043E892CAB64C48B6411F146BB8B53598C2079D921C3DC33E969)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/xiGyKkRHSEORUr8yocNlDA/zh-cn_image_0000002726980563.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A5534A989D860A27587888B76A67C0432C9984BE26876B3FBF95D987F0EAF14)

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
2. 页面展示已创建的内容列表，可切换页签查看动态内容、文章内容和视频内容。点击操作列的"编辑"和"删除"可对内容进行二次编辑或删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/pCAlSnyVQ4uOgaK028kkKw/zh-cn_image_0000002769339599.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=94CB854A6F92A5C814DD84762FC9F7522992A438BF20507E21B5CC77DD753A1B)

## 内容场景管理

内容场景管理支持配置场景和对应的子内容，提升在玩服务页面的内容深度。在页面搭建时选择组件进行场景ID关联，可自动获取并展示该场景下配置的子内容。

### 新建内容场景

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/BboqnvmFS6O7OMc3x___Sw/zh-cn_image_0000002767549487.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=63C4D769B1C9DD878D97811003741F46225D18F38F2D92610ADE2097A29551D2)，在筛选列表中选择需要新建内容场景的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 内容场景管理"，点击"创建内容场景"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/2DpwVjaNTEmi6MmFWpsKOA/zh-cn_image_0000002762402780.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=88762D88DCC292473E93402AE325706FBFCCD1B26FD49A718EF600FD238EBE14)

3. 在" 创建内容场景"弹窗中填写"场景名称"，点击"确定"完成创建。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/34HzU9cuTG6kXVfbkLcENg/zh-cn_image_0000002699632394.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CD4601D5F946158C3C19E2A79643844C218F77D058A74D17E5C8E546D701163)

### 编辑子内容

创建好内容场景后，您可在该内容场景下添加、删除子内容。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/GUL9YRpKSKqJMlWzJdp_TA/zh-cn_image_0000002738191530.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8C2B42BAA6ECF4A241334E0C0343932C7910D494787733C6B91C60439D683C9)，在筛选列表中选择需要编辑子内容的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 内容场景管理"，在内容场景列表"操作"列点击"编辑子内容"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/9CpN2GclSD6FUP8A_uhh2A/zh-cn_image_0000002791804181.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AEB0C11ACA5861306626288A438E1CE218D33F172D92C3E1FD5181E439C896A)

3. 在"编辑子内容"页面可通过"查询添加"和"导入"两种方式添加子内容。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/YfvJxn_PQHGULSSHbPltFw/zh-cn_image_0000002733785464.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=329ED1D39C75883BC16F35EE271146E593EBF2B9896C393DD632574F6EE6D40B)

   * 查询添加 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/lVNV6iUvR7K3_NLgH-OW-w/zh-cn_image_0000002763185149.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A4770739C64F4CDB7A585C738D023247D760F0503EE5A2F8F8786C4CA49A97C)

     支持通过内容发布时间、内容ID等条件查询子内容，点击列表"操作"列"添加"添加单条子内容或勾选多条后点击"批量添加"。


   * 导入 在页面下载Excel模板，按要求填写内容。点击"导入"上传已填写模板文件，完成批量导入。

## 页面样式管理

页面样式管理是在玩服务的基础配置，通过上传素材、拖选组件，来搭建整体页面框架。

### 新建在玩页面

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/IldMkgHiSZugRs1SBesNzA/zh-cn_image_0000002725034992.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=76F906430D48045F754C902D9AAF5E5AF96AB4ACD9231D75CC4BC35FE2E34089)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 页面样式管理"，点击"创建在玩服务页面"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/lJ4UpT2sTn2ozNJ86Vr02Q/zh-cn_image_0000002762566480.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FAA8CCADCD134C6C7636AFC6B57ADBA0AB1A9CC88D45F180B3025C28E26C8DE)

3. 在"页面样式管理"详情页按照提示填写信息，完成后点击"提交审核"或者"保存草稿"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/XDjt43_TQ5WEKwUHImRbnA/zh-cn_image_0000002763185183.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=70A09A5C267EB63EDAB967217D5558A2A091204A02CB45EEA60F1E9CEE0BC656)

   |参数||说明|
   |:-|-|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |头图素材||头图素材要求如下： * 格式：JPG、JPEG、PNG * 尺寸：宽高比16:9，建议1280*720px * 大小：200KB以内 * 图片需要做蒙层处理，蒙层占卡片1/2高，与卡片底对齐，由上至下100%不透明至0%不透明，示例及蒙层处理方式见下文 * 最多可上传1张图片 > 说明 > 该素材可能会被其他资源位关联使用。|
   |在玩服务内容区域||点击"前往创建"进入魔方创意页面。 > 说明 > 前往编辑并保存编辑页后，需要返回到当前页完成提交，否则修改不生效。具体魔方创意操作请参见[在玩服务魔方创意](https://developer.huawei.com/consumer/cn/doc/app/agc-help-creatives-ideas-playing-0000002358873580#ZH-CN_TOPIC_0000002764134838)。|

   头图示例：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/oeHicWDoREy9dkWd0y14QA/zh-cn_image_0000002729391623.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF6F2043A39DC819D09FBF4DBC3CE627A8D0F5784BBC49CB564B32908C0DDB04)

   头图蒙层如何处理？
   1. 取头图主色为C1(H1,S1,B1)
   2. 根据C1的色相(H1)，来判断使用的颜色C ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/XL8DeOVwRV6PpYjn-C0DUA/zh-cn_image_0000002699792292.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF8C3606AE6D758465A9FC61D4736E3565155AA5C36DBAE365268606030FF09F)

   3. 根据颜色C做渐变蒙层
4. 提交审核后，华为工作人员审核预计需要2~5个工作日，请耐心等待。审核结果可在列表查看，如果审核通过，页面将会直接在客户端展示上线。审核中如需修改内容可点击"撤回"后再重新编辑。

### 编辑在玩页面

您可对不处于审核状态的已创建在玩页面进行编辑，更新已填写内容。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/xl773v7LRoeyQs3naMJ7Hg/zh-cn_image_0000002725046064.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=528679C861FE007E08F54761C260904279E10FE6852459101A3774E01EA09D20)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 页面样式管理"，在页面列表"操作"列点击"编辑"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/sevyNrYeRHWzQUvU4Y97YA/zh-cn_image_0000002762569674.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A3F69019AC417DCCC6DC31459B8555DE10F14496B0B9FAF7CA1AA3AFF3128C2)

### 页面状态

* 草稿 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/iGMLrW8JRCe2tZntJoOwuA/zh-cn_image_0000002729271671.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEA250DCD9071648E7912C2815329737AC748B62496C8598A6EDBA5D9057A361)

  创建页面编辑后点击"保存草稿"，页面为"草稿"状态，可再次进行编辑。
* 审核中 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Yr99P6YoS-6KaGfc_KLqQA/zh-cn_image_0000002729391625.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D700E5582C9892EA9F657BE08B2CB9E907D79A0E60178F22E93A3F34DE53913E)

  页面"提交审核"后为"审核中"状态，如需修改内容可点击"撤回"后再重新编辑。


* 审核通过 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/XDUiP9ZHQPqeEZ69EwD_uA/zh-cn_image_0000002699792294.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FC24353E6C9FF0F70D9067F0C1A01595ABECED67EB46089645D35CEB10F356E)

  审核通过，页面将会直接在客户端展示上线。
* 审核未通过 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/qU8W5uuaRUyCvVbwQdYjww/zh-cn_image_0000002699632400.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8104D7AF797AED207BD671EEA188D467E8DCAE284A32C4A328F95D29C95B99C9)

  若审核未通过，您需重新编辑内容后再提交。
* 更新 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/haF1pC9aREuNN3K4F5S7ZA/zh-cn_image_0000002729271673.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0350A95A9DB3406C23D3DDCAB3A00AFFC41B4F356AC95BA4EA4442C8122A7D7)

  已有审核通过上线的页面情况下可再次新建草稿在玩页面，提交审核通过后替换当前已上线在玩页面。
* 已下线 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/CtlYfSTzQrCK3YLP49PF3Q/zh-cn_image_0000002729391627.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=447282E46E661825B103CE49D4D9FA1D65A9E19F5AF6230DFD56EE6D0AD08B2E)

  已上线的页面如果发现问题，运营会进行下架操作，您可以根据下线意见修改后重新提交。

## 战绩资产接入

战绩资产接入是通过接入玩家的战绩或资产数据，将玩家的战绩、资产在"游戏中心 > 在玩tab"进行展示。

### 配置URL地址

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/k2xm9lb_SjadiyDsclDRig/zh-cn_image_0000002725206000.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B1114C9EA9751A5ECBC133F25DFA0ACA1389D21BC1B2E58779EA9C1DDD782ED)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 战绩资产接入"，选择"url地址配置 > 数据拉取"。在"url地址配置"按照提示填写信息，填写完成后点击"下一步"到测试期。 说明
   >
   > 填写的URL地址要求以https://开头的有效的URL，不可以携带端口号，且不可以包含".."、"@"等特殊字符。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/4y12kI6aTU-fK0mydxuMZA/zh-cn_image_0000002733785652.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF417BDFCBA871D29B0806ACA2370F6DCC5112BDA338C6190842118FFDEA3B3F)

   |参数|说明|
   |:-----------------------------------------------------------------------------------------------------------------------------|:------------------------------------------|
   |[查询游戏概要信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-summary-0000002022225249)|请填写可以查询到玩家在游戏内概要信息的URL地址，主要包括玩家基本信息和战绩信息总览。|
   |[查询战绩筛选标签](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-label-0000001985625670)|请填写可以查询到当前游戏内可用于筛选的战绩标签的URL地址。|
   |[分页查询玩家战绩](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-scores-0000001985465938)|请填写可以分页查询玩家战绩信息的URL地址。|
   |[查询资产概要](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-asset-summary-0000002022105729)（可选）|请填写可以查询到玩家在游戏内资产概要信息的URL地址。|
   |[查询资产明细](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-asset-details-0000002022225253)（可选）|请填写可以查询到玩家在游戏内资产的具体信息的URL地址。|
   |[批量查询玩家基本信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-basic-info-0000002038975322)|请填写可以批量查询玩家在游戏内全部账号基本信息的URL地址。|
   |[批量查询玩家角色信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-role-info-0000002075016173)（可选）|请填写可以批量查询到玩家在游戏内角色信息的URL地址。|

3. 点击"新增账号"，在弹出的提示框内输入用于测试的华为账号的手机号或邮箱，点击"确认"添加测试账号。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/JR0OvdUTQ3SAE-XdbxDKJA/zh-cn_image_0000002764919083.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9186ADC45A3932544B645536CA7899630C5EDDE82791485A666EAC28CCF01CCB)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/APIzhFSiTN-6lxj3MTdSrw/zh-cn_image_0000002764919127.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D73F969E6C04D31BCB80E57877614F5CC9EB43F3659671373EA80767621773A)
4. 点击"提交测试"，提交用于测试的华为账号。点击提交测试账号后，至多等待15分钟，可以在登录测试账号的华为手机上检查您的游戏上线战绩页面后的效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/Btmp8cahS6Kmnxx7aR2uQQ/zh-cn_image_0000002724879556.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BD5498D086C50D3ED1B1B3CBBF7583238FE28369DA1708A9901503B39288777)

5. 在游戏中心客户端验证页面效果没有问题后，在HarmonyOS 开发者中心"战绩资产接入 > url地址配置 > 数据拉取"页面中点击"已验证OK，正式上线"将当前战绩资产页面提交上线。如果出现问题需要进行调整，请点击"返回"回到配置期重新填写URL地址信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/5I1Mks74RE-GXOOzNUoVLA/zh-cn_image_0000002724879586.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=337C1CC413C8EC9D5DFEDA19AA3242C33ED37950AE01D0A7BD4B61A9DE97C9D6)

6. 正式上线后，您可以前往游戏中心客户端"在玩tab > 头部卡片"进行查看。如需重新配置相关地址，请在HarmonyOS 开发者中心"战绩资产接入 > url地址配置 > 数据拉取"页面中点击"一键返回"，返回配置期重新配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/kHLf7d79TSC06jVl6Ti-WQ/zh-cn_image_0000002754439547.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6D7E2549D60CC2242602256E2DE37A13343876EBA11438FFDE0D98001472156)

   > 说明
   >
   > 如果对战绩资产页面接入有疑问，请先咨询华为平台运营人员。

### 上传游戏资源

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/sSJX_v3TQvCEJ4WV8cIj4w/zh-cn_image_0000002754645711.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=0917142456780B64441795CDF387437125DF5D28547D99CF38EAAE05DB80B572)，在筛选弹窗中选择目标应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 战绩资产接入"，选择"游戏资源管理"。点击"上传资源"，在窗口内选择需要上传的资源。 说明
   > * 可批量上传多个文件，上传的资源名称重复时会对已有资源进行更新。
   > * 仅支持上传图片，大小不超过500KB，格式支持JPG、JPEG、BMP、PNG。用于右上角勋章展示的图片需均保持相同的尺寸和1:1的宽高比，否则页面展示可能会失真。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/N7s9UZKaRSqzqmF4dSNrmg/zh-cn_image_0000002733785862.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C344F837CA588B7214972815E3BFA3C70A948B28D954F6C49F3FA5E7253C7B9)
3. 资源上传完成后，您可以在游戏资源管理页面查看资源信息和机审结果，以及对资源进行更换、删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/YgP0tHogQJ6rtO5STbjQew/zh-cn_image_0000002729271677.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C71DD21DC2C872308B1D83063F439D66CECAC902ED362D854863E7BB6B575729)

## 定期维护说明

如果您的在玩页面长期没有更新，我们会进行下线操作。

## 魔方创意

在玩编辑页面点击"前往创建"会打开魔方创意页面，魔方创意指导手册请参见[在玩服务魔方创意](https://developer.huawei.com/consumer/cn/doc/app/agc-help-creatives-ideas-playing-0000002358873580#ZH-CN_TOPIC_0000002764134838)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/hi2HtU6XSrSvd387lK9zCg/zh-cn_image_0000002763185553.png?HW-CC-KV=V1&HW-CC-Date=20261230T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=81CF2036A95306C536F89E7E100C49D7BCB9CF1C8159CA09723CD52DFF5AD543)

