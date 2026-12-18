# 常见问题与异常处理

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/-6Wy7UGFQeWRNy_6horWtQ/zh-cn_image_0000002838523969.png?HW-CC-KV=V1&HW-CC-Date=20261218T083437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B82DDCBED07F96FAC7E2275DBE859CE3F0878B73810E5E448C830B6B451CC547)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击"稍后连接WLAN加载"按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/8G-KjRKgSDiANIvRJz7WYw/zh-cn_image_0000002810524068.png?HW-CC-KV=V1&HW-CC-Date=20261218T083437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D574527DF9D030B517F73980FC28F9574D5EABDFEDF234EC503B734758EE426)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/mLPaWYWsTVqEbH9SHAXNLw/zh-cn_image_0000002838484001.png?HW-CC-KV=V1&HW-CC-Date=20261218T083437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5903468C94EB55E67003C0B0ECBE7A6435AC9065162A24001FBA9D32D2C4AAA)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击"稍后连接WLAN加载"按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/3d-c06OURDipZqIhVrgrZA/zh-cn_image_0000002810364074.png?HW-CC-KV=V1&HW-CC-Date=20261218T083437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B12D96EF048FD9D70C0D90F037743992E2A85520742627799F79775109B8A078)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/Vhut4sOCQGaNmucN5tvFCQ/zh-cn_image_0000002838483999.png?HW-CC-KV=V1&HW-CC-Date=20261218T083437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ECCD69182D303C0731F78E779CCAB6560C697EFD80921AB9D9647B5A323E822)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/YnB_XS8OSXuHO4UdcesaAw/zh-cn_image_0000002838523971.png?HW-CC-KV=V1&HW-CC-Date=20261218T083437Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD4DDB0439C91A51339AEFC91DBFA4DB300A1CC76FAA63E2E73B43879E0C7996)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/adaptation-process#开发者自验证)下"迁移调试"工具获取方式，申请最新版迁移调试工具。

