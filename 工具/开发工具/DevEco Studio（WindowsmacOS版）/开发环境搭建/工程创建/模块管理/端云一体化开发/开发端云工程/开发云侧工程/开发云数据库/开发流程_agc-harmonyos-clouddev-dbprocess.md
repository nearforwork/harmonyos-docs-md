# 开发流程

|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|云数据库是一款端云协同的数据库产品，提供端云数据的协同管理、统一的数据模型和丰富的数据管理API接口等能力。云数据库采用基于对象模型的数据存储结构。 * 数据以对象（Object）的形式存储在不同的存储区中，每一个对象，都是一条完整的数据记录。 * 对象类型（ObjectType）用于定义存储对象的集合，不同的对象类型对应的不同数据结构。 * 存储区（Zone）是一个独立的数据存储区域，每个存储区拥有完全相同的对象类型定义。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/lxeGZyaRToSKE1DxxQTy1w/zh-cn_image_0000002314532349.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=810613595379E02687CC7E5B73F1CBF60949F28293B8BA7B1234B7544DBBBB43 "单击放大")|

您可以使用DevEco Studio在端云一体化云侧工程下开发云数据库，总体流程如下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/Ya_C9V8tRreSkpJhCu5qUA/zh-cn_image_0000002314347097.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=063B33D30C9560FF933DA9C92C2BCAE79097AB8748E518BA9299A03B93627968 "单击放大")

1. [创建对象类型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-objecttype)：创建一个用于存储数据条目的对象类型。
2. [添加数据条目](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-dataentry)：在刚刚创建的对象类型内添加一条条数据，并配置数据所在的存储区。
3. [部署云数据库](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploydatabase)：数据成功添加后，您可以直接将该数据部署至HarmonyOS 开发者中心。您也可以等所有对象类型和数据条目开发完成后，再统一批量部署到HarmonyOS 开发者中心。

