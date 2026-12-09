# 华为运动健康服务中的基础运动健康数据是否包含血糖数据

## 问题现象

应用接入运动健康服务后，在后台健康数据中未看到血糖数据的选项，官方基础运动健康数据介绍也未包含血糖数据，目前应用是否支持将血糖数据上传至华为健康？

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/WhMoTl8ERISkzCNVlW8Ckg/zh-cn_image_0000002628394738.png?HW-CC-KV=V1&HW-CC-Date=20261209T083833Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D511B689B0EEC641A34CED4BF897D83A1DAAF6C582A978E97533006C1C98E9E "点击放大")

## 解决方案

Health Service Kit具体规格参考官网[数据开放总览](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/health-permission-description)，目前支持获取血糖数据。建议通过云端接入方式（REST API），开发者使用REST API接入Health Service Kit数据平台，应用可以获取用户对数据的单独授权，读写运动健康数据，支持HarmonyOS应用获取血糖，具体参考[云端开放数据类型](https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/data_description-0000001467889369#section5411841962)。

