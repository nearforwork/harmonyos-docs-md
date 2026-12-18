# CodeGenie偶现报错：The reasoning_content in the thinking mode must be passed back to the API.

**问题现象**

DevEco Studio 6.1.0 Release（6.1.0.850）及以上版本，在CodeGenie中通过URL方式配置deepseek-v4模型后，过程中界面提示"The reasoning_content in the thinking mode must be passed back to the API."。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/uVUDTN2wQvGdmJkGjTEneg/zh-cn_image_0000002624478830.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=D37A47A51FCAA31B92660BD0767073A9F14813C1282D77C86D9E51A78D4EB66B "点击放大")

**解决措施**

使用Service Provider（服务提供商）方式配置模型，并在使用过程中打开深度思考。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/Y6HldpvjR5-m1afD2iISqw/zh-cn_image_0000002654798195.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF476C840C736D58B26810F1460FB15ACDA6A7E8C25943D95009642B18CED7A9 "点击放大")

