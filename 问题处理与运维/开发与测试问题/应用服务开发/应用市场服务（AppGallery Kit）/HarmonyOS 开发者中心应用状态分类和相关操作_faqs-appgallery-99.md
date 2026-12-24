# HarmonyOS 开发者中心应用状态分类和相关操作

## 问题现象

在HarmonyOS 开发者中心创建的应用，有哪几种状态，都可以进行什么操作？

## 解决方案

应用状态涵盖应用信息和版本信息，分为以下几种：

1. 准备提交：创建完的应用在未提交审核时状态为"准备提交"，"准备提交"状态一般也称为草稿态；草稿态的应用可以编辑，但是不能删除。如在应用信息下面修改支持的设备类型，修改应用名称和语言；在版本信息下面修改应用介绍，更换发布素材等。"准备提交"的应用状态标识如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/o3lDEjs-RJmZLX3UIFObKg/zh-cn_image_0000002709670597.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=037FD6847DB3543D0406877F87FFC63371224DF82F6C2C6D1CB2D036EDB9A3B0)

2. 正在审核：完成应用信息和版本信息填写后，可以提交应用审核，此时应用状态为"正在审核"，"正在审核"状态的应用的无法编辑，如果需要修改应用信息或版本信息，可以撤销审核后再编辑。"正在审核"的应用状态标识如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/vHljqyhsR9qwQwGZ2xUlJw/zh-cn_image_0000002679830918.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=E04156C95F116FFEC3B9E897302721E5BE4E9F4E91F80EAFBC913D730CD2BD2B)

3. 待修改：应用提交审核被驳回后，应用状态为"待修改"，"待修改"状态的应用可以编辑，但是不能删除。需要根据审核意见完成修改后重新提交审核。"待修改"的应用状态标识如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/uOAv6AOkQUa4SdTz2G34jg/zh-cn_image_0000002679990784.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0835970E5E87AEC5647BD4B3EFC7527827595EC6C77E78D970F295A05050846)

4. 待上架：如果应用提交审核时[设置了上架时间](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-review-time-0000002293233458)，审核通过时未到达上架时间，应用状态为"待上架"，"待上架"状态的应用无法编辑应用信息和版本信息，但可以编辑上架时间或者[手动发布待上架的应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-review-time-0000002293233458#section0726113812279)。"待修改"的应用状态标识如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/UL8jxWQCQxCIwIvtSbYxBg/zh-cn_image_0000002679990786.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=3908F355ED833D00D2A45B444C2C4EFDDB3A8607FAD59A57B26E9651C8904510)
5. 已上架：如果提交审核时上架时间选择的"审核通过立即上架"，或者"待上架"的应用已经达到了上架时间，审核通过后应用状态为"已上架"。"已上架"状态的应用的无法编辑，如果需要修改应用信息或版本信息，可以下架后再编辑。"已上架"的应用状态标识如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/Z1aK0F8QQAicvh_m3Zceog/zh-cn_image_0000002709670599.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=D305D692A4D095F346342DE3F41AC1740546F109939C86678D9EF4A831E99174)

6. 已撤销上架：应用处于"待上架"状态时，如果不想再上架该应用，可以点击"撤销上架"，撤销上架操作不需要人工审核，撤销上架后应用状态为"已撤销上架"，"已撤销上架"状态应用可以编辑后重新上架。"已撤销上架"的应用状态标识如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/pUjx564VQQK_T-6MITNKQg/zh-cn_image_0000002709670601.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=51407AF2BFEA1B69277A715CDA2CB7F43C36CE87B512DBC90D3F958D8687D37D)

7. 下架处理中：处于"已上架"状态的应用可以选择申请下架，申请下架需要审核，此时应用状态为"下架处理中"，"下架处理中"的应用在等待审核过程中，还可以选择[撤销下架申请](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-remove-0000002274058145#section7906639512)。"下架处理中"的应用状态标识如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/KpGkH7wYRpGc2RjU-bKuXw/zh-cn_image_0000002679830920.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD118983059EAB9C7C3A6CF75CB038529E60636DB6762D18B94B3A8DD440BB17)
8. 被开发者下架：申请下架的应用审核通过后，应用状态将变为"被开发者下架"。下架的应用可以编辑信息后重新提交上架。"被开发者下架"的应用状态标识如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/arQCCUUaTWStGHy4AgN5vg/zh-cn_image_0000002709550749.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD9E4C08E34227897EDB63263D403904020A1E2E412A240BC414F522855A5EEF)

9. 被下架：应用上架后如果华为应用市场发现应用存在恶意违规情况，会发起应用下架操作，下架成功后应用状态为"被下架"，"被下架"的应用状态标识如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/-6F8OUFZQ42EiVrD-YgsDg/zh-cn_image_0000002679990788.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B4FEDE515BF3B802B6201A2FDC9D0EADD62B90D1019CDCDA3981BE319DB738)

## 总结

已上架状态的应用无法直接删除，需先申请下架，待应用变为"被开发者下架"状态后方可执行删除操作。审核中和已上架的应用信息和版本信息无法编辑，如果需要编辑可以通过[升级版本](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-upgrade-0000002236494386)或[更新应用信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-update-0000002271413697)的方式更新。

