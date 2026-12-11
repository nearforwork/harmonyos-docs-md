# 如何解决DevEco Studio编译hsp和闭源har包的时候，生成声明文件时emit的耗时过长导致编译慢的问题

> 说明
>
> 注：此方法为临时规避方案，后续将修复该问题，建议仅在阻塞时使用。

用于减少编译HSP和闭源HAR包时生成声明文件的耗时。

修改 ets_checker.js 文件（文件路径：SDK路径\default\base\ets\build-tools\ets-loader\lib\ets_checker.js），编辑 processBuildHap 函数。

1. 生成 sourceFile，在遍历文件时生成声明文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/EwYHpcZ6QRCUKBbLKdyO3Q/zh-cn_image_0000002654797893.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=F826181E7A54F4FAAB0DA5F6A94823110321256D13742836421E9F32A8F6528A "点击放大")

2. 修改 getEmitOutput 函数，将其改为 getFileEmitOutput 函数，以获取声明文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/ArX8QtT5SPCrxEBh04s0Kw/zh-cn_image_0000002624638440.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=E77D7CAA6FE921EE957F15C07C2328CF5CEC74419D24ED8431A543C4CB6B2CE3 "点击放大")

