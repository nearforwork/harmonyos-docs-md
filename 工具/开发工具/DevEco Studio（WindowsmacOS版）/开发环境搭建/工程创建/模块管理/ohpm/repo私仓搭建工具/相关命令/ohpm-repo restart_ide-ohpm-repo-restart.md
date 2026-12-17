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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/evuuuMtRTea03bQPkFhOHg/zh-cn_image_0000002821743583.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBEDC5A46F8D48844612D9742197B64F499952E8078866C9255589A98E8E336D "单击放大")

