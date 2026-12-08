# 常见问题与异常处理

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/wYMgMy9yTT6ori2M6aQFSg/zh-cn_image_0000002801307262.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=54F75E719C80AA8606042A70CCA5B40A1CD5954CFB1F7BD2D34B9F6D720DF326)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击"稍后连接WLAN加载"按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/TvBnz5caSreUSYjib2d9Gg/zh-cn_image_0000002801147316.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=54D0C23D8BD654BCC19C2C1BD268E3BF1AFC377299E69BC253FD5E6FB979F967)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/IkbWw-3sRyGUjhsdbvUVCQ/zh-cn_image_0000002829707175.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFFBD7E0B7B7E98DEAF249A87F24FC547876C9965CE64FDBD3B2E7E3D36C6738)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击"稍后连接WLAN加载"按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/HTWSai37TvWgWpcJoyy7sg/zh-cn_image_0000002829747115.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F3346D1DB4967BF600A9A40110A2DBA77D0C47986A084BA2F4C0B4B5059373A)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/KXAf3vpBQ0-D619TtPqzCA/zh-cn_image_0000002829707173.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE4EE915AA92D2D4A1B1A75A83263C2897C4000AEE3ACA0A7FBE00FFEE681FD2)

**可能原因**

单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，任务执行失败。

**解决方法**

请优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。
> 说明
>
> 已接入"数据迁移框架"的应用完成数据迁移后，才可以被消费者使用。尽可能快的完成应用数据迁移，可以带给消费者更好的体验。

## 启动迁移按钮无法点击

**问题现象**

在迁移调试界面，输入应用包名后启动迁移按钮无法点亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/HUMHPKs2QHG-pHle4upS5w/zh-cn_image_0000002801307264.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF3E262F26DA204F400A65CAEE16AEFC483845FD151EC041F8E17E3741E3291D)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/adaptation-process#开发者自验证)下"迁移调试"工具获取方式，申请最新版迁移调试工具。

