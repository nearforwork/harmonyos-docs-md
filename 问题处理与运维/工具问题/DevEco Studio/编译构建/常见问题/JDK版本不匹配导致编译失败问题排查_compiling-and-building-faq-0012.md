# JDK版本不匹配导致编译失败问题排查

**Q：通过命令行方式构建HarmonyOS应用或元服务过程中出现构建失败，现象如下图所示。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/5CF6a3TlQjOo-NlyhKS9Ng/zh-cn_image_0000002799531795.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E123E7C621AC2EFD4841586ADFE4AAF37D304F4A828BDD230CEC7D7B6F939B6C "点击放大")

**A**：该问题需使用配套的JDK 17版本解决，请根据如下方法进行修正：

1. 下载并安装JDK 17版本。
2. 修改JAVA_HOME环境变量，取值为JDK 17。如果是Linux系统，可参考命令行方式构建服务或应用的[配置JDK](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-command-line-building-app#section195447475220)。

