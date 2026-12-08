# 应用数据备份恢复验证指导

为方便开发者验证[应用接入数据备份恢复](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-extension)结果，此篇指南介绍了在鸿蒙设备上通过数据克隆应用触发数据备份恢复，以及常见问题说明。

## 环境准备

* 调试设备：两部鸿蒙设备，系统版本在HarmonyOS 6.0.0.115及以上，数据克隆版本在6.0.0.516及以上。
* 安装应用：两部设备都要安装待测试应用。

## 触发数据备份恢复

1. 打开数据克隆应用，一部设备选择"这是新设备"，作为数据恢复侧，另一部设备选择"这是旧设备"，作为数据备份侧，按照提示连接两部设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/IL_6ABHXSsuFfjJQeL91zg/zh-cn_image_0000002801307248.png?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=729AD260132DF0491BFD8748E8BFB2395F9F07920F8C8B5D9FEEADC8A138ECE0)
2. 在选择数据页面，点击应用及数据，勾选待测试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/wd4LDkdyQzyKfKr-04qVvg/zh-cn_image_0000002801147302.png?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FCC0DFEFAB3B6D8347E771D6BE013EE3AA322E74848A162CCA90D0D9B587FB4)
3. 等待备份恢复完成，根据备份恢复结果，并结合日志分析备份和恢复流程是否正常。

## 常见问题说明

### 在"应用及数据"页面没有找到待测试应用

**问题现象**

在"应用及数据"页面勾选应用时，找不到待测试应用。

**可能原因**

备份侧设备没有安装待测试应用。

**解决措施**

在备份侧设备安装待测试应用。

### 迁移结果显示"仅克隆应用，不迁移数据"

**问题现象**

克隆结束后，迁移结果显示"仅克隆应用，不迁移数据"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/srOVstjaTduFthnGw_iQdQ/zh-cn_image_0000002829707161.png?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C37BDD69C0CB9245F5487C593D4916FFC578DE90DC69BA1597C106A1D7127FE)

**可能原因**

onBackup/onBackupEx未按照规范实现。

**解决措施**

请排查是否符合[应用接入数据备份恢复](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-extension)规范，并结合日志分析onBackup/onBackupEx执行流程。

### 迁移结果显示"应用数据恢复失败"

**问题现象**

克隆结束后，迁移结果显示"应用数据恢复失败"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/knFSi_nKSGqffYqo1br_pA/zh-cn_image_0000002829747101.png?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=30762DA781EB45C26E0B70BC1F5F6EC05E4EA4BA94997E4EA72690A363C4086E)

**可能原因**

1. 恢复侧设备未安装待测试应用。

2. onRestore/onRestoreEx未按照规范实现。

**解决措施**

1. 在恢复侧设备安装待测试应用。

2. 请排查是否符合[应用接入数据备份恢复](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-extension)规范，并结合日志分析onRestore/onRestoreEx执行流程。

