# 游戏道具商城

## 概述

游戏道具商城是直接面向玩家的游戏虚拟商品直购平台，是以黏性型商品为核心的流量阵地，是应用内购买的增强。开发者可通过道具商城提供在应用外购买其合作游戏内游戏虚拟物品的应用外购买产品服务，丰富游戏的服务形式及玩家体验。

## 道具商城入口

道具商城入口在"应用管理 > 推广运营 > 产品运营 > 游戏道具商城"。

## 前提条件

* 已创建游戏，且软件包类型为"APP（HarmonyOS应用）"，支持设备为"手机"。
* 您已在商品管理[新增商品](https://developer.huawei.com/consumer/cn/doc/app/games-center-create-digital-products-0000002629889482)。

## 准备道具素材

|准备项|说明|
|:---|:-----------------------------------------------------------------------------------------------------------|
|道具图片|展示在道具详情页外显的图片。 * 格式：JPG/BMP/PNG/WEBP * 尺寸：宽高比1:1，建议1080*1080px * 大小：500KB以内 主视觉图占比75%，四周留白区域占比25%。主视觉水平垂直居中。|

## 道具管理

### 新增游戏道具

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/sd9tpvBWRwiqaULg9vKnTg/zh-cn_image_0000002768083025.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=880CCEA2F92FE657AB150D7758F80E971A7D5FBFA5109C9ABF9704A93BDE1CAB)，在筛选列表中选择需要新增道具的游戏。
2. 选择"推广运营 > 产品运营 > 游戏道具商城"，进入游戏道具商城页面，点击"道具管理"页签的"新增道具"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/K7aJ8lUXQ-Cd0E8xPW5pbw/zh-cn_image_0000002746826934.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9057FA6C89CA72988202A1A83DF71A320829539AED595555DD5D1F1BCFA509FD)

3. 在道具商城详情页填写信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/yeFLOm2STNuwY-EaoYgb0A/zh-cn_image_0000002660525093.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=143BE35AACBC44C105B30D0CE5150C36D3B30A669F24B698D31F1230D0E73EFF)

   相关参数如下表所示

   |类型|参数|说明|
   |:-----|:---------|:---------------------------------------------------------------------------------------------------------------------------------------------|
   |基础信息|发货方式|选择"游戏内发放"。|
   |基础信息|道具ID|下拉选择可上架已发布商品，新增商品前往[商品管理台](https://developer.huawei.com/consumer/cn/doc/app/game-center-next-products-manage-0000002660208661)创建。|
   |基础信息|道具名称|由道具ID搜索而来。|
   |基础信息|道具价格|由道具ID搜索而来。|
   |基础信息|折扣信息|关联在商品管理台配置的促销信息，下拉选择折扣价格。折扣标签，请输入具体的折扣描述，如"半价"、"85折"，标签将在道具商城面向用户展示，若未输入标签，则默认展示"折后"标签。|
   |展示信息|道具图片|上传道具在道具详情页外显展示的图片。|
   |展示信息|道具分类（可选）|下拉选择游戏对外展示的分类区域。|
   |展示信息|道具标签（可选）|添加游戏对外展示的标签。请选择默认游戏标签，或点击"新增"按钮添加自定义标签，最多支持添加3个标签。|
   |展示信息|道具补充信息（可选）|请填写对游戏道具的补充描述，最多不超过999个字符。|
   |展示信息|是否隐藏发布|请选择是否隐藏发布道具，选择"隐藏发布"时将不会在游戏中心或小游戏客户端的道具商城页面向用户展示，只可通过链接触达用户。|
   |道具信息|道具库存|请设置游戏道具的库存量。选择"不限制数量"或"自定义数量"，选择"自定义数量"时，请输入有效的库存数量，请输入正整数。|
   |用户限购信息|是否限购|请选择是否限购。选择限购时，请填写限制周期及数量。|
   |用户限购信息|限购周期及数量|选择限购周期： * 全局 * 每日 * 每周 * 每月 填写限购数量时，请输入正整数。|
   |道具生效信息|生效时间|下拉选择生效时间指定方式，并设置道具生效时间： * 审核通过立即生效：将在审核通过后立即展示。 * 仅指定开始时间：已审核通过的道具，将在指定时间后才展示。 * 指定开始和结束时间：已审核通过的道具，将在指定时间段内展示。 * 仅指定结束时间：已审核通过的道具，将在指定时间后不展示。|

4. 填写完成后点击"提交审核"。提交审核后，华为工作人员审核游戏道具申请预计需要1~3个工作日，请耐心等待。审核结果可在道具管理列表内"道具状态"列查看。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/S1bBI4roQ76pEf-BZm9sQA/zh-cn_image_0000002630245864.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=74770164CDFACB792380E2E67117968C65F465AD5BAE2AF85EDD2A8D62B2A482)

