# ohpm-repo remove_instance

删除本机实例信息。

## 前提条件

* 已成功执行[start 命令](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo-start)或者[restart 命令](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo-restart)，ohpm-repo服务启动成功。
* 数据存储db模块的类型必须为mysql，文件存储store模块的类型必须为sftp或custom。

## 命令格式

```screen
ohpm-repo remove_instance
```

## 功能描述

该命令会停止当前运行的ohpm-repo服务，同时删除本机在mysql和sftp中的实例信息。命令要求数据存储db模块必须使用mysql，文件存储store模块必须使用sftp或custom。

## 示例

执行以下命令：

```screen
ohpm-repo remove_instance
```

结果示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/1qVyI0hCRUCQ_ZLYkeHTAA/zh-cn_image_0000002793023542.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CF4BEFB8E25011AD72685C85E192F7F1A9118FFC1DA2EF3BD1440038CC387E0 "点击放大")

