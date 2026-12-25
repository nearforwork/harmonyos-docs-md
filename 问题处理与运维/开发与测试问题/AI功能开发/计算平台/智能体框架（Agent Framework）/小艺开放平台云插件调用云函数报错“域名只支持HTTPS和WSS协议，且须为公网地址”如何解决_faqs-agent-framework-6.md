# 小艺开放平台云插件调用云函数报错"域名只支持HTTPS和WSS协议，且须为公网地址"如何解决

## 问题现象

1. 小艺开放平台中使用云插件调用云函数报错"域名只支持HTTPS和WSS协议，且须为公网地址"，域名可通过apifox测试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/Z_oofk1iRhWYUZ826Y_qAw/zh-cn_image_0000002628394846.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=44A4D6079230EF19DE87B8878E5E7240ABEAA1CD75C521A9BCBA7DF441AB79FF "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/gJlOmqP4SaKqnYDmQkqD-w/zh-cn_image_0000002628554742.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F569415B80F5A575230A38D3CD964604400084069AE9ED650346833F7CCE452 "点击放大")
2. 小艺开放平台调用云函数，填写URL后报错"域名只支持HTTPS和WSS协议，且须为公网地址"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/SfW2a9qnRQWmC7hr2ol2aA/zh-cn_image_0000002658914067.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21D1597DA4D3934E97C38EAC7731C9CF287E9B0E9F5321703BCAE30641F69E3 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/188oF3PJTCez_m-PvVL7sA/zh-cn_image_0000002658794113.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=6024F6A886FB166C2A2D477AF4518BA3408FA455184AB3D2606C106D0ABE6B10 "点击放大")

## 解决方案

1. 云插件URL是强制匹配，在apifox成功的前提下，URL后面不可以带任何多余字符串，若URL后存在空格，则会报错"域名只支持HTTPS和WSS协议，且须为公网地址"，删除URL路径中空格后正常请求云函数： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/b8yTBKNzQiGTk3mXcrSEow/zh-cn_image_0000002628394848.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=B71E0609DE29E98031D82E89EED4FEBF14043A0FB6CA11E8B9EC0D6514062065 "点击放大")

2. API URL地址和工具路径拼起来需要是一个完整的API地址，同时也是要跟最终需要的函数地址相同，正确填写URL后可正常调用云函数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/YCmIL_hDSBCmqf2nxOyyYg/zh-cn_image_0000002628554744.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=520ACDF86ADAF1C45C7A1B248515150B8504536D080EBCEFA5AF6338D2AD9936 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/a1fGxdAFR_y0QlNBMo1-XA/zh-cn_image_0000002658914069.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=4442619CBB6087C3A3631A2633B75C1A90AF467734238B45EF22034678A1E885 "点击放大")

