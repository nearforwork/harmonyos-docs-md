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
3. 在"分发 > 应用上架 > 版本信息"页面的右上角点击"升级"，左侧导航栏新增"新版本 - 准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/XG37jBgTQnSn6QjdE6gUTw/zh-cn_image_0000002834837673.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=315D088A6BAFB112F4B526AF3AC354E2AEAFCBF21B4CA4F7B89F71A3B9C44919)


4. 点击左侧导航栏"应用信息"，更新应用详情，完成后点击"下一步"，系统进入"新版本 - 准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/70-Zqq4rSteYNP5WUXp1Jg/zh-cn_image_0000002834877655.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1289A76821EE0A1739EA2B883A259BD4D9BA00913D423F9619DAB16CA995D756 "单击放大")


5. 在右侧"软件版本"下点击"去选择"，直接选择当前在架软件包，点击"确认选取"。 说明
   >
   > 此处务必选择在架软件包，如果选择上传与在架不同的软件包，即使versionCode没有变化也不支持同版本升级，必须[升级应用版本](https://developer.huawei.com/consumer/cn/doc/app/game-center-upgrade-version-0000002660208653#section166011045192419)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/AAgW6iHISYKQK1Q1MBLLvA/zh-cn_image_0000002834837671.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C4628761A36C306E801286A822EBC55AB95128CAAD94CA514E9D43E877CFF2D "单击放大")


6. （可选）设置软件包是否加密。 对于非付费应用，您可以结合实际情况选择是否对分发的软件包进行加密。

   * 加密：用户在客户端安装的软件包为加密的，安全性较高。
   * 不加密：用户在客户端安装的软件包为不加密的，应用的启动速率较快。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/KsTBNq6ARP-JGHlXYWtkjg/zh-cn_image_0000002834877653.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=BECB794608F0EFA5D43A1DAEE5AAD1E08A0765DC1D74CD7F6DA5865BDF4BECD8)
7. 更新发布国家或地区、可本地化基础信息（应用介绍、一句话简介、新版本特性、素材）、付费情况等其它应用版本信息，具体请参见[发布应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-0000002271695230)。
8. 应用版本信息更新完成后，点击右上角"提交审核"，根据需要选择是否进行智能预检。系统提示当前版本提交软件包versionCode与在架版本versionCode相同，点击"确认提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/GsgHk6uwSO2In9mtOI_4SQ/zh-cn_image_0000002834837675.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F18FF67CB8A1E02E4C191411540C8C9B98A5B6F5CB1F604A579F17018327D616)

9. 提交成功后，应用状态更新为"正在等待审核"，版本号不变。审核通过后，应用详情更新成功，用户在华为应用市场将看到最新的应用详情信息。

