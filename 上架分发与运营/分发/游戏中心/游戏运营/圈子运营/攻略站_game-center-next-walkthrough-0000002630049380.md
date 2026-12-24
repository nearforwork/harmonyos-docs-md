# 攻略站

游戏中心攻略站可以为玩家提供一个系统化、可视化的游戏攻略宝典，帮助玩家更高效便捷的查看各类型攻略，赋予玩家更完整的游戏体验。开发者可以通过魔方创意自行搭建具体内容。

## 展示场景

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/QTS3ggpKT8WORTQAgY2C6w/zh-cn_image_0000002791319872.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D686B72CCE68016D97A65A55047EB452260CF71DC1321781C97D6B837BF5CDAB "单击放大")

## 前提条件

* 您已成功[创建游戏](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)，支持设备为"手机"。
* 使用[内容场景管理](#section66591944194716)功能需已[开通圈子](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-circle-operation-0000002629889478#section13736124112247)。

## 在玩页面搭建流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/y7LMbPaETauxv-QvMQqMlg/zh-cn_image_0000002630245848.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDDAB9AEEE3942BBC4B73EA5C6B994741909329F2C3F9F1B2C89949D51870F2A)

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

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/QanyJ14-ROq82OYn2f4rWg/zh-cn_image_0000002738027504.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC12D420DA42800E724C031C67BDD39171EDE9E4CD275437A70447E923766437)，在筛选列表中选择应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 内容场景管理"，点击"创建内容场景"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/NCedI2eqTL66SDrz0JxkQg/zh-cn_image_0000002767707085.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=25C7D003CA2920786578D48B4B4E1A3F64F898862124F58A78A503EB6861DD7D)

3. 在" 创建内容场景"弹窗中填写"场景名称"，点击"确定"完成创建。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/CVKD9_aeTVGx0AMo26phyg/zh-cn_image_0000002630405758.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=45660E995B5888EDCD50C4F275D859B500AF675CA6CFD8A96690EF90203CCE10)

### 编辑子内容

创建好内容场景后，您可在该内容场景下添加、删除子内容。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/gXToLgguS-Ku0nWsFWPdEA/zh-cn_image_0000002767547125.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=44763FBE224CADAC80FE4262E4C78312F52C14E98DD6AD3E5895E48CF98492B5)，在筛选列表中选择需要编辑子内容的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 内容场景管理"，在内容场景列表"操作"列点击"编辑子内容"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/lpZNULQOTbWalXcfFYShng/zh-cn_image_0000002660645011.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=57239B9D310E11CE463A8EA60D94D6C99FA9CF43478A9FB244F5F2BE79370284)

3. 在"编辑子内容"页面可通过"查询添加"和"导入"两种方式添加子内容。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/Vn_52STwTQaK0XTjzQDIYg/zh-cn_image_0000002630245850.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DF1ADEBA35D1B15DC2C36ADA87A6C057E96AC386102D99093D79018DC6EB3EA)

   * 查询添加 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/ylHEx-mNRXuHXHGgwyximw/zh-cn_image_0000002660525083.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D79EA9F75DA660B19F91DC06112BD78002E7DFF915C5D185D9367E9F051EFD3)

     支持通过内容发布时间、内容ID等条件查询子内容，点击列表"操作"列"添加"添加单条子内容或勾选多条后点击"批量添加"。


   * 导入 在页面下载Excel模板，按要求填写内容。点击"导入"上传已填写模板文件，完成批量导入。

## 页面样式管理

页面样式管理是在玩服务的基础配置，通过上传素材、拖选组件，来搭建整体页面框架。

### 新建在玩页面

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/ntQ3GGN_TqmOrMHZhGvFmg/zh-cn_image_0000002738187856.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A344FD77A7B2540737759F92469956C885B873574080AA291E765073A421865)，在筛选列表中选择需要新建在玩页面的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 页面样式管理"，点击"创建在玩服务页面"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/a8mrdoGlQkCbSFqi5j1bfQ/zh-cn_image_0000002767547435.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6BD2159E39C817349D1248FFF562053ED24704631928DDFFEE9F0E50B8E6C31)

