# 无权限签署华为开发者服务协议

## 问题现象

在华为HarmonyOS 开发者中心平台签署《关于HarmonyOS 开发者中心与隐私的声明》时，勾选"我已阅读并同意"选项后，按钮呈灰色不可点击状态。页面提示："请联系您所在团队的账号持有者或者有法务权限的管理员签署协议"。

## 解决方案

当前账号角色没有协议签署权限。根据HarmonyOS 开发者中心平台权限规则，只有"账号持有者"或"法务"角色可以签署《关于HarmonyOS 开发者中心与隐私的声明》。参考文档：[角色与权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-rolepermission-0000002271930352)。

查看当前账号角色与权限：HarmonyOS 开发者中心后台-用户与访问-个人信息-角色管理-查看权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/4gnvdtcdRheitNX8RkOe-w/zh-cn_image_0000002658793995.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=739E6F4D9EBF0DF9ECC183826584E3BF79D8A614F45C84022BE4A51A142F3393 "点击放大")

