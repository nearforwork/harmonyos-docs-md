# 安装VPN软件astrill后hdc访问不了设备

**问题现象**

hdc访问不了设备。hdc list targets -v出现unknown状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/xZewRLYbQ_SFU2zl3-8YqQ/zh-cn_image_0000002624476474.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BEDE9ECBFD3ADDBAD1951FE477625D3512CEB351B8530B1B00A541EF68D5F7C)

查看hdc.log日志

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/6AKBI2KNQDy2N-zOY5rxEA/zh-cn_image_0000002654795835.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=049A4303D2A6FA58A86A3F15567135E6BD22D6E745D1FC4FA600CAAB87651DB7)

**可能原因**

系统兼容问题。在win10上安装vpn工具astrill后，会导致出现这样问题。

**解决措施**

* 当前版本hdc建议卸载掉vpn软件，注意不是停掉vpn，而是卸载vpn。
* 参考[hdc版本配套表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc#hdc版本配套表)升级最新版本后重试。

