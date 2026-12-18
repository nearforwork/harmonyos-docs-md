# 编译报错"There are some dependency names that are inconsistent with the actual package names"

**错误描述**

依赖名称与包名称不匹配。

**可能原因**

依赖名称与依赖包中oh-package.json5文件的name字段不一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/6aTS5YrnQbKzTXR8SOnxqQ/zh-cn_image_0000002654797987.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=080E70D0453D450A8F49B2810265E643A4FDE98B608492A43BAB65222A8E3AD6)

**解决措施**

将依赖名修改为依赖包在oh-package.json5中定义的name。

