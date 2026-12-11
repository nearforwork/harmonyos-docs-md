# 如何获取应用打印的hilog日志到本地查看

## 问题现象

hilog日志如何导出到本地？

## 解决方案

hilog日志导出到本地有2种方案：

1. hdc shell hilog > 导出的文件地址。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/HRQlY1CwTB6PHN6rypwKqw/zh-cn_image_0000002628554934.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA1C63D871ABC6ACEF19D89740E8CA2F44E202B8C2B700204AAC7D475521D3EC "点击放大")

2. 通过hdc file recv /data/log/hilog获取。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/KRMZ3tjsSemabqJGj3X5jw/zh-cn_image_0000002628395034.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=819A2E630C6DAA5039D05DD343F942340227891B880F4F3C57E5D57759D87496 "点击放大")

