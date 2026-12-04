# 创建标签

## 前提条件

1. 您已开通[近场服务权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-location-sense-apply-permission-0000002382902149#section1337155051819)。
2. 您的应用/元服务已成功[创建应用链接](https://developer.huawei.com/consumer/cn/doc/app/agc-help-by-harmonyoslabel-touch-createlink-0000002410592802#section82191942376)/[创建元服务链接](https://developer.huawei.com/consumer/cn/doc/app/agc-help-by-harmonyoslabel-touch-createlink-0000002410592802#section8416539123614)。

## 创建应用标签

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 选择目标应用后，左侧导航栏选择"推广运营 > 增长运营 > 近场服务 > 标签服务"。
3. 在标签服务主界面，点击"新建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/zyKgyIZ7QReaWpGGpT1XZg/zh-cn_image_0000002748530091.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=43D745D9CA8354CD05A766902EC535239045F9E5D636A2FF35A44B98306102FA)

4. 进入"新建标签"页面，选择"碰一碰"标签类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/YS5TOY3ISVqIZ2Ws2c5EkA/zh-cn_image_0000002718930276.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CAAC2F3A420DDCE96F82364C2524E87EEC9F5E17A99CDDEE3C953576DB1AAE6)

   |模块|配置项|填写说明|
   |:-----|:-----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |基本信息|标签名称|填写应用标签的名称，长度为0~128个字符。|
   |基本信息|选择链接名称|* 您可以选择在App Linking中已成功发布且关联本应用的应用链接。如果链接数量较多，您可以输入关键词进行模糊筛选。 * 如果您还没有成功发布应用链接，可点击页面的"去创建"跳转至"App Linking > 应用链接"页面，[创建应用链接](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startupapp#在agc为应用创建关联的网址域名)。|
   |基本信息|域名|当您选中具体的应用链接名称后，系统会自动显示该链接的域名。|
   |基本信息|服务路径|如果您需要实现碰一碰该标签，打开应用内指定页面，可以在此输入自定义域名路径，长度为0~256个字符。 例如：/path1/path2/path3|
   |基本信息|自定义参数|如果您需要实现碰一碰该标签，打开应用内指定页面，可以在此输入自定义参数，长度为0~256个字符。 需要按key=value的键值对形式输入，多个键值对之间以"&"分隔。 例如：key1=value1&key2=value2&key3=value3|
   |基本信息|跳转链接预览|* 当您录入域名、服务路径、自定义参数时，系统会实时拼接完整的跳转链接，服务路径与自定义参数间以"?"相连。 * 您可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/GrRa_SyRT-yLJX7ucggsSQ/zh-cn_image_0000002748610175.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F760A7811645C51F61E15882E2B9A14FC3F18E81E3D31610D8E040DE3A06FFC2)，复制完整的跳转链接。|
   |基本信息|标签类型|请选择"碰一碰"类型。|
   |服务卡片信息|Logo|选择作为卡片Logo的图片。 图片为JPG/JPEG/PNG格式，小于100KB，长宽比1:1（推荐尺寸为200*200）。|
   |服务卡片信息|Banner|选择作为卡片Banner的图片。 图片为JPG/JPEG/PNG格式，小于150KB，长宽比10:7（推荐尺寸为600*420）。|
   |服务卡片信息|标题|输入卡片标题，长度为0~6个字符。|
   |服务卡片信息|描述|输入卡片描述信息，长度为0~12个字符。|
   |服务卡片信息|按钮文字|输入卡片按钮上的文字，长度为0~4个字符。|

5. 配置完成后，点击页面顶部的"提交"后等待审核。可在标签服务列表中查看已创建的标签状态。 若审核通过，标签状态会由"审核中"变更为"已生效"；若审核未通过，标签状态会由"审核中"变更为"驳回"，请检查服务卡片配置是否完整、有效，重新点击"提交"等待审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/CtV9_v34S8KNfOE8HqlHsQ/zh-cn_image_0000002748610169.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=264D57F23056270AC8D631504B83A366CC6E4A5D2F9AF47956E681A9A0D53898)

## 创建元服务标签

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 选择目标元服务后，左侧导航栏选择"基础服务 > 近场服务 > 标签服务"。
3. 在标签服务主界面，点击"新建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/hZimviUaS1CZWuUcxh-a2g/zh-cn_image_0000002718930270.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F1BCAEA315E989D1756CF716AE34262B70AC25CDDD4E5DCA524F4651D3698E0)

4. 进入"新建标签"页面，选择"碰一碰"标签类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/tH0SUo0yTJODrTWjEa97LA/zh-cn_image_0000002719090190.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7593B617BD0AC270FF8CFD5DC002208CAE420F6EB78D6085F74BC1A70838381)

   |模块|配置项|填写说明|
   |:-----|:-----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |基本信息|标签名称|填写元服务标签的名称，长度为0~128个字符。|
   |基本信息|选择链接名称|* 您可以选择在App Linking中已生效且关联本元服务的元服务链接。如果链接数量较多，您可以输入关键词进行模糊筛选。 * 如果您还没有成功发布元服务链接，可点击页面的"去创建"跳转至"基础服务 > 元服务链接"页面，[创建元服务链接](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-applinking#section48651523147)。|
   |基本信息|自定义参数|当您选中具体的元服务链接名称后，系统会自动显示您在创建元服务链接时[设置的自定义参数](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-applinking#section125451919568)。 以key=value的键值对形式展示，多个键值对之间以"&"分隔。 例如：key1=value1&key2=value2&key3=value3|
   |基本信息|跳转链接预览|* 您可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/fPmdXU0oR-GIcncQHRVwpA/zh-cn_image_0000002748530097.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DAC689BB81BD6BB465DD6A91E64930C411631287FF01CF37DE34624006087CE)，复制跳转链接。 * 新增元服务标签成功后，元服务链接的有效期将变更为长期有效。|
   |基本信息|标签类型|请选择"碰一碰"类型。|
   |服务卡片信息|Logo|选择作为卡片Logo的图片。 图片为JPG/JPEG/PNG格式，小于100KB，长宽比1:1（推荐尺寸为200*200）。|
   |服务卡片信息|Banner|选择作为卡片Banner的图片。 图片为JPG/JPEG/PNG格式，小于150KB，长宽比10:7（推荐尺寸为600*420）。|
   |服务卡片信息|标题|输入卡片标题，长度为0~6个字符。|
   |服务卡片信息|描述|输入卡片描述信息，长度为0~12个字符。|
   |服务卡片信息|按钮文字|输入卡片按钮上的文字，长度为0~4个字符。|

5. 配置完成后，点击页面顶部的"提交"后等待审核。可在标签服务列表中查看已创建的标签状态。 若审核通过，标签状态会由"审核中"变更为"已生效"；若审核未通过，标签状态会由"审核中"变更为"驳回"，请检查服务卡片配置是否完整、有效，重新点击"提交"等待审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/uy6ezlSzRGah4B9D-PAZKQ/zh-cn_image_0000002748530099.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=98A81E1EF6F452264AE9802E381315AE35E057B93CF69287190A8787F73E0D16)

