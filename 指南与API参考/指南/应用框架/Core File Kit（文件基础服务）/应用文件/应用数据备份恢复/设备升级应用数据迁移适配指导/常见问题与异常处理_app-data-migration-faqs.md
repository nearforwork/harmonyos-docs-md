# 常见问题与异常处理

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/d_4daCGxS3SZee1ig4uO5w/zh-cn_image_0000002798151848.png?HW-CC-KV=V1&HW-CC-Date=20261130T072739Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA0B34A2D2CD56D2728928A76086B775CA0B1EA617CAE691EE0A3DED90CDBCEC)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击"稍后连接WLAN加载"按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/HmHrGbAkRy2g3ENs2iS97A/zh-cn_image_0000002797991918.png?HW-CC-KV=V1&HW-CC-Date=20261130T072739Z&HW-CC-Expire=31536000000&HW-CC-Sign=757E4EC7180E65319E8772FBEE7B7E1FDB6851138E797FB712F5422458FC7149)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/iFZoJsobQvihZJ0ndZ2m_g/zh-cn_image_0000002826631789.png?HW-CC-KV=V1&HW-CC-Date=20261130T072739Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2CAB3B912A29D963EA75ABFD4039D2F5AC7EA39E72E84676FC795E18E0DE41F)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击"稍后连接WLAN加载"按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/ocmKj0Y5QXW3utlKr2OdkA/zh-cn_image_0000002826511847.png?HW-CC-KV=V1&HW-CC-Date=20261130T072739Z&HW-CC-Expire=31536000000&HW-CC-Sign=53B505F879B345BEB9E8FE932CEA7872C760A26E7FF989447E7D057DC02BDA44)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/15x_DoCJRLCiZlMV1O-i3w/zh-cn_image_0000002826631787.png?HW-CC-KV=V1&HW-CC-Date=20261130T072739Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA475140ED37F39D85284946651D2C7A76F9DFFFEFC4DDEC21D211EBBC5F6E7F)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/65lL3ddrRmWCOs2sVSElLw/zh-cn_image_0000002798151850.png?HW-CC-KV=V1&HW-CC-Date=20261130T072739Z&HW-CC-Expire=31536000000&HW-CC-Sign=884D5EB123431C5FB629ACE76531F0E0F9CEDBCD7D840D5336D664F2478D8EA2)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/adaptation-process#开发者自验证)下"迁移调试"工具获取方式，申请最新版迁移调试工具。

