# ohpm-repo restart

重新启动ohpm-repo服务。

## 前提条件

已成功执行[install命令](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo-install)，并按要求刷新环境变量。

## 命令格式

```screen
ohpm-repo restart 
```

## 功能描述

停止当前ohpm-repo服务，重新启动一个新的ohpm-repo服务。
> 说明
>
> 启动时将ohpm-repo服务的pid存放到<deploy_root>/runtime/.pid文件，其中<deploy_root>为[ohpm-repo私仓部署目录](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo-configuration#section77641227123)。

## 示例

执行以下命令：

```screen
ohpm-repo restart
```

结果示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/ghqFerheTI2tNx0AXOeAcg/zh-cn_image_0000002821743583.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9CD2341C73AD0F9EA528B7AA0C0FDDAC9A3FE10AC83A02029ABB3D61CABBABB "点击放大")

