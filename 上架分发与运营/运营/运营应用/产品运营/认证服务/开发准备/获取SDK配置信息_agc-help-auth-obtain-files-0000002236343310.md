# 获取SDK配置信息

## 获取agconnect-services.json文件

为了简化您的配置步骤，HarmonyOS 开发者中心为您提供了应用配置信息，您只需要将配置信息添加到您的项目中。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 在左上角的应用列表中选择目标应用。
3. 在左侧导航栏选择"基础信息"，点击"基本信息"页签，下载agconnect-services.json文件。 说明
   > * "不包含密钥"开关默认关闭，配置文件中将会包含HarmonyOS 开发者中心为应用分配的客户端密钥和API密钥信息，其中客户端密钥和API密钥均为密文。
   > * 您也可以在下载JSON文件前打开"不包含密钥"开关，配置文件中将不包含密钥信息，客户端密钥和API密钥需要由您自行调用基础SDK的接口手动配置。
   > * 如果您的套餐升级到了付费档，为避免被冒用产生异常账单，建议您打开"不包含密钥"开关，将密钥存储在您自己的服务器，并妥善保管。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/p8ZyZ03ZTCaOufyJkOWzvw/zh-cn_image_0000002753877607.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=010243D41ADA75B58BF251DABE61FA07B791AF56A309F196422A7BA17F82675F)

