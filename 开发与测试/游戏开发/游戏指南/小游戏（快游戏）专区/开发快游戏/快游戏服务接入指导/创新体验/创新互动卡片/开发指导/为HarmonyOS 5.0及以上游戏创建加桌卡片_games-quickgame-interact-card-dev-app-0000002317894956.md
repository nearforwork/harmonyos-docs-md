# 为HarmonyOS 5.0及以上游戏创建加桌卡片

在DevEco Studio中为您已有的HarmonyOS 5.0及以上游戏创建加桌卡片。

## 工作准备

前往[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-studio)下载并安装6.0.0 Release及以上版本的DevEco Studio。

## 开发步骤

1. 在DevEco Studio中打开HarmonyOS 5.0及以上游戏，右键选择"New > Service Widget > Dynamic Widget"，创建卡片页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/8cbyY4CvThS3dR9gHBr89g/zh-cn_image_0000002366336094.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DFB56705A1C5CC47CD3E5258F0D3E91A14540B67F70B82D05F86B055AF40E59)

2. 在弹出的窗口中填写卡片页面信息，其中"Support dimension"必须选择"4*4"，完成后点击"Finish"，生成卡片页面的配置文件form_config.json。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/KxJnIsTwQtiJyHeEfy2uGw/zh-cn_image_0000002399815909.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DAD42973A286B7200869D1F086E106D809FCADF4072DA88A6497CC15562E907)

3. 在form_config.json文件中配置如下参数：

   |参数|**类型**|**必填**(M)/选填(O)|**说明**|
   |:---------------|:-----|:--------------|:-------------------------------------------|
   |targetBundleName|string|M|创新互动卡片的包名。与HarmonyOS 开发者中心创建快游戏时填写的应用名称保持一致。|
   |subBundleName|string|O|互动卡片的独立分包名。|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/KrvYwcD-RLSDCHXVY6_-6g/zh-cn_image_0000002366176230.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D71BA439F09C616546299B4B01EED96ECBC2158BE51E2DEB4ADFADF631B70C4)

