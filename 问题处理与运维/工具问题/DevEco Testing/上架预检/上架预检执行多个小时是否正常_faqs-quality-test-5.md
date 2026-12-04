# 上架预检执行多个小时是否正常

## 问题现象

DevEco Testing执行上架预检，执行多个小时还没结束，是否正常？

## 解决方案

上架预检任务模式分为自定义预检和综合预检。

1. 自定义预检：可使用默认配置项，也可以自行配置时长，然后根据选择时长可以估算大概时长。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/wrbG46FNQG2xQxXKpDY_OQ/zh-cn_image_0000002658922471.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=096A06D2F45E3AF21D94ABFCA96A9328D1DE2EAECAF9474DBCA21B830DB7AEB1 "点击放大")

2. 综合预检：综合预检的测试时长是系统配置好的，会跟随应用市场的推荐策略而更新。各检测项测试时长可参考：**上架预检->应用上架预检->测试指南** （文档可能会更新，以当前版本为准）。根据测试指南中的各项检测时间估算大概时长。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/M1rYUIzpRvurBWAAh00O6Q/zh-cn_image_0000002658802523.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C9EA3F4BA57F282CE35AE755CD5495BA574DF551426669759B69B7F681C9417 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/XFVJca1vQkKvdglGt1F38A/zh-cn_image_0000002628403254.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=79626D02EDC4487E4C49785302EAAF361920162B06441BF1FB50DFC709D52DB5 "点击放大")

综上所述，执行多个小时属于正常情况。

