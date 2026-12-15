# 应用数据备份恢复验证指导

为方便开发者验证[应用接入数据备份恢复](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-extension)结果，此篇指南介绍了在鸿蒙设备上通过数据克隆应用触发数据备份恢复，以及常见问题说明。

## 环境准备

* 调试设备：两部鸿蒙设备，系统版本在HarmonyOS 6.0.0.115及以上，数据克隆版本在6.0.0.516及以上。
* 安装应用：两部设备都要安装待测试应用。

## 触发数据备份恢复

1. 打开数据克隆应用，一部设备选择"这是新设备"，作为数据恢复侧，另一部设备选择"这是旧设备"，作为数据备份侧，按照提示连接两部设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/Pfggi6xGRXCoZyU3d9L2dw/zh-cn_image_0000002805985582.png?HW-CC-KV=V1&HW-CC-Date=20261215T061728Z&HW-CC-Expire=31536000000&HW-CC-Sign=88C3E6519784DB93B6BAE42EFC4F052C796E5687425B4346FC41886B406C6621)
2. 在选择数据页面，点击应用及数据，勾选待测试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/0dwqpP54Tt6RK_kDQpmTVg/zh-cn_image_0000002834465265.png?HW-CC-KV=V1&HW-CC-Date=20261215T061728Z&HW-CC-Expire=31536000000&HW-CC-Sign=786A631BF0EBA3FACE20FECC5A47CF2EB1EAD1F3204EAE9FDF66A2D627EEEA8E)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/uZypI_kKROq2tbrJUkG1OA/zh-cn_image_0000002806145516.png?HW-CC-KV=V1&HW-CC-Date=20261215T061728Z&HW-CC-Expire=31536000000&HW-CC-Sign=F449CA29E5F8DF2CBE81C0289048C4DA7397AF130173F351378305788A90E7F8)

**可能原因**

onBackup/onBackupEx未按照规范实现。

**解决措施**

请排查是否符合[应用接入数据备份恢复](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-extension)规范，并结合日志分析onBackup/onBackupEx执行流程。

### 迁移结果显示"应用数据恢复失败"

**问题现象**

克隆结束后，迁移结果显示"应用数据恢复失败"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/LjX34oj2RqiNPpKIPCvxtw/zh-cn_image_0000002834385273.png?HW-CC-KV=V1&HW-CC-Date=20261215T061728Z&HW-CC-Expire=31536000000&HW-CC-Sign=F35A82709CAB3C01FC4456FC18F87BBF77DF970569095776E00B81FFBE590A26)

**可能原因**

1. 恢复侧设备未安装待测试应用。

2. onRestore/onRestoreEx未按照规范实现。

**解决措施**

1. 在恢复侧设备安装待测试应用。

2. 请排查是否符合[应用接入数据备份恢复](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-backup-extension)规范，并结合日志分析onRestore/onRestoreEx执行流程。

