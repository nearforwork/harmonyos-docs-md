# 应用市场提交版本时报错，软件包中含有不允许使用的权限，怎么定位

## 问题现象

应用市场提交版本时报错"软件包中含有不允许使用的权限"，如何获知是什么权限有问题？

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/YqHKO0kUSgSiFSiUq0kohg/zh-cn_image_0000002628554524.png?HW-CC-KV=V1&HW-CC-Date=20261225T062445Z&HW-CC-Expire=31536000000&HW-CC-Sign=89B7C62F83D0FD9EF247C9A61A4169D23610BBA45F820C70A4C10A5D2E40F449 "点击放大")

## 背景知识

开发者[上传软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-atomic-upload-pkg-0000002293811142)时，HarmonyOS 开发者中心会对上传的包进行基础合法检测并展示检测结果。

## 问题定位

开发者可通过软件包管理页面，点击**报告**，查询详细的检测报告。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/zuteC2Z1QnK3zF6DtUjW2A/zh-cn_image_0000002658913843.png?HW-CC-KV=V1&HW-CC-Date=20261225T062445Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBEFB04CEBB2516EDAFF27B805BE75DFB205495D632BBBD975B6F83E5FAD063B "点击放大")

在检测结果页面，鼠标放置或点击修改意见一栏，即可看到详细的修改意见。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/Ni0341Q3TGaGM5CmJn7L3Q/zh-cn_image_0000002658793901.png?HW-CC-KV=V1&HW-CC-Date=20261225T062445Z&HW-CC-Expire=31536000000&HW-CC-Sign=0565C7BC65ED1DE1BAAAE434094E5F0149C1D474D71BE4449B5CC67D32EB3C50 "点击放大")

## 分析结论

元服务软件包审核，扫描出权限ohos.permission.APP_TRACKING_CONSENT不允许使用。

## 修改建议

项目工程中移除权限ohos.permission.APP_TRACKING_CONSENT。

