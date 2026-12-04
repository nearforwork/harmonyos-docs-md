# Hypium中，执行脚本报错NameError: name 'UiParam' is not defined如何解决

## 问题现象

使用driver.swipe(direction=UiParam.UP)方法执行上滑操作时，报错NameError: name 'UiParam' is not defined。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/ZBoYgtqOQL2J48yqitBoAQ/zh-cn_image_0000002628569514.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DF97238295A93C7EEC009E6E9322B1BF83E2E5FEE268717E9A7B6E4301A7D77 "点击放大")

## 解决方案

1. 根据报错提示找到相关代码行，将鼠标光标移动到有波浪线报错的位置，会弹出如下提示：![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/vcPH3Y1DTzeUie4FkU09Xw/zh-cn_image_0000002658928837.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=92E5D377F6F4B217F6C33B19EFF6921FD732F307126F29AAEE8B07E3BD458BB6)
2. 点击导入'hypium.model.UiParam'，此时查看代码页面顶端，自动导入了相关模块，如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/uNiInACQTNS_QejXd3XDgA/zh-cn_image_0000002628409624.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF1CB59F2101333BEA36CE11B9FFA8DE688FF22357FD8C8418A9EBA7AAE649BE)

## 总结

当出现NameError: name 'XXX' is not defined，都可以尝试使用此方式导入相关模块来进行方法调用。

