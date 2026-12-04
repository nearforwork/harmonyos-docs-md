# 攻略站

游戏中心攻略站可以为玩家提供一个系统化、可视化的游戏攻略宝典，帮助玩家更高效便捷的查看各类型攻略，赋予玩家更完整的游戏体验。开发者可以通过魔方创意自行搭建具体内容。

## 展示场景

|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
|详情页------攻略|圈子------攻略站|  |
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/U2NGmfmCSWKUiPSjd8jI7w/zh-cn_image_0000002630405756.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E9B0DDEEED545220D2B723B3412C3802BD2FB0DFD49B2234E19FD0E84836B46 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/w_A8DgfeS7KhbCeX3fyJrg/zh-cn_image_0000002660645009.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=657826607045E1B2FCED588738D4ED9DB6E2CF27D2AE02441EA5C4D2CCACE266 "点击放大")|  |

## 前提条件

* 您已成功[创建游戏](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)，支持设备为"手机"。
* 使用[内容场景管理](#section66591944194716)功能需已[开通圈子](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-circle-operation-0000002629889478#section13736124112247)。

## 在玩页面搭建流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/RX_OZ3g8S2qRUWZ5s2V11Q/zh-cn_image_0000002630245848.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC5E4CC30C983637B08B9D71BD81242BA6E1D07B0E0960B68B26D9660D388519)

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

您可以在HarmonyOS 开发者中心创建并管理自己游戏相关的内容作品，以用于后续在玩页面的配置。具体操作请参见[内容创作管理](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-column-operation-app-0000002660168719)。

## 内容场景管理

内容场景管理支持配置场景和对应的子内容，提升在玩服务页面的内容深度。在页面搭建时选择组件进行场景ID关联，可自动获取并展示该场景下配置的子内容。

### 新建内容场景

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/anz4KFs7TleHzqm1CZBa9w/zh-cn_image_0000002738027504.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D987697CB0EB600FF09C5CA508B3BDECFF372CA42EB19E57F06950496EAF0B4D)，在筛选列表中选择应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 内容场景管理"，点击"创建内容场景"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/rw1EQX70Qa2YQEP3b5KEmg/zh-cn_image_0000002767707085.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3845A47BEC5F98F1C9B1A37556B1E95700254662FEA5C4B4E43F69529E59100)

3. 在" 创建内容场景"弹窗中填写"场景名称"，点击"确定"完成创建。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/ZHTPih5VRQuetFztQ9YkYQ/zh-cn_image_0000002630405758.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FA8CA42A0B6218D65DDE69C65056375B6C9E4467730136DC7826F862B865AA2)

### 编辑子内容

创建好内容场景后，您可在该内容场景下添加、删除子内容。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/h-DqSQ7CRK6v7RHBRhqOfw/zh-cn_image_0000002767547125.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=41A65AB9EA6D56605AB71ED8B95EE0919E74FE17C74ABB53C9BBEA91A5148D15)，在筛选列表中选择需要编辑子内容的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 内容场景管理"，在内容场景列表"操作"列点击"编辑子内容"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/1vb-8FvDT8KOSsHtooMPjA/zh-cn_image_0000002660645011.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=25728FB1B73D5B9F6580FDCD024817BD04B0D86E8DE832184F3957CEC9812E2A)

3. 在"编辑子内容"页面可通过"查询添加"和"导入"两种方式添加子内容。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/8JI_Ys5YRuGl6PFFGC11gg/zh-cn_image_0000002630245850.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE2E3C0412D747E031E88648629FEC7A2745E6FE7B2E5F1A92BEBC54B2C63A2C)

   * 查询添加 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/cNGcM2-pQGS5ys_tLtiqCQ/zh-cn_image_0000002660525083.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4354990C1A014F5F4381624C681D9E3281B9D4FFB7D98847A48F2B28E8FE7DD)

     支持通过内容发布时间、内容ID等条件查询子内容，点击列表"操作"列"添加"添加单条子内容或勾选多条后点击"批量添加"。


   * 导入 在页面下载Excel模板，按要求填写内容。点击"导入"上传已填写模板文件，完成批量导入。

