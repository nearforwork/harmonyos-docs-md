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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/7GtBnD3HT_qCV6m2vigA0g/zh-cn_image_0000002793023542.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2841E0F49CB3DBD1E694E4BE827488F0EC210CFCE65EB7F8ACFA8D7A5BDBDE0 "单击放大")

