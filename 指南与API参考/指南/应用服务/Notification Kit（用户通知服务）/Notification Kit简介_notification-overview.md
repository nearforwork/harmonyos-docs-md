# Notification Kit简介

Notification Kit（[用户通知服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-glossary#notification-kit用户通知服务)）为开发者提供[本地通知](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-glossary#local-notification本地通知)发布通道，开发者可借助Notification Kit将应用产生的通知直接在客户端本地推送给用户，本地通知根据通知类型及发布场景会产生对应的铃声、振动、横幅、锁屏、自动亮屏、状态栏图标和[通知中心](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-glossary#notification-center通知中心)的显示。

## 使用场景

当应用进程处于运行时，开发者可以使用Notification Kit向用户发布通知。当应用进程终止后，本地通知发布通道关闭，开发者需要接入[Push Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-kit-introduction)进行云侧离线通知的发布。

开发者可以在多种场景中运用[本地通知](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-glossary#local-notification本地通知)能力。如同步用户的上传下载进度、发布即时的客服支付通知、更新运动步数等。

## 能力范围

Notification Kit支持的能力主要包括：

* 发布文本、进度条等类型通知。
* 携带或更新应用通知数字角标。
* 取消曾经发布的某条或全部通知。
* 查询已发布的通知列表。
* 查询应用自身通知开关状态。
* 应用通知用户的能力默认关闭，开发者可拉起授权框，请求用户授权发布通知。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/QTSk1B1qQQurpj1KUyK-ZA/zh-cn_image_0000002805986578.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2CB8C82A3B1FA35320202F7ADBF296766559DBA1158B8B8F3CCB068E68E86FD)

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/PmFS4Ya2T2ql5KH8QHwiOQ/zh-cn_image_0000002834466261.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=8872379CF74DB1B47854F61036573649E6420A3DDE76BC9D364335B5B7213975)

使用Notification Kit的主要业务流程如下：

1. 请求[通知授权](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-glossary#notification-authorization通知授权)。

2. 应用发布通知到通知服务。

3. 将通知展示到[通知中心](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-glossary#notification-center通知中心)。

## 通知样式

> 说明
>
> 实际显示效果依赖设备能力和[通知中心](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-glossary#notification-center通知中心)UI设计样式。

Notification Kit中常用的通知样式如下：

|类型|通知样式|规格描述|
|:---------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|
|[文本](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/text-notification)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/10k0IE0uTdu1SXaEH-QVtw/zh-cn_image_0000002806146508.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9A0534223E829421BE2143AB6C6DC8FCB548B82624F70CE365806A509A191E5)|通知文本内容最多显示三行，超长后以"..."截断。|
|[多行文本](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/text-notification)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/uu8nUOt7Rjir7jgNHbl-4A/zh-cn_image_0000002834386267.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=570CAAE78A90A0048268F90D69582D15EC883D2B70605D7954B193A161D1AAB1)|最多可显示三行内容，每行内容超长后以"..."截断。|
|[通知角标](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-badge)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/OfR8wgNhRwiuKBOTT3QpvQ/zh-cn_image_0000002805986580.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=21C7801ADFC6D59A25EAE9E3E045E02C79DBACE788E90D533DBB28F54152BE0B)|以数字的形式展示在右上角。|
|[进度条](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/progress-bar-notification)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/_AiBUUGLR-y3C96zmeyX8Q/zh-cn_image_0000002834466263.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=342F620A5FBD1277187A6445A86749A49D231DC4E458149BB63090EBEC75CA6F)|进度类通知。|

## 约束限制

* 单个应用已发布的通知在[通知中心](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-glossary#notification-center通知中心)等系统入口的留存数量有限（当前规格最多24条）。
* 通知的长度不能超过200KB（跨进程序列化大小限制）。
* 通知的发布频次和更新频次需要满足如下要求，否则会导致发布或更新失败，返回相应错误码。
  * 单个应用发布新通知的频次累计不能超过每秒10条，更新通知的频次累计不能超过每秒20条。
  * 所有三方应用发布新通知的频次累计不能超过每秒15条，更新通知的频次累计不能超过每秒30条。

## 违规处罚

应用发布的云端通知与本地通知都需遵守Push Kit的[消息分类标准](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-apply-right#通知消息分类标准与提醒方式)，如出现分类错误，违反消息分类标准的场景，将被判为违规。本地通知消息分类标准请参见[通知渠道类型说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-slot#通知渠道类型说明)。

违规行为及相应的处理措施请参见[违规分类、违规行为及违规处罚标准](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-punishment-standards)。

## 与相关Kit的关系

* Notification Kit创建的通知会即时显示在[通知中心](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/notification-glossary#notification-center通知中心)等系统入口。如果开发者希望在应用退到后台或进程终止后仍然有一些提醒用户的定时类通知，例如购物类应用抢购提醒等，可通过[Background Tasks Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/background-task-overview)创建。目前支持基于倒计时、日历、闹钟等类型的通知提醒功能。
* 开发者可通过[Ability Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/abilitykit-overview)的[getWantAgent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-wantagent#wantagentgetwantagent)接口设置用户点击通知后的行为意图。
* 开发者可通过[Push Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-kit-introduction)远程推送用户通知到本地。

## 模拟器支持情况

本Kit支持模拟器。

模拟器与真机存在通用差异，详情请参见"[模拟器与真机的差异](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-specification)"。

