# 元服务工程引入ASCF AI后构建报错：00301010、00604006、byteCodeHar not supported、Failed to resolve OhmUrl

**问题现象：**

元服务工程引入ASCF AI后，在VSCode或DevEco Studio中构建时出现以下报错之一：

* 00301010（Dependency Error）
* 00604006（Inconsistent Dep Names）
* byteCodeHar not supported
* Failed to resolve OhmUrl

以00301010为例，错误提示如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/u5ijnHXvRKS1JkA2eFqZmQ/zh-cn_image_0000002811005716.png?HW-CC-KV=V1&HW-CC-Date=20261221T030330Z&HW-CC-Expire=31536000000&HW-CC-Sign=0683658B3EB03FE2A1C9AE6561EF2063496DB153C2389E40E3A5A23916BF796E)

**解决措施：**

问题根因：元服务工程未开启新格式 OHMUrl，而 ASCF 依赖要求开启。常见有两类情况：

* 工程的 useNormalizedOHMUrl 配置为 false，与 ASCF 依赖的取值不一致（00301010、byteCodeHar not supported）。
* 开启 useNormalizedOHMUrl 后，工程中本地依赖的别名与其真实包名不一致（00604006、Failed to resolve OhmUrl）。

1. 获取内置skill的路径

   在终端中执行下面的命令：

   ```bash
   ascf get-skill-path
   ```

2. 在AI工具中引用该skill

   将上一步获取的路径下的hmos-migrate-ohmurl提供给AI工具，并描述问题，例如：

   ```text
   请参考 <skill路径>/hmos-migrate-ohmurl，帮我修复当前工程的构建报错。
   ```

3. 重新构建

   AI完成修复后，请先检查其修改的配置文件，再重新构建工程，确认报错已消除。

