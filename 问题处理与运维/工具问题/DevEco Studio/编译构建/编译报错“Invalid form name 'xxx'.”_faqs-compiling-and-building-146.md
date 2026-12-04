# 编译报错"Invalid form name 'xxx'."

**错误描述**

卡片名称无效。

**可能原因**

在insight_intent.json中配置意图框架时，formName必须是form_config.json中已配置的forms之一。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/BdEqs4FvTMip6NStxGFNnQ/zh-cn_image_0000002654837943.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3617C9A390F051B684801C9B5EF01FE5407FE56105F16AAE2C742A4B18299E9 "点击放大")

**解决措施**

修改insight_intent.json中的 form 配置，确保formName已在form_config.json文件的 forms 中配置。

