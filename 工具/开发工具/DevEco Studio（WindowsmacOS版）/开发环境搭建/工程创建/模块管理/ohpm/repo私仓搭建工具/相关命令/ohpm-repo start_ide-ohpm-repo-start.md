# ohpm-repo start

启动ohpm-repo服务。

## 前提条件

已成功执行[install命令](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo-install)，并按要求刷新环境变量。

## 命令格式

```screen
ohpm-repo start 
```

## 功能描述

用于启动ohpm-repo服务，创建一个ohpm-repo实例。
> 说明
>
> 启动时将ohpm-repo服务的pid存放到<deploy_root>/runtime/.pid文件中，其中<deploy_root>为[ohpm-repo私仓部署目录](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo-configuration#section77641227123)。

## 示例

执行以下命令：

```screen
ohpm-repo start
```

结果示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/95_TX52DRDqIVyfwz6EDCg/zh-cn_image_0000002821823641.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=2178A751DDC7C0744F8EBCAC5E49FB48588B5188619D96F72565A16CCC9321B8 "单击放大")

