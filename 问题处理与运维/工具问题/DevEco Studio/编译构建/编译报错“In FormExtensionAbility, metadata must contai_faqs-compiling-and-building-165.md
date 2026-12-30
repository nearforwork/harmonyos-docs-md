# 编译报错"In FormExtensionAbility, metadata must contain an object with its name set to 'ohos.extension.form' and resource set to a second-level resource reference."

**错误描述**

在FormExtensionAbility中，metadata必须包含一个对象，名称设置为"ohos.extension.form"，资源设置为二级资源引用。

**可能原因**

module.json5中type为form的ExtensionAbility中的metadata缺少name为ohos.extension.form的对象值，或者缺少resource字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/VWj7kBz2RF6UPh8ZixY2Bg/zh-cn_image_0000002624478648.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=61A7071EB02780E66C5B39A5A61599B6F52ADAF6B15A42B1A3B649FB9E00BF6E)

**解决措施**

在module.json5中type为form的ExtensionAbility中增加metadata字段，补充一个name为"ohos.extension.form"的对象值，并配置对应的resource值，具体配置方式参考[配置ArkTS卡片的配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-configuration)。

