# 小艺开放平台云插件调用云函数报错"域名只支持HTTPS和WSS协议，且须为公网地址"如何解决

## 问题现象

1. 小艺开放平台中使用云插件调用云函数报错"域名只支持HTTPS和WSS协议，且须为公网地址"，域名可通过apifox测试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/Z_oofk1iRhWYUZ826Y_qAw/zh-cn_image_0000002628394846.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=2917539987924E41A49D45FA9F013E4A758B3537CC74CAA222F264F808D4CBC8 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/gJlOmqP4SaKqnYDmQkqD-w/zh-cn_image_0000002628554742.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=87E168C70B7E5B10F03619649E68066C797D2183704D8AC813F844BDB0B67366 "点击放大")
2. 小艺开放平台调用云函数，填写URL后报错"域名只支持HTTPS和WSS协议，且须为公网地址"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/SfW2a9qnRQWmC7hr2ol2aA/zh-cn_image_0000002658914067.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=09D925F00F4A1B015F492BB12E8538B3FE3A70708C0C50456B6446F8A2791EEB "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/188oF3PJTCez_m-PvVL7sA/zh-cn_image_0000002658794113.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=79812CF666DDC95F06F830B45469F60B0CC3CB905B436F7387ACDCAF2D9461CD "点击放大")

## 解决方案

1. 云插件URL是强制匹配，在apifox成功的前提下，URL后面不可以带任何多余字符串，若URL后存在空格，则会报错"域名只支持HTTPS和WSS协议，且须为公网地址"，删除URL路径中空格后正常请求云函数： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/b8yTBKNzQiGTk3mXcrSEow/zh-cn_image_0000002628394848.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BC5EBD9B6CDA7BD68A18536347FC875BA803279FF571C814A28C0DC08C9D0A2 "点击放大")

2. API URL地址和工具路径拼起来需要是一个完整的API地址，同时也是要跟最终需要的函数地址相同，正确填写URL后可正常调用云函数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/YCmIL_hDSBCmqf2nxOyyYg/zh-cn_image_0000002628554744.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=C81D94AC48726387C68D73C1233F060CF901360E47646BE50B1FD1BFCDC14477 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/a1fGxdAFR_y0QlNBMo1-XA/zh-cn_image_0000002658914069.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=13A532963966A027420A960EF6E5C8D115A3739E65CEAF1269E0BA10C98DA35F "点击放大")

