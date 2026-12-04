# 卸载ASCF运行时报错：9568312

## 问题现象

在通过命令行工具卸载设备上的ASCF运行时，系统提示卸载失败。

执行的卸载命令如下：

```shell
hdc shell bm uninstall -s -n com.huawei.hms.ascfruntime
```

控制台返回的错误信息如下：

```shell
error: failed to uninstall bundle.
code:9568312
error: The version of the shared bundle is dependent on other applications.
```

报错截图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/Up_B6o72TKC9ZAZqidI4MQ/zh-cn_image_0000002628398452.png?HW-CC-KV=V1&HW-CC-Date=20261125T081905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F59A16AEA266E5E1C5305056910A780E63D3E607E5FF79B5F8E9D3901E3E0714 "点击放大")

## 背景知识

ASCF运行时为设备上的各类元服务提供底层的运行环境与公共依赖。根据系统的包管理机制，为了保证系统中已安装应用/元服务的正常运行，当一个共享包被其他应用程序依赖时，系统会拦截对该共享包的卸载操作，并抛出依赖冲突的错误。

## 问题定位

查看控制台输出的错误信息："**The version of the shared bundle is dependent on other applications**"。这明确指出当前尝试卸载的包是一个共享包，且设备内存在依赖该包的应用程序。

## 分析结论

导致问题现象出现的原因是：存在未卸载的元服务应用依赖了当前的ASCF运行时。包管理器的安全机制阻止了强制卸载被依赖的共享包。必须先清理掉所有依赖该运行时的上层应用程序/元服务，切断依赖链后，才能成功卸载底层的ASCF运行时本身。

## 修改建议

需要先卸载依赖当前设备上ASCF运行时的所有元服务应用，再卸载ASCF运行时本体。具体步骤如下：

1. **批量卸载依赖应用：** 在终端中执行以下命令，该命令会遍历设备中的元服务包，检查其是否依赖ASCF运行时，并在确认依赖后自动执行卸载：hdc shell bm dump -a | grep com.atomicservice | while IFS= read -r line; do grep_result=$(bm dump -n $line | grep com.huawei.hms.ascfruntime); if [ ! -z "$grep_result" ]; then bm uninstall -n $line; fi; done所有依赖ASCF运行时的包卸载成功：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/CPQeK2kxTR6BxqR4LHQYew/zh-cn_image_0000002658917675.png?HW-CC-KV=V1&HW-CC-Date=20261125T081905Z&HW-CC-Expire=31536000000&HW-CC-Sign=241E77BF71BE4FF2388311032A0AAC8265FF56EBD46E0952CD5B3A2991590661 "点击放大")
2. **卸载ASCF运行时：** 依赖项清理完毕后，再次执行针对ASCF运行时的卸载命令：bm uninstall -s -n com.huawei.hms.ascfruntime提示"uninstall bundle successfully."，表示ASCF运行时卸载成功：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/uN1c-_L-S6SU3YtL-ppuiw/zh-cn_image_0000002658797735.png?HW-CC-KV=V1&HW-CC-Date=20261125T081905Z&HW-CC-Expire=31536000000&HW-CC-Sign=C24D3381B10CFBE0F3DD9893A09A7D4D2201FCBFEC00F8823009202C011D890C)

