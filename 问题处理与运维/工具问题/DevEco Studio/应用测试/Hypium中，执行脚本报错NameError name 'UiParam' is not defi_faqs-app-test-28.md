# Hypium中，执行脚本报错NameError: name 'UiParam' is not defined如何解决

## 问题现象

使用driver.swipe(direction=UiParam.UP)方法执行上滑操作时，报错NameError: name 'UiParam' is not defined。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/ZBoYgtqOQL2J48yqitBoAQ/zh-cn_image_0000002628569514.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=587B1193997D1828933AE401DC01DEDA172E082CEDE29935B22D761C0FBA77BE "点击放大")

## 解决方案

1. 根据报错提示找到相关代码行，将鼠标光标移动到有波浪线报错的位置，会弹出如下提示：![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/vcPH3Y1DTzeUie4FkU09Xw/zh-cn_image_0000002658928837.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D3D342C6B04B61629711A4EC1105ADAF7ED354227E435D67F1E4C159CAF6609)
2. 点击导入'hypium.model.UiParam'，此时查看代码页面顶端，自动导入了相关模块，如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/uNiInACQTNS_QejXd3XDgA/zh-cn_image_0000002628409624.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBA14249D1B23619E58EB40B59A191E0A48A5D27F8A7C8831D9B764E694C028C)

## 总结

当出现NameError: name 'XXX' is not defined，都可以尝试使用此方式导入相关模块来进行方法调用。