3. 在"页面样式管理"详情页按照提示填写信息，完成后点击"提交审核"或者"保存草稿"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/ehJVFnEbQUqfv4C0WUzasg/zh-cn_image_0000002660645013.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=E99D071E45F08DC20EE98F6609D750134376144D7560697D5E4FDAADC5C8656E)

   |参数||说明|
   |:-|-|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |头图素材||头图素材要求如下： * 格式：JPG、JPEG、PNG * 尺寸：宽高比16:9，建议1280*720px * 大小：200KB以内 * 图片需要做蒙层处理，蒙版占卡片1/2高，与卡片底对齐，由上至下100%不透明至0%不透明，示例及蒙层处理方式见下文 * 最多可上传1张图片 > 说明 > 该素材可能会被其他资源位关联使用。|
   |在玩服务内容区域||点击"前往创建"进入魔方创意页面。 > 说明 > 前往编辑并保存编辑页后，需要返回到当前页完成提交，否则修改不生效。具体魔方创意操作请参见[在玩服务魔方创意](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-creatives-ideas-0000001429732169)。|

   头图示例：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/1CymvtHLTyaRpcasI4vRjg/zh-cn_image_0000002630245852.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF6B92E190809C184C83B3B09F6CF86D106C7DAE29B5D6C37BF2F0FC8F485C3C)

   头图蒙层如何处理？
   1. 取头图主色为C1(H1,S1,B1)
   2. 根据C1的色相(H1)，来判断使用的颜色C ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/TX2kWU3VQo-phAZpjSJoSw/zh-cn_image_0000002660525085.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F00B0794D6054A7EF5A457A52CFBE1C1E9E30F4621E0DB54B64A742C4DA452DF)

   3. 根据颜色C做渐变蒙层
4. 提交审核后，华为工作人员审核预计需要2~5个工作日，请耐心等待。审核结果可在列表查看，如果审核通过，页面将会直接在客户端展示上线。审核中如需修改内容可点击"撤回"后再重新编辑。

### 编辑在玩页面

您可对不处于审核状态的已创建在玩页面进行编辑，更新已填写内容。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/YPG6yHCsSuyEVMYaazQIzw/zh-cn_image_0000002767547791.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD6BE1927D77B056BF806A5E045018A56E1FE82350B7FB4F4633D03B6471F7F0)，在筛选列表中选择需要编辑在玩页面的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 页面样式管理"，在页面列表"操作"列点击"编辑"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/yLjqY3JDSp6hBybhSKWkgA/zh-cn_image_0000002738188320.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A462F839683B49172B341E6EBBE3312A3344CAA158E837BD31AF0CC2FBCA0F83)

### 页面状态

* 草稿 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/enJkBzEdQ0-4UHyOF4D7Fw/zh-cn_image_0000002660645015.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=234A86BE0EADB2BB158DD4079919738CCCF9173F612E98B4892FDBC55B76138B)

  创建页面编辑后点击"保存草稿"，页面为"草稿"状态，可再次进行编辑。
* 审核中 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/J9R8J3S-QHGfh_W_-c7qjA/zh-cn_image_0000002630245854.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EF58C3FA0B77A26E95FDEDB0D606ED1D2D2F8CEEA20FBC667ED199C9A3C754B)

  页面"提交审核"后为"审核中"状态，如需修改内容可点击"撤回"后再重新编辑。


* 审核通过 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/kY_7O1BJQuKtR-DAIMU2iw/zh-cn_image_0000002660525087.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBF0EFDB5549EA90D080144E5CE88BDC428D9F152F8263A469D0DC9FB8C69A4B)

  审核通过，页面将会直接在客户端展示上线。
* 审核未通过 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/PtzwkYqkQNaZ_h_yact5QA/zh-cn_image_0000002630405764.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=B31EBB270A9D1D808494F421529438FC7302887B03386D7560AFBC1219C1289E)

  若审核未通过，您需重新编辑内容后再提交。
* 更新 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/pYIfglRwSp2AixZW7WKLHg/zh-cn_image_0000002660645017.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C22E6A30EA75419665A192ADF7D83A2CEFA03899CDD394761D3BBEB70BDD213)

  已有审核通过上线的页面情况下可再次新建草稿在玩页面，提交审核通过后替换当前已上线在玩页面。
* 已下线 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/5qjVZYNMR2mD7RUyKiOcGw/zh-cn_image_0000002630245856.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=951AAF8AC2EC52B4709AC869752C30B8819FC55002E91E274306271C0779368D)

  已上线的页面如果发现问题，运营会进行下架操作，您可以根据下线意见修改后重新提交。

## 战绩资产接入

战绩资产接入是通过接入玩家的战绩或资产数据，将玩家的战绩、资产在"游戏中心 > 在玩tab"进行展示。

### 配置URL地址

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/WZlxLL2kQYKf8tD2ot8oOQ/zh-cn_image_0000002738188564.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1969271D1FB92F8A4047BF95213FA8A0977E227A8B7584BF8A0C0EF17FD77668)，在筛选列表中选择需要配置URL地址的应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 战绩资产接入"，选择"url地址配置 > 数据拉取"。在"url地址配置"按照提示填写信息，填写完成后点击"下一步"到测试期。 说明
   >
   > 填写的URL地址要求以https://开头的有效的URL，不可以携带端口号，且不可以包含".."、"@"等特殊字符。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/AdSd6vVIQh2lTZlbgVlhVg/zh-cn_image_0000002738028892.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FFEC8608573767C9FC06151F89F5833495CC955B4403CE420B1027320C40354)

   |参数|说明|
   |:-----------------------------------------------------------------------------------------------------------------------------|:------------------------------------------|
   |[查询游戏概要信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-summary-0000002022225249)|请填写可以查询到玩家在游戏内概要信息的URL地址，主要包括玩家基本信息和战绩信息总览。|
   |[查询战绩筛选标签](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-label-0000001985625670)|请填写可以查询到当前游戏内可用于筛选的战绩标签的URL地址。|
   |[分页查询玩家战绩](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-scores-0000001985465938)|请填写可以分页查询玩家战绩信息的URL地址。|
   |[查询资产概要](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-asset-summary-0000002022105729)（可选）|请填写可以查询到玩家在游戏内资产概要信息的URL地址。|
   |[查询资产明细](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-asset-details-0000002022225253)（可选）|请填写可以查询到玩家在游戏内资产的具体信息的URL地址。|
   |[批量查询玩家基本信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-basic-info-0000002038975322)|请填写可以批量查询玩家在游戏内全部账号基本信息的URL地址。|
   |[批量查询玩家角色信息](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-role-info-0000002075016173)（可选）|请填写可以批量查询到玩家在游戏内角色信息的URL地址。|

