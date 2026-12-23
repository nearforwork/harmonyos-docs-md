# 变更说明

## 5.0.5.315至5.0.7.100

### 编译构建对签名配置的name字段增加非空字符串校验

升级到DevEco Studio 5.0.2 Beta1（5.0.7.100）及以上版本，工程级build-profile.json5文件中signingConfigs下的name字段不允许为空字符串。

**变更影响**

如果历史工程的工程级build-profile.json5文件中signingConfigs下的name字段为空字符串，编译时会报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/KIHFpTiPRNKCQrZ47A1Ndg/zh-cn_image_0000002336615601.png?HW-CC-KV=V1&HW-CC-Date=20261223T083631Z&HW-CC-Expire=31536000000&HW-CC-Sign=597F42E1BC2EEB5764663044D2396122F0048AECD24536B5AAC0A6708D19526C)

**适配指导**

将signingConfigs下的name字段配置为非空字符串。

