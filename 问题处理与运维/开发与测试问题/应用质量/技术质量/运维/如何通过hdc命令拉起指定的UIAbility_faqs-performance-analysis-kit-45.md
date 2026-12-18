# 如何通过hdc命令拉起指定的UIAbility

使用命令拉起指定UIAbility：

```powershell
hdc shell aa start -a <UIAbility Name> -b <Bundle Name>
```

启动成功时，返回"start ability successfully."，启动失败时，返回"error: failed to start ability"，同时会包含相应的失败信息。

示例如下：

```powershell
hdc shell aa start -a EntryAbility -b com.example.myapplication
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/WayBDQbmT5ynNPAUFDJS6Q/zh-cn_image_0000002624636362.png?HW-CC-KV=V1&HW-CC-Date=20261218T030520Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CB234144BD4F51ABA2F5BF2360B5F6A90AE7E161D91A547E8E5D984EDD55A07 "点击放大")

**参考链接**

[aa工具](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/aa-tool)