## 页面样式管理

页面样式管理是在玩服务的基础配置，通过上传素材、拖选组件，来搭建整体页面框架。

### 新建在玩页面

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/BPiICWdEQqKtAeUQeoV3Jg/zh-cn_image_0000002738187856.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCC2B0B9D6C84A2A6826CD45BD0114B8865B0A9344C40DBD68F7716416E67A9F)，在筛选列表中选择需要新建在玩页面的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 页面样式管理"，点击"创建在玩服务页面"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/iHN2jbK9R7qCVOL11ID4dQ/zh-cn_image_0000002767547435.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E5899A2B08EA6884DE46647C90F3DE39C0EB9A393A2C0AFBE475827509B5251)

3. 在"页面样式管理"详情页按照提示填写信息，完成后点击"提交审核"或者"保存草稿"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/hcNDooHJTmWNVNG94eJOlw/zh-cn_image_0000002660645013.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9863539A8C68A428B06231420B2BCF15DC04E182FF41E160365B20C29D5FAF09)

   |参数||说明|
   |:-|-|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |头图素材||头图素材要求如下： * 格式：JPG、JPEG、PNG * 尺寸：宽高比16:9，建议1280*720px * 大小：200KB以内 * 图片需要做蒙层处理，蒙版占卡片1/2高，与卡片底对齐，由上至下100%不透明至0%不透明，示例及蒙层处理方式见下文 * 最多可上传1张图片 > 说明 > 该素材可能会被其他资源位关联使用。|
   |在玩服务内容区域||点击"前往创建"进入魔方创意页面。 > 说明 > 前往编辑并保存编辑页后，需要返回到当前页完成提交，否则修改不生效。具体魔方创意操作请参见[在玩服务魔方创意](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-creatives-ideas-0000001429732169)。|

   头图示例：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/EqJkBwSSShmVZXbMO6k_nw/zh-cn_image_0000002630245852.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F4514CE1B6CE9393A81D15DFD9B07CC8212E3927FBE9C6387B8C8A2BE8E5BAE)

   头图蒙层如何处理？
   1. 取头图主色为C1(H1,S1,B1)
   2. 根据C1的色相(H1)，来判断使用的颜色C ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/0JXk_h8NSjuP9DpExtmbSw/zh-cn_image_0000002660525085.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=831EFD220F63B34E85A64223C7B76F92D854F6AD5FE2E81967A335846B456391)

   3. 根据颜色C做渐变蒙层
4. 提交审核后，华为工作人员审核预计需要2~5个工作日，请耐心等待。审核结果可在列表查看，如果审核通过，页面将会直接在客户端展示上线。审核中如需修改内容可点击"撤回"后再重新编辑。

### 编辑在玩页面

您可对不处于审核状态的已创建在玩页面进行编辑，更新已填写内容。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/JBBxN2TeTSWTumAKx6cKpA/zh-cn_image_0000002767547791.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDD79B21D3E79977EB69E3CECD6DE7C8E82FA08D9A354EE083D6D3412A60F298)，在筛选列表中选择需要编辑在玩页面的应用。
2. 选择"推广运营 > 内容运营 > 页面样式管理"，在页面列表"操作"列点击"编辑"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/-rwGyZkLTVKxkdo_Fo7uig/zh-cn_image_0000002738188320.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BBAE000431979494284FA47F502CB27BD02E82F754FDA68FDFCCF4BBF51E474)

### 页面状态

* 草稿 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/RAJhLnqmSE-P8PFbvcjJGQ/zh-cn_image_0000002660645015.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8FC44BBEB6CB84FD225BD394997D6F37E5B7B65BBEFFEB65FF33E49DC67164F)

  创建页面编辑后点击"保存草稿"，页面为"草稿"状态，可再次进行编辑。
