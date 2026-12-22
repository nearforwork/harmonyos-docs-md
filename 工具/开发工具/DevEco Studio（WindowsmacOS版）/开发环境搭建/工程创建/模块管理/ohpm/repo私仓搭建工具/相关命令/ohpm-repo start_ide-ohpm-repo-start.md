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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/9yvy-_qYSRyLcemun-wCmQ/zh-cn_image_0000002810430022.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=05049DC85C7D37F797E30BB34D08ED3B320CC4917DC313DBB81F733B845A03A8 "单击放大")

