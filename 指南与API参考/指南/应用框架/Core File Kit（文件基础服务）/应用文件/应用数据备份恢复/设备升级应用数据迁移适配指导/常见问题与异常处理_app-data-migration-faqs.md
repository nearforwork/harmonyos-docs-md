# 常见问题与异常处理

## 应用数据迁移暂停

**问题现象1**

在数据加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/LtitpJ1dTmSUetyy6q-G2w/zh-cn_image_0000002812585216.png?HW-CC-KV=V1&HW-CC-Date=20261221T083109Z&HW-CC-Expire=31536000000&HW-CC-Sign=931B0EB02B8EB14F67272A3BFBEEB6290ADB0F7CE2AC9281E99AE77FF54552D0)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击"稍后连接WLAN加载"按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/QV-CaeVQSjSwu7GOiRbYBQ/zh-cn_image_0000002812745218.png?HW-CC-KV=V1&HW-CC-Date=20261221T083109Z&HW-CC-Expire=31536000000&HW-CC-Sign=60DBE48C62E45C94822986E81E84F7A225C4B0F5F4DACF16347EB4CDC6835CC8)

**问题现象2**

进入桌面之后，若应用数据迁移还未结束，可通过通知栏进入应用加载界面查看加载进度

在应用加载界面，应用数据迁移暂停。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/UkuEkDN2TI28ES_hoVRj3A/zh-cn_image_0000002840745063.png?HW-CC-KV=V1&HW-CC-Date=20261221T083109Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2B6582BD07FE5E0355877B610FD391872174B5DC175CC6A6D016E53E934302F)

**可能原因**

应用数据迁移的过程中需要使用到网络，当前终端设备网络不可用，导致数据迁移暂停。

**解决方法**

单击"稍后连接WLAN加载"按钮，进入桌面后连接网络，终端设备网络可用后，恢复应用数据迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/fRY2JimmT4egqoQSToZHqw/zh-cn_image_0000002840625071.png?HW-CC-KV=V1&HW-CC-Date=20261221T083109Z&HW-CC-Expire=31536000000&HW-CC-Sign=82AFE34AF863549EA0FAFCC43BB5EAD3B5BC5226BBF5A8385CC7DF070C04A212)

## 应用数据迁移执行十五分钟后失败

**问题现象**

应用数据迁移执行十五分钟后显示失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/gqR3pGHjTsqGQYq8CikAKw/zh-cn_image_0000002840745061.png?HW-CC-KV=V1&HW-CC-Date=20261221T083109Z&HW-CC-Expire=31536000000&HW-CC-Sign=F23C4D98C7E4375B975ACB3C378267C92D69C667F2804AB2AB69FC2D62EACCCF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/0ZGj_D8jSTy03Mel4Ag-BQ/zh-cn_image_0000002812585218.png?HW-CC-KV=V1&HW-CC-Date=20261221T083109Z&HW-CC-Expire=31536000000&HW-CC-Sign=733D19DDADFAD201A94180218B076BF7C96A81B3984A39EA00C1DB4ADA56DC5F)

**可能原因**

迁移调试工具版本过低（版本号低于6.0.0.190）。

**解决方法**

请参考[开发者自验证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/adaptation-process#开发者自验证)下"迁移调试"工具获取方式，申请最新版迁移调试工具。

