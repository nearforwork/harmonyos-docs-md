# 常见问题与异常处理

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/VC8rSNSnQ5qRPD4m_mq1KA/zh-cn_image_0000002843777959.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=C508FC3B59FEDB71C4455718689720FDF1F5683D6481B0ED5172BABAFDD8F5B1)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击"稍后连接WLAN加载"按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/fpLoGmNnRLO4QoUeHJxCpQ/zh-cn_image_0000002815738170.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=495FC3A196B080EA700A8442D79CE0D91A42C83196A85C1034FD4E71EE40DF63)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/v-owpIBeRguiD_URs8WuUw/zh-cn_image_0000002815578200.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=584F4A9469D24ABB485A2903E61AA95EE11D4AE36615ABEA353AF1A8C49E01DE)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击"稍后连接WLAN加载"按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/WAtfnPULQ3WAlVRBSu9c5w/zh-cn_image_0000002843857943.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE0B6A579F89210EEEDA1CA8C63F94957A5D148336CBFA5C2054938999C3AFDF)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/FGr0FWClRC2y2vsYx9Y_sA/zh-cn_image_0000002815578198.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EFCC645B3430FD28F6F7E9D41AC82DF2D2411910B945500888762641E9B8449)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/rUxhWwtnQvStgJrgWE8BiQ/zh-cn_image_0000002843777961.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=B659E33A00F85899ECD31EC90A969203EADA328067AA9A05003F18F62CEB17BC)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/adaptation-process#开发者自验证)下"迁移调试"工具获取方式，申请最新版迁移调试工具。