* 审核中 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/PZprd9ueSzms4wzrupe88Q/zh-cn_image_0000002630245854.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=210B915FE50FF7EA3F5CB7627FA9384FACB673B9228AD8719B4D6ED1182198CD)

  页面"提交审核"后为"审核中"状态，如需修改内容可点击"撤回"后再重新编辑。


* 审核通过 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/lJ5F3HbdRXaayqCp9f56WA/zh-cn_image_0000002660525087.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E10C8D0F78ADF4A9C90F5A4ECB56D5787E257A6ADEFFC5E7692CE65A1FF62A1D)

  审核通过，页面将会直接在客户端展示上线。
* 审核未通过 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/A5jK9MzAQ-e9KAjH8o0JHQ/zh-cn_image_0000002630405764.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF13270A92B0259E5355CB66D09B56904FFBB6CE965D307CD9DFACB08DF540C8)

  若审核未通过，您需重新编辑内容后再提交。
* 更新 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/0_d85LQETzq-S0fLC2wCPg/zh-cn_image_0000002660645017.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=97C8B3DCCEDD8CD037FF5C4C12229698B284CDD41F64C3A2FEA8EE3E585A67E7)

  已有审核通过上线的页面情况下可再次新建草稿在玩页面，提交审核通过后替换当前已上线在玩页面。
* 已下线 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/PVaYlvTERxC0MqZCtzJYig/zh-cn_image_0000002630245856.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2269AA15905A83CB7B561D5107E644AE544C76A096C407D71DAA89E8F4610BD6)

  已上线的页面如果发现问题，运营会进行下架操作，您可以根据下线意见修改后重新提交。

## 战绩资产接入

战绩资产接入是通过接入玩家的战绩或资产数据，将玩家的战绩、资产在"游戏中心 > 在玩tab"进行展示。

### 配置URL地址

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/UrPzllFySdq1p6NjhtuIKw/zh-cn_image_0000002738188564.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=12450F735D5D872AA9FF4A20599346C360D094BB8469A5F14F6A74BDC131A8BF)，在筛选列表中选择需要配置URL地址的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 战绩资产接入"，选择"url地址配置 > 数据拉取"。在"url地址配置"按照提示填写信息，填写完成后点击"下一步"到测试期。 说明
   >
   > 填写的URL地址要求以https://开头的有效的URL，不可以携带端口号，且不可以包含".."、"@"等特殊字符。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/tsaN7trzSvW23xpbnl2_dA/zh-cn_image_0000002738028892.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F466A9710EE55DF2975863A6F62547AA4324B44A06CFE0E6B0A30E374AC8CE3)

   |参数|说明|
   |:-----------------------------------------------------------------------------------------------------------------------------|:------------------------------------------|
   |[查询游戏概要信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-summary-0000002022225249)|请填写可以查询到玩家在游戏内概要信息的URL地址，主要包括玩家基本信息和战绩信息总览。|
   |[查询战绩筛选标签](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-label-0000001985625670)|请填写可以查询到当前游戏内可用于筛选的战绩标签的URL地址。|
   |[分页查询玩家战绩](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-scores-0000001985465938)|请填写可以分页查询玩家战绩信息的URL地址。|
   |[查询资产概要](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-asset-summary-0000002022105729)（可选）|请填写可以查询到玩家在游戏内资产概要信息的URL地址。|
   |[查询资产明细](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-asset-details-0000002022225253)（可选）|请填写可以查询到玩家在游戏内资产的具体信息的URL地址。|
   |[批量查询玩家基本信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-basic-info-0000002038975322)|请填写可以批量查询玩家在游戏内全部账号基本信息的URL地址。|
   |[批量查询玩家角色信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-role-info-0000002075016173)（可选）|请填写可以批量查询到玩家在游戏内角色信息的URL地址。|

