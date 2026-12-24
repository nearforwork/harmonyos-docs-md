# 小艺开放平台云插件调用云函数报错"域名只支持HTTPS和WSS协议，且须为公网地址"如何解决

## 问题现象

1. 小艺开放平台中使用云插件调用云函数报错"域名只支持HTTPS和WSS协议，且须为公网地址"，域名可通过apifox测试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/Z_oofk1iRhWYUZ826Y_qAw/zh-cn_image_0000002628394846.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF660A0EE5BB5A30BB4C1203DBD8CB0E651F1169AB6EFC7291D7CB379ED88BEA "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/gJlOmqP4SaKqnYDmQkqD-w/zh-cn_image_0000002628554742.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=693910EB2925AC1961F9955F23D2AEA552AE1531F0A9D3080F33AC5680FC0E6B "点击放大")
2. 小艺开放平台调用云函数，填写URL后报错"域名只支持HTTPS和WSS协议，且须为公网地址"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/SfW2a9qnRQWmC7hr2ol2aA/zh-cn_image_0000002658914067.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB19E68450A2A083BA59B1A74AE1CB72A59D9E1A55475E9D1C3860AA5C297D53 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/188oF3PJTCez_m-PvVL7sA/zh-cn_image_0000002658794113.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=543F2B4BC7650C305407FAB12EA3F1C91F423E913ECB521D637F2848885B7306 "点击放大")

## 解决方案

1. 云插件URL是强制匹配，在apifox成功的前提下，URL后面不可以带任何多余字符串，若URL后存在空格，则会报错"域名只支持HTTPS和WSS协议，且须为公网地址"，删除URL路径中空格后正常请求云函数： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/b8yTBKNzQiGTk3mXcrSEow/zh-cn_image_0000002628394848.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=199D907A7E4BE2D267E418098D3D762549243A0B82DBF216DA1783C0BBCE9AB1 "点击放大")

2. API URL地址和工具路径拼起来需要是一个完整的API地址，同时也是要跟最终需要的函数地址相同，正确填写URL后可正常调用云函数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/YCmIL_hDSBCmqf2nxOyyYg/zh-cn_image_0000002628554744.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=34C13AC3974C99C807932303EE26A39952715AC783512CB9735098A4C190B785 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/a1fGxdAFR_y0QlNBMo1-XA/zh-cn_image_0000002658914069.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6600499B9CEA356E083EC7FC433EF16647A4B96EBB3D256128C272A0E976C97 "点击放大")

