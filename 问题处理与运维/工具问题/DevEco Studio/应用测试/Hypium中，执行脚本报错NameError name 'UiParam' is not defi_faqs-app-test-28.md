# Hypium中，执行脚本报错NameError: name 'UiParam' is not defined如何解决

## 问题现象

使用driver.swipe(direction=UiParam.UP)方法执行上滑操作时，报错NameError: name 'UiParam' is not defined。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/ZBoYgtqOQL2J48yqitBoAQ/zh-cn_image_0000002628569514.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AE17E0E51F7CAEE762AB0626986BF37F44108852AB90B48F481B1BFFE7B4F24 "点击放大")

## 解决方案

1. 根据报错提示找到相关代码行，将鼠标光标移动到有波浪线报错的位置，会弹出如下提示：![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/vcPH3Y1DTzeUie4FkU09Xw/zh-cn_image_0000002658928837.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1424F64014A386748F659D2935F2DE60B7D9C731192F674D4BF4C875320B1FB)
2. 点击导入'hypium.model.UiParam'，此时查看代码页面顶端，自动导入了相关模块，如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/uNiInACQTNS_QejXd3XDgA/zh-cn_image_0000002628409624.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF6267D208CE099343C3C029EAADA8626CF1D642977FB1FB14324E8EF443CA70)

## 总结

当出现NameError: name 'XXX' is not defined，都可以尝试使用此方式导入相关模块来进行方法调用。

