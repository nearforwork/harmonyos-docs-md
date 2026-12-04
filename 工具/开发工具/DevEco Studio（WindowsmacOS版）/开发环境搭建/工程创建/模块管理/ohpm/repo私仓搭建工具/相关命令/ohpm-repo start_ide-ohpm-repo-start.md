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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/3wt0zpCbQCyUH1Ensy6tNg/zh-cn_image_0000002821823641.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A384540096A2A36CF84B29C1BCD3F1B65BC226B6D73BAC1B7E61342570E7DE7 "点击放大")