3. 点击"新增账号"，在弹出的提示框内输入用于测试的华为账号的手机号或邮箱，点击"确认"添加测试账号。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/L5EiNQBoRE6IdGS0w5cizg/zh-cn_image_0000002767548551.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4F1D79DBF3EFF58A281BD01B47E0BFED361B617B2A6FE30686E63BF37D57392)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/4HTl8cQrTKKi7jaNpjd4hQ/zh-cn_image_0000002767708459.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=40F4DA8D04139E629CB284C0943F8BDDDA0DCFFDAEFDABECD1FEAE52116AFBDA)
4. 点击"提交测试"，提交用于测试的华为账号。点击提交测试账号后，至多等待15分钟，可以在登录测试账号的华为手机上检查您的游戏上线战绩页面后的效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/MSjabQXHQDSqhat_jW8oJw/zh-cn_image_0000002660645019.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=21AF9813987154654230ECE7B43B2DA62E4EF7CE7DF6B3FB326654DC1F7FA36A)

5. 在游戏中心客户端验证页面效果没有问题后，在HarmonyOS 开发者中心"战绩资产接入 > url地址配置 > 数据拉取"页面中点击"已验证OK，正式上线"将当前战绩资产页面提交上线。如果出现问题需要进行调整，请点击"返回"回到配置期重新填写URL地址信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/5MqF570YSIOuo7PAvKA7uA/zh-cn_image_0000002630245858.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=83B6B8DA72AB500D126CF176A80A47159BFCBD182A2290D8ED691F37822EF44A)

6. 正式上线后，您可以前往游戏中心客户端"在玩tab > 头部卡片"进行查看。如需重新配置相关地址，请在HarmonyOS 开发者中心"战绩资产接入 > url地址配置 > 数据拉取"页面中点击"一键返回"，返回配置期重新配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/eyEix89BSQiBgbS4AvJprg/zh-cn_image_0000002660525091.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD9A63645733B17FEB2504AC598DE3ADB87EECD683D379311B6EC37EFFE999F4)

   > 说明
   >
   > 如果对战绩资产页面接入有疑问，请先咨询华为平台运营人员。

### 上传游戏资源

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/9FxgI8tkQgy-rWjcaE9ukw/zh-cn_image_0000002767708801.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EF01E4DF481EF0ACB76A62392FB49CE08212D216B2BDBE9646F530CF816D8EB)，在筛选列表中选择应用。
2. 选择"推广运营 > 内容运营 > 在玩服务管理 > 战绩资产接入"，选择"游戏资源管理"。点击"上传资源"，在窗口内选择需要上传的资源。 说明
   > * 可批量上传多个文件，上传的资源名称重复时会对已有资源进行更新。
   > * 仅支持上传图片，大小不超过500KB，格式支持JPG、JPEG、BMP、PNG。用于右上角勋章展示的图片需均保持相同的尺寸和1:1的宽高比，否则页面展示可能会失真。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/WPG7eI0PT72EVUQeSKVnhg/zh-cn_image_0000002767708957.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2DDAD3887CBF6A9060FCA605528C3B98ADDB1D51FECE5AFC65D2D1BC28E1337)
3. 资源上传完成后，您可以在游戏资源管理页面查看资源信息和机审结果，以及对资源进行更换、删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/bDW3BELDTIy1-1kG5g-Hbw/zh-cn_image_0000002660645021.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAB469B663810FB9D2F2BBC1C7217F44A374D9A3F5CA9C445FB18073A9F58740)

## 定期维护说明

如果您的在玩页面长期没有更新，我们会进行下线操作。

## 魔方创意

在玩编辑页面点击"前往创建"会打开魔方创意页面，魔方创意指导手册请参见[在玩服务魔方创意](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-creatives-ideas-0000001429732169)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/n6YuaanGRraJBpct-VL8Sg/zh-cn_image_0000002630245860.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA34183F46446DAB46B8998E5EA3274B07AA5036ADEFD383C4D03297054E5A5A)

