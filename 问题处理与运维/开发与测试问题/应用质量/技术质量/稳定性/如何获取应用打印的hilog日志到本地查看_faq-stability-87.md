# 如何获取应用打印的hilog日志到本地查看

## 问题现象

hilog日志如何导出到本地？

## 解决方案

hilog日志导出到本地有2种方案：

1. hdc shell hilog > 导出的文件地址。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/HRQlY1CwTB6PHN6rypwKqw/zh-cn_image_0000002628554934.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CD4EC4D6106B47BDC83501640A97625E53BD2CB17A9D815A99EE88E05E3F8D0 "点击放大")

2. 通过hdc file recv /data/log/hilog获取。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/KRMZ3tjsSemabqJGj3X5jw/zh-cn_image_0000002628395034.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED2A46AD3F10C9EB769BC0CF3467753DA7003D3AAA49073F73580A56EFDC094F "点击放大")

