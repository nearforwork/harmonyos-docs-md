# CodeGenie偶现报错：The reasoning_content in the thinking mode must be passed back to the API.

**问题现象**

DevEco Studio 6.1.0 Release（6.1.0.850）及以上版本，在CodeGenie中通过URL方式配置deepseek-v4模型后，过程中界面提示"The reasoning_content in the thinking mode must be passed back to the API."。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/uVUDTN2wQvGdmJkGjTEneg/zh-cn_image_0000002624478830.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D82F1DCF1E95918C1FDC929F264EAEE6F7424E3FD3F0DBDE92BC24A99B512B1 "点击放大")

**解决措施**

使用Service Provider（服务提供商）方式配置模型，并在使用过程中打开深度思考。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/Y6HldpvjR5-m1afD2iISqw/zh-cn_image_0000002654798195.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E203000E16762A0BD3C0C0AB73E07E292E84781439C4B1EE51C8FF3C92284FB1 "点击放大")

