# 如何获取应用打印的hilog日志到本地查看

## 问题现象

hilog日志如何导出到本地？

## 解决方案

hilog日志导出到本地有2种方案：

1. hdc shell hilog > 导出的文件地址。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/HRQlY1CwTB6PHN6rypwKqw/zh-cn_image_0000002628554934.png?HW-CC-KV=V1&HW-CC-Date=20261224T071150Z&HW-CC-Expire=31536000000&HW-CC-Sign=95533D4D701E3B6DFC063B22E1B906BE103E4B13482757F9F5833BB8CC7AEE45 "点击放大")

2. 通过hdc file recv /data/log/hilog获取。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/KRMZ3tjsSemabqJGj3X5jw/zh-cn_image_0000002628395034.png?HW-CC-KV=V1&HW-CC-Date=20261224T071150Z&HW-CC-Expire=31536000000&HW-CC-Sign=228CFACDFC31134933872E29BB3CD1BE25B6EE37598E46BC9AA0704F11D80DEC "点击放大")

