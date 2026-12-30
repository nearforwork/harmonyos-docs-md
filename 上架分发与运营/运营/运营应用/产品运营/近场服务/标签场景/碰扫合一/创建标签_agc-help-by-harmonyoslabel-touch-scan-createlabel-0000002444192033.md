# 创建标签

## 前提条件

1. 您已开通[近场服务权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-location-sense-apply-permission-0000002382902149#section1337155051819)。
2. 您的应用/元服务已成功[创建应用链接](https://developer.huawei.com/consumer/cn/doc/app/agc-help-by-harmonyoslabel-touch-scan-createlink-0000002410592814#section82191942376)/[创建元服务链接](https://developer.huawei.com/consumer/cn/doc/app/agc-help-by-harmonyoslabel-touch-scan-createlink-0000002410592814#section8416539123614)。

## 创建应用标签

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 选择目标应用后，左侧导航栏选择"推广运营 > 增长运营 > 近场服务 > 标签服务"。
3. 在标签服务主界面，点击"新建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/AIkNfG0GT8S59T-SYmQW0g/zh-cn_image_0000002748529391.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=7748D10CF207ECBD35D48584738650E4D40DC64E69CCB3A6DE2115436EE6E712)

4. 进入"新建标签"页面，选择"碰扫合一"标签类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/Ax3H83slSKip9MpYA7nx5A/zh-cn_image_0000002748529389.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=681E0B61342707DFDC6F18A6F8C4E814A284E79410723AC09F593F2D42010A79)

   |模块|配置项|填写说明|
   |:-----|:-----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |基本信息|标签名称|填写应用标签的名称，长度为0~128个字符。|
   |基本信息|选择链接名称|* 您可以选择在App Linking中已成功发布且关联本应用的应用链接。如果链接数量较多，您可以输入关键词进行模糊筛选。 * 如果您还没有成功发布应用链接，可点击页面的"去创建"跳转至"App Linking > 应用链接"页面，[创建应用链接](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startupapp#在agc为应用创建关联的网址域名)。|
   |基本信息|域名|当您选中具体的应用链接名称后，系统会自动显示该链接的域名。|
   |基本信息|服务路径|如果您需要实现碰一碰该标签，打开应用内指定页面，可以在此输入自定义域名路径，长度为0~256个字符。 例如：/path1/path2/path3|
   |基本信息|自定义参数|如果您需要实现碰一碰该标签，打开应用内指定页面，可以在此输入自定义参数，长度为0~256个字符。 需要按key=value的键值对形式输入，多个键值对之间以"&"分隔。 例如：key1=value1&key2=value2&key3=value3|
   |基本信息|跳转链接预览|* 当您录入域名、服务路径、自定义参数时，系统会实时拼接完整的跳转链接，服务路径与自定义参数间以"?"相连。 * 您可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/-tMp7C_bQWSSdU67l_Co2w/zh-cn_image_0000002719089494.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C9E946BA6C73E0110AE3C309A61FB7B49F5FF8D8B41CB70C5280D8981212BBE)，复制完整的跳转链接。|
   |基本信息|标签类型|请选择"碰扫合一"类型。|
   |标签信息|标签预览|当您选中具体的应用链接名称后，标签信息会自动显示该应用的Logo。|
   |服务卡片信息|Logo|选择作为卡片Logo的图片。 图片为JPG/JPEG/PNG格式，小于100KB，长宽比1:1（推荐尺寸为200*200）。|
   |服务卡片信息|Banner|选择作为卡片Banner的图片。 图片为JPG/JPEG/PNG格式，小于150KB，长宽比10:7（推荐尺寸为600*420）。|
   |服务卡片信息|标题|输入卡片标题，长度为0~6个字符。|
   |服务卡片信息|描述|输入卡片描述信息，长度为0~12个字符。|
   |服务卡片信息|按钮文字|输入卡片按钮上的文字，长度为0~4个字符。|

5. 配置完成后，点击页面顶部的"提交"后等待审核。可在标签服务列表中查看已创建的标签状态。 若审核通过，标签状态会由"审核中"变更为"已生效"；若审核未通过，标签状态会由"审核中"变更为"驳回"，请检查服务卡片配置是否完整、有效，重新点击"提交"等待审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ICyRqXwzTrq7hWYoFyqo-A/zh-cn_image_0000002748609473.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8F8752099AD0169FAE70A1F288FFCD241A380B5E25712A2AEEB6A45131F7136)

## 创建元服务标签

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 选择目标元服务后，左侧导航栏选择"基础服务 > 近场服务 > 标签服务"。
3. 在标签服务主界面，点击"新建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/SzWp1DdtTQKV1_Lau1EVxw/zh-cn_image_0000002748609475.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A572711575D8D3A3D8D510171980094AC32508A035C0192D23F5B552CCFC6A3)

4. 进入"新建标签"页面，选择"碰扫合一"标签类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/PLIkK8usSJiwZeALVWnaXw/zh-cn_image_0000002719089498.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D0D071B3753CE09C263FA451E13A9308E04384ECC00A6057E01B1F3539C0D07)

   |模块|配置项|填写说明|
   |:-----|:-----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |基本信息|标签名称|填写元服务标签的名称，长度为0~128个字符。|
   |基本信息|选择链接名称|* 您可以选择在App Linking中已生效且关联本元服务的元服务链接。如果链接数量较多，您可以输入关键词进行模糊筛选。 * 如果您还没有成功发布元服务链接，可点击页面的"去创建"跳转至"基础服务 > 元服务链接"页面，[创建元服务链接](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-applinking#section48651523147)。|
   |基本信息|自定义参数|当您选中具体的元服务链接名称后，系统会自动显示您在创建元服务链接时[设置的自定义参数](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-applinking#section125451919568)。 以key=value的键值对形式展示，多个键值对之间以"&"分隔。 例如：key1=value1&key2=value2&key3=value3|
   |基本信息|跳转链接预览|* 您可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/4t8I0IftTGOIJAvs-zK-dQ/zh-cn_image_0000002748609471.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ED863CFA3EE2D05EBE11AC707B6259BB0DA08ADC4AE1F622D084E23D0329B72)，复制跳转链接。 * 新增元服务标签成功后，元服务链接的有效期将变更为长期有效。|
   |基本信息|标签类型|请选择"碰扫合一"类型。|
   |标签信息|标签预览|当您选中具体的元服务链接名称后，标签信息会自动显示该元服务的Logo。|
   |服务卡片信息|Logo|选择作为卡片Logo的图片。 图片为JPG/JPEG/PNG格式，小于100KB，长宽比1:1（推荐尺寸为200*200）。|
   |服务卡片信息|Banner|选择作为卡片Banner的图片。 图片为JPG/JPEG/PNG格式，小于150KB，长宽比10:7（推荐尺寸为600*420）。|
   |服务卡片信息|标题|输入卡片标题，长度为0~6个字符。|
   |服务卡片信息|描述|输入卡片描述信息，长度为0~12个字符。|
   |服务卡片信息|按钮文字|输入卡片按钮上的文字，长度为0~4个字符。|

5. 配置完成后，点击页面顶部的"提交"后等待审核。可在标签服务列表中查看已创建的标签状态。 若审核通过，标签状态会由"审核中"变更为"已生效"；若审核未通过，标签状态会由"审核中"变更为"驳回"，请检查服务卡片配置是否完整、有效，重新点击"提交"等待审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/tEfOcCBASPaErCPQyDBJbA/zh-cn_image_0000002718929568.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=A10A41AAD7091971AEC07C292A4B8AFDBED623B8C486BA1BC43879E440DF6D81)

