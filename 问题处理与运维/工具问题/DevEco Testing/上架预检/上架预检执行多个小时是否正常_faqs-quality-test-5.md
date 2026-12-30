# 上架预检执行多个小时是否正常

## 问题现象

DevEco Testing执行上架预检，执行多个小时还没结束，是否正常？

## 解决方案

上架预检任务模式分为自定义预检和综合预检。

1. 自定义预检：可使用默认配置项，也可以自行配置时长，然后根据选择时长可以估算大概时长。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/wrbG46FNQG2xQxXKpDY_OQ/zh-cn_image_0000002658922471.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF4AEF2F9003CACDC88A79E8BABE9B0DC0641D2F90DEDAD7D46033457406D8D4 "点击放大")

2. 综合预检：综合预检的测试时长是系统配置好的，会跟随应用市场的推荐策略而更新。各检测项测试时长可参考：**上架预检->应用上架预检->测试指南** （文档可能会更新，以当前版本为准）。根据测试指南中的各项检测时间估算大概时长。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/M1rYUIzpRvurBWAAh00O6Q/zh-cn_image_0000002658802523.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF905B7ECCDAB152CFE916ECCF4F42544CEB75331DC49ECFA1C945773D2689C6 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/XFVJca1vQkKvdglGt1F38A/zh-cn_image_0000002628403254.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B007D4444907032900DFBE2368C0CDD6B826D8523083B11483F6EAF037AC163 "点击放大")

综上所述，执行多个小时属于正常情况。

