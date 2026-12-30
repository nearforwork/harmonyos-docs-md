# 如何通过hdc命令关闭整个应用

可以通过以下命令结束应用：

```powershell
hdc shell aa force-stop <bundleName>
```

返回"force stop process successfully"，表示应用已成功结束。

示例如下：

```powershell
hdc shell aa force-stop com.example.myapplication
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/rxjMinKiQTWMdsdUcTA7uw/zh-cn_image_0000002654835777.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A26A2F613B88B56E3100D456A39C5A72C796250B3D8051DE081292334DF2464 "点击放大")

**参考链接**

[aa工具](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/aa-tool)

