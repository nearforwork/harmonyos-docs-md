# 小艺开放平台云插件调用云函数报错"域名只支持HTTPS和WSS协议，且须为公网地址"如何解决

## 问题现象

1. 小艺开放平台中使用云插件调用云函数报错"域名只支持HTTPS和WSS协议，且须为公网地址"，域名可通过apifox测试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/Z_oofk1iRhWYUZ826Y_qAw/zh-cn_image_0000002628394846.png?HW-CC-KV=V1&HW-CC-Date=20261111T103304Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEED3B2272ABEC8B813CE00B6BD98387697C1B4A50214737B30A12B322767135 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/gJlOmqP4SaKqnYDmQkqD-w/zh-cn_image_0000002628554742.png?HW-CC-KV=V1&HW-CC-Date=20261111T103304Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FF99BD775FED0B1B4012AE3AAB850046E4D8D634363E92075874C06F105A11F "点击放大")
2. 小艺开放平台调用云函数，填写URL后报错"域名只支持HTTPS和WSS协议，且须为公网地址"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/SfW2a9qnRQWmC7hr2ol2aA/zh-cn_image_0000002658914067.png?HW-CC-KV=V1&HW-CC-Date=20261111T103304Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D584C2DA4BE3156042D4E264D8F7C221C50003D1962AC013B6CA2DD2F3D80AF "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/188oF3PJTCez_m-PvVL7sA/zh-cn_image_0000002658794113.png?HW-CC-KV=V1&HW-CC-Date=20261111T103304Z&HW-CC-Expire=31536000000&HW-CC-Sign=532824B35C82DD6CE0ED1F6F26B65F94FC4A259FCE30AF2ADC035BBCB4C8B998 "点击放大")

## 解决方案

1. 云插件URL是强制匹配，在apifox成功的前提下，URL后面不可以带任何多余字符串，若URL后存在空格，则会报错"域名只支持HTTPS和WSS协议，且须为公网地址"，删除URL路径中空格后正常请求云函数： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/b8yTBKNzQiGTk3mXcrSEow/zh-cn_image_0000002628394848.png?HW-CC-KV=V1&HW-CC-Date=20261111T103304Z&HW-CC-Expire=31536000000&HW-CC-Sign=A22C6B21F66916F47A3876B82D1D8CCC07E2644037A0C7F8F8224FEA91E63686 "点击放大")

2. API URL地址和工具路径拼起来需要是一个完整的API地址，同时也是要跟最终需要的函数地址相同，正确填写URL后可正常调用云函数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/YCmIL_hDSBCmqf2nxOyyYg/zh-cn_image_0000002628554744.png?HW-CC-KV=V1&HW-CC-Date=20261111T103304Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D8A00377D3FBE90CFC9A960D19C6DB687242B3FA72E6951FE51FD80374C7FBA "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/a1fGxdAFR_y0QlNBMo1-XA/zh-cn_image_0000002658914069.png?HW-CC-KV=V1&HW-CC-Date=20261111T103304Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FBE63F4289D339DA63E6C138246ED68B36F0C213F101D1E998AEE87B14439B0 "点击放大")

