# 更新应用信息

若您想提升应用的下载转化率和市场曝光度，建议您时常更新在架应用详情。您无需更换软件包，通过升级同版本的方式即可更新应用的基本信息。升级审核通过后，应用详情更新成功。
> 注意
>
> 若您的应用支持中、英等多个语种，更新应用图标/应用介绍截图/应用介绍内容时，请根据您的更新计划，先选择相应的语种，再对相应语种下的应用图标/应用介绍截图/应用介绍内容进行更新，否则会导致更新内容无法在您预期的语言模块下生效。

## 前提条件

* 必须存在一个在架版本的应用。
* 更新在架应用详情需提前准备如下信息。
  * 兼容设备。
  * 可本地化基础信息：语言、应用名称、应用介绍、应用一句话简介、新版本特性、应用图标、应用截图和视频。
  * 应用分类。
  * 开发者服务信息：官网。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 在左上角的下拉列表中选择待更新的应用，进入应用详情页。
3. 在"分发 > 应用上架 > 版本信息"页面的右上角点击"升级"，左侧导航栏新增"新版本 - 准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/B185uMFjTbSjra-Qr5jZCQ/zh-cn_image_0000002763976596.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DAAD2834C752A5CC87498F768C8CD9CC0761A4559D9F46B811AE5367D307F8E)


4. 点击左侧导航栏"应用信息"，更新应用详情，完成后点击"下一步"，系统进入"新版本 - 准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/FaX0bE7HRsKw2x6AjkBz4Q/zh-cn_image_0000002793375127.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ED2FF7C1C30CB263EF8C1FC90EC7FF7CAF5AB5B192367B6F5136D5EC3C72B09 "点击放大")


5. 在右侧"软件版本"下点击"去选择"，直接选择当前在架软件包，点击"确认选取"。 说明
   >
   > 此处务必选择在架软件包，如果选择上传与在架不同的软件包，即使versionCode没有变化也不支持同版本升级，必须[升级应用版本](https://developer.huawei.com/consumer/cn/doc/app/game-center-upgrade-version-0000002660208653#section166011045192419)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Atn1ECCKTQym7DH1eC9ASg/zh-cn_image_0000002793455341.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=E601415E7806A6810C80ED9E3DCB96B615C861DF3C4C20DEB1FE1E48826B1D1F "点击放大")


6. （可选）设置软件包是否加密。 对于非付费应用，您可以结合实际情况选择是否对分发的软件包进行加密。

   * 加密：用户在客户端安装的软件包为加密的，安全性较高。
   * 不加密：用户在客户端安装的软件包为不加密的，应用的启动速率较快。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/MvRV-FR_T2ON8zENGGebHA/zh-cn_image_0000002764136502.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=031A51F782F2C554C595663E74E1749D387B9DA27874D92D451ED8B421D56224)
7. 更新发布国家或地区、可本地化基础信息（应用介绍、一句话简介、新版本特性、素材）、付费情况等其它应用版本信息，具体请参见[发布HarmonyOS游戏](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-game-0000002364930906)。
8. 应用版本信息更新完成后，点击右上角"提交审核"，根据需要选择是否进行智能预检。系统提示当前版本提交软件包versionCode与在架版本versionCode相同，点击"确认提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/HHzuO33IRYW_hpDKostixg/zh-cn_image_0000002763976600.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=755551C157E7AB0C34229A3BA948CCE8BB623205B97F20C1C9ED8BC8CC728EB8)

9. 提交成功后，应用状态更新为"正在等待审核"，版本号不变。审核通过后，应用详情更新成功，用户在华为应用市场将看到最新的应用详情信息。