### 管理游戏道具

您可以对已创建的游戏道具进行查看、编辑、上架、下架、调整顺序的操作。

* 查看游戏道具信息 点击操作列"查看"，查看游戏道具的具体信息。

* 编辑游戏道具信息 处于"已下架"或"审核未通过"的游戏道具支持编辑操作，点击操作列"编辑"，您可以重新编辑游戏道具的相关信息，完成后点击"提交审核"。

* 下架游戏道具 处于"已上架"状态的游戏道具支持下架操作，在"操作"列点击"下架"，在下架确认弹窗内，点击"确认"，道具状态变更为"已下架"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/VBzBURWhTaylvigQBkx_yQ/zh-cn_image_0000002630405772.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E6733ABDD0F45EE436A6564609E327AD3701788D8FFE2B597F1312000511BD7)
* 上架游戏道具 处于"已下架"状态的游戏道具支持上架操作，在"操作"列点击"上架"，在上架确认弹窗内，点击"确认"，道具状态变更为"已上架"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/YP_XbBceT4uIqEIry-5x5A/zh-cn_image_0000002660645025.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E292301C3E93B2E243B270F2445767F9F1FA73F67FED05254D7C38A1DE43CB41)
* 查看审核意见 处于"审核未通过"状态的道具，点击道具状态列![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/GqMPUNArTG6RUMPq-xSteA/zh-cn_image_0000002660525095.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=76FCC10E4BF0E181B3B939907B082681D5717EA7BE646C5036E1DE1528894A3C)查看当前游戏道具的审核意见。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/f39A-uPIQre4n719CDGejw/zh-cn_image_0000002630245866.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EC94BDBA5B8479B2FAC27E315385AB289EB216CAF526EA5FE5105DEA97B7C3B)
* 调整游戏道具顺序 已创建的游戏道具支持调整顺序操作，点击右上角"修改顺序"按钮，在弹出的全量道具弹窗页面对所有道具进行顺序调整，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/mzMTsEOcRtqlOfyvLMRe4Q/zh-cn_image_0000002630405774.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=390B17F50E81D6DCEC61A5FC88C9D463209D5BFA6E873D21939A7C4C3219C7C0)或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/TOCdZ3fRTKq90e055cWbQg/zh-cn_image_0000002660645027.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=164809EC848872438BE14382BE686BA4DE4F890E53759CC07AE30781BF771B4F)上移或下移游戏道具，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/t_uJXjEIRReY9MJX_0k5JA/zh-cn_image_0000002660525097.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A44FD89CDAB6F84A243D64FFCBF511001A2B62752316ACEBDD761F908113D550)拖动道具至列表任意位置，并点击确定，道具将在HarmonyOS 开发者中心道具列表页以及客户端游戏店铺页按调整的顺序展示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/_6GxXdYZQDu0QBAswvZGNw/zh-cn_image_0000002630245868.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B82C015383EF8970303FD604F20C2A030D14208C8198AFC9259A07D34574390F)

## 接入配置

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/wbIvhapxTlS5Cl7FMmNsrA/zh-cn_image_0000002738605388.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=470668E5CDDB5EA2532073BCAB3DB59856E81567CCD8E4F3E7B0D12AF5674936)，在筛选列表中选择需要新增道具的游戏。
2. 选择"推广运营 > 产品运营 > 游戏道具商城"，进入游戏道具商城页面，点击"接入配置"页签，配置查询区服角色的地址以及用户下单后用于查询用户下单信息的地址，供华为服务器调用[查询玩家区服角色接口](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-propapi-getroleinfo-0000002355255377)和[下单接口](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-propapi-order-0000002321296666)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/4gMZB14eQmKzj5o0KLjD9w/zh-cn_image_0000002746667240.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5880F59177B30C76F484C0844ABEC48B8AADB974A5883829ED7472FAD4A53E8B)

