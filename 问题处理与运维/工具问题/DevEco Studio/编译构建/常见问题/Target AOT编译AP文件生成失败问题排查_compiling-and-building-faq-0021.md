# Target AOT编译AP文件生成失败问题排查

**Q：Target AOT编译，AP文件生成失败，并报错提示"errno: 13"表示权限不足，如下图所示。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/8hd-8NGhSTWud1nA_YpuFA/zh-cn_image_0000002772702484.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD7DF8F5C872ED18E180B591371A29ED8241D3B794C95B26A4C7FE6BDC7B5D5E "点击放大")

**A**：errno: 13表示权限不足，请通过下述措施解决：

打开命令行工具，输入以下命令，关闭selinux权限管控。

```shell
hdc shell
setenforce 0
```

以上设置重启将会失效，若设备重启请重新进行以上设置。

