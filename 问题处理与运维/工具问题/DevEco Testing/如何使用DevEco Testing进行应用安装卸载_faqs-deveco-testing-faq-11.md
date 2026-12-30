# 如何使用DevEco Testing进行应用安装/卸载

## 问题现象

DevEco Testing安装应用支持哪些种类的安装包？如何进行应用安装/卸载？

## 背景知识

DevEco Testing是一款专项集成测试工具，提供了多项测试能力。DevEco Testing将测试能力以测试服务卡片的形式呈现给用户，无需复杂的配置，即可一键执行测试任务，同时提供了测试报告和分析，辅助开发者发现应用和产品问题，提升应用质量。

## 解决方案

DevEco Testing目前支持安装hap、zip类型的[调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-cert-0000002283256797)签名安装包。

1. 应用安装：
   * 连接设备，DevEco Testing选择实用工具-设备投屏。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/GqZ5OgBSRO6dWZlb6zQqqQ/zh-cn_image_0000002628404180.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4276AD39370A9794CD7BEC408C15635CD98073CDD78DB90A3405C7F2BDAB115 "点击放大")

   * 点击开始投屏，然后工具栏点击安装应用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/bXCAy5N5Q46X3_ATElm-RA/zh-cn_image_0000002628564082.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=D694C86F0E376985D9FE9ADFC05E8D4972CB172404C8A865A9827D618FE9A321 "点击放大")

   * 本地文件路径点击选择，弹框可选择应用包的类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/NWAb0QE1RouhbQ2XmPMQiA/zh-cn_image_0000002658923393.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=2262364880ED66B3A9A1EAE60FC44E64578CF87D36247F5578F36DF66DBB50BB "点击放大")

   * 选择安装包，点击确定，执行日志可以看到安装成功，如果安装失败，可以看到报错信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/ADDn4uCBQW--mLCvQW6DPA/zh-cn_image_0000002658803445.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E52CCA5D2D2E3EADEE82A15B864EB9E86E36EBC412D42283DEB02EEA1BD310A "点击放大")

2. 应用卸载：
   * 连接设备，DevEco Testing选择实用工具-设备投屏，工具栏点击卸载应用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/hHOS9C-LSOCiYNdhSAyFvQ/zh-cn_image_0000002628404182.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=94010FDAD4159D749FFEA597AFBB43B84F56DEE34647F9FF13551B3DDB9D25FB "点击放大")

   * 下拉框选择对应的应用，点击确定。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/nDPRINfVRECkI8gYAte-fA/zh-cn_image_0000002628564084.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=283678020B3E5DF944BE531BE9E0B3560B5D477EF26E75F52B5EBD7919B3D090 "点击放大")

   * 弹出的对话框，点击确定卸载。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/XzbqfuczSoCecteLDRyKxg/zh-cn_image_0000002658923397.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=77125C6C99AC02FAEA130F022B99DF31A9B5466CEF06AC75C0042D3CEDC7DAF0 "点击放大")

   * toast提示应用卸载成功。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/h8O_wWILRvW-X-SqZiH5dA/zh-cn_image_0000002658803447.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=45F95494F219C3478D14A390D76EF77D7DDB5D28648B3C6BDC33D2F0E8B0B8CD "点击放大")

## 常见FAQ

Q：DevEco Testing是否支持安装.app类型的安装包？

A：DevEco Testing暂不支持安装.app类型的安装包。

Q：DevEco Testing如何安装多包？

A：将hap、hsp包打包成zip格式文件，安装应用时文件类型选择*.zip，即可安装。
