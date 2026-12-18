# 小艺开放平台云插件调用云函数报错"域名只支持HTTPS和WSS协议，且须为公网地址"如何解决

## 问题现象

1. 小艺开放平台中使用云插件调用云函数报错"域名只支持HTTPS和WSS协议，且须为公网地址"，域名可通过apifox测试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/Z_oofk1iRhWYUZ826Y_qAw/zh-cn_image_0000002628394846.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0748196EB2ACD68D3B2D2E2F1F90DEA240235F317E490E9A1155203FC0EFE3E "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/gJlOmqP4SaKqnYDmQkqD-w/zh-cn_image_0000002628554742.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD7D9B9873A383F2B917FA0FBCA60571C78E95A3469F7D1872CDDC154C498DAF "点击放大")
2. 小艺开放平台调用云函数，填写URL后报错"域名只支持HTTPS和WSS协议，且须为公网地址"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/SfW2a9qnRQWmC7hr2ol2aA/zh-cn_image_0000002658914067.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=40BC5CF7D0ABC6FBC70582AA767876D0977D698E04B20B1C873F2059C957E606 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/188oF3PJTCez_m-PvVL7sA/zh-cn_image_0000002658794113.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=51DA3E2626EE4AF19085716B096F09E6C5E2832AA1B5632450D53435F90D8B05 "点击放大")

## 解决方案

1. 云插件URL是强制匹配，在apifox成功的前提下，URL后面不可以带任何多余字符串，若URL后存在空格，则会报错"域名只支持HTTPS和WSS协议，且须为公网地址"，删除URL路径中空格后正常请求云函数： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/b8yTBKNzQiGTk3mXcrSEow/zh-cn_image_0000002628394848.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=94EDA7489CF80AF4459D5C79972451CC9372B4C989A03F551CFEEE906027C9C4 "点击放大")

2. API URL地址和工具路径拼起来需要是一个完整的API地址，同时也是要跟最终需要的函数地址相同，正确填写URL后可正常调用云函数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/YCmIL_hDSBCmqf2nxOyyYg/zh-cn_image_0000002628554744.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=17A7131E25BE089C0D6F2EAA91219BE3647577675A008DDB2CB56243D08224D0 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/a1fGxdAFR_y0QlNBMo1-XA/zh-cn_image_0000002658914069.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=67B3D8FEE16BE43E4C9E0905C67026AA085FACF4E1EAB7C0CDCA9288FC472551 "点击放大")

