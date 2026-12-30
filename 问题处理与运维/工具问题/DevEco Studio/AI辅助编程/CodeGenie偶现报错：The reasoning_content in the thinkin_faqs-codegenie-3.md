# CodeGenie偶现报错：The reasoning_content in the thinking mode must be passed back to the API.

**问题现象**

DevEco Studio 6.1.0 Release（6.1.0.850）及以上版本，在CodeGenie中通过URL方式配置deepseek-v4模型后，过程中界面提示"The reasoning_content in the thinking mode must be passed back to the API."。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/uVUDTN2wQvGdmJkGjTEneg/zh-cn_image_0000002624478830.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=00C605CD55A5BCB9E6431273C1DD8AEE97409EBBD8146107463FFFA52C36CB64 "点击放大")

**解决措施**

使用Service Provider（服务提供商）方式配置模型，并在使用过程中打开深度思考。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/Y6HldpvjR5-m1afD2iISqw/zh-cn_image_0000002654798195.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF721E76E442265B55505ADC2D58A6C488F8AF4B9B8FBABBDFC54ECC251B4B02 "点击放大")