3. 点击"新增账号"，在弹出的提示框内输入用于测试的华为账号的手机号或邮箱，点击"确认"添加测试账号。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/tZKHg9TgQ_GEjV5NIUVgBg/zh-cn_image_0000002767548551.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AA05E7BBA0E7E39A9808A2C511892CE0892CF8BB885D1C56726D0DD0F47575B)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/OS0vDQKSQ5Or0Qp6m40YCQ/zh-cn_image_0000002767708459.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE1718008E42B2206CFF59F40358D60A29CFFC3EA584CBF005645B71746D3C3D)
4. 点击"提交测试"，提交用于测试的华为账号。点击提交测试账号后，至多等待15分钟，可以在登录测试账号的华为手机上检查您的游戏上线战绩页面后的效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/zQR4ZjL-SSKIBSef2D_Vuw/zh-cn_image_0000002660645019.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEC3CD9E063AC40117EB59D5CEFBED9D7D8E5823B5F67B2B784205C8465A5C4A)

5. 在游戏中心客户端验证页面效果没有问题后，在HarmonyOS 开发者中心"战绩资产接入 > url地址配置 > 数据拉取"页面中点击"已验证OK，正式上线"将当前战绩资产页面提交上线。如果出现问题需要进行调整，请点击"返回"回到配置期重新填写URL地址信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/QvgnkHakRw2Hgv0XUiomHQ/zh-cn_image_0000002630245858.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD1D502C50536D5A5C57E5139019C3DA3B12B454882A32AFF1DE9C5A997650D4)

6. 正式上线后，您可以前往游戏中心客户端"在玩tab > 头部卡片"进行查看。如需重新配置相关地址，请在HarmonyOS 开发者中心"战绩资产接入 > url地址配置 > 数据拉取"页面中点击"一键返回"，返回配置期重新配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/Re4snAJkT0qZSaqy-YvAAw/zh-cn_image_0000002660525091.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8037FAB60FF8B60D319434DF2D1645BAC5D51BA1EB2E3EE7A472E76EAD3E338A)

   > 说明
   >
   > 如果对战绩资产页面接入有疑问，请先咨询华为平台运营人员。

### 上传游戏资源

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/vcYpff8qS8au9jvTSnus1g/zh-cn_image_0000002767708801.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=176E1326F4E577D6E9BFEE8A657D96D6857630F6536EC9D9EF508ED89A63187A)，在筛选列表中选择应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 战绩资产接入"，选择"游戏资源管理"。点击"上传资源"，在窗口内选择需要上传的资源。 说明
   > * 可批量上传多个文件，上传的资源名称重复时会对已有资源进行更新。
   > * 仅支持上传图片，大小不超过500KB，格式支持JPG、JPEG、BMP、PNG。用于右上角勋章展示的图片需均保持相同的尺寸和1:1的宽高比，否则页面展示可能会失真。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/oiRZAEA8SW-6aGPF6cNDuQ/zh-cn_image_0000002767708957.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=312AC0DB3BFB5677ECBF0C297AD5EDEAD6120E85CE09275A244839F25ABCF43A)
3. 资源上传完成后，您可以在游戏资源管理页面查看资源信息和机审结果，以及对资源进行更换、删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/pp5bGk2fRnuOCAxXtqIMlw/zh-cn_image_0000002660645021.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8BBD39A0E60C7D9E0E7D7A450201E346540CB48981AC49A34857BCB604D6C69)

## 定期维护说明

如果您的在玩页面长期没有更新，我们会进行下线操作。

## 魔方创意

在玩编辑页面点击"前往创建"会打开魔方创意页面，魔方创意指导手册请参见[在玩服务魔方创意](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-creatives-ideas-0000001429732169)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/xkKFX6B0TcmubU1GjmEZSw/zh-cn_image_0000002630245860.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E84F71AB4CB34DF5FAD7AAFDBE92CA8C615A88427AC1F26F87FF7CA00AD8822F)

