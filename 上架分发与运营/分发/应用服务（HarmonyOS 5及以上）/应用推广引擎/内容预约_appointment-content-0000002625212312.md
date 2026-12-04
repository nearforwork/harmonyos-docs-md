# 内容预约

## 概述

您的应用在鸿蒙应用市场上发布之后，您可以通过内容预约服务，在活动上线前向用户推广您应用内的相关活动，高效触达目标用户，提高用户活跃度。

如果您的鸿蒙应用使用内容预约服务，首先需要在[开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home)上架应用，再在[应用推广引擎](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/resources/scheduledService/mgt)使用内容预约服务，以便在应用市场推广您应用内的活动。

内容预约审核通过后，应用市场将出现对应的内容预约卡片，用户可以通过点击卡片查看对应活动并体验您的应用，如果用户没有下载，将引导用户下载应用；如果用户已经安装应用，则可以在活动上线时进行提示并跳转至应用内对应页面。

## **前提条件**

1. 您的鸿蒙应用已在鸿蒙应用市场发布上架。
2. 若未在[开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home)创建鸿蒙应用，请参考[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-create-app-0000002247955506)，开始创建并提交应用上架。
3. 登录应用推广引擎时，使用有对应权限的账号。

## **账号授权**

若您登录的是账号持有者账号，则无需授权。若您登录的是协作者账号，请根据以下步骤让持有者给您授权。

* 账号持有者账号登录[应用推广引擎](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/workbench)。
* 点击右上角-账号管理-新增按钮。若您的账号已被账号持有者授予过其他权限，请找到对应的华为账号，编辑权限即可。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/u4hYPSSMQdWZpcE5GUc8Jw/zh-cn_image_0000002658513729.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=326441CFF1BE5FA4A06ED27845F4FA4E5BC9F3186F571F85666A861AC14846A3 "点击放大")
* 填写需增加协作者对应权限的账号id（手机号/邮箱），勾选内容推广，预约宣发权限，选择授权应用，并保存。

## **内容预约操作指引**

进入内容预约页面创建任务，根据指引填写相关信息。

入口：[预约发布服务](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/resources/scheduledService/mgt)。

1. 进入内容预约服务页面： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/Ft0v06xdQ0aWJDQFPGgLMw/zh-cn_image_0000002628434348.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D37646C181875B50289425CEE39A8180A047FDB8F9A76985E40A592FAF285C95)

2. 点击"新增发布"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/nf4TunrhTQGpd2_7XdcoIQ/zh-cn_image_0000002658633673.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1361F5551AFB4CCC1EF73F1B44384473B7680FCDED6A5E4660BA679F920E0DCF "点击放大")

3. 选择内容预约。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/pyfuvpLiQ1KLZXMRaCbyTQ/zh-cn_image_0000002628274446.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D98E7932EFB08A2DC381AE7DC906438F941D1C38E4ABC2B24B1681721226AE5E "点击放大")

4. 选择**已上架应用**创建任务，填写相关信息。
5. 提交项目，待审核通过后，即可根据上线时间开始投放。审核一般在7个工作日内完成，请根据投放计划提前预留时间。

## **预约内容填写说明**

|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|内容预约任务设置项|说明|
|应用名称|必填项，读取开发者在开发者中心已上架的鸿蒙应用。|
|任务名称|必填项，系统自动初始化名称，支持手动修改。|
|预计上线时间|必填项，内容活动上线时间，仅支持选择当前时间及以后的时间。|
|内容名称|必填项，内容的自定义名称，该名称不会在应用市场展示。|
|内容标题|必填项，内容在内容卡片及内容详情页展示的标题。|
|简短描述|必填项，内容在内容卡片及内容详情页展示的简短描述。|
|详细描述|必填项，内容在内容详情页展示的详细描述。|
|封面图片/封面视频|必填项，用于在内容卡片上展示。 图片支持上传PNG、JPEG、JPG格式文件，大小不超过 500 KB，尺寸 1920*1080像素（请确保宽高比16:9）。 视频为选填项，规格支持MP4、MOV格式，大小请在120s内300M以内，建议尺寸1920*1080。 > 说明 > 输出样式： > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/hwPKZPB_Q3e7KSoPftKRlg/zh-cn_image_0000002657355197.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C4A624519507E9F59ACE43A478C58F73DABC40B1A64946A2EE51E80A0DEF4D5 "点击放大") > 设计规范要求： > 应用页/游戏页： > ①黄色区域为素材的重心。 > ②红色区域为标题和内容介绍放置区域，系统会自动生成蒙层+模糊效果。 > ③蓝色区域会出现截断。 > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/eUTdEvKLT0aFc3aiuP9X0Q/zh-cn_image_0000002671495828.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=283E591C6BAEE17CA439503EA588B920B1FB8A3C4A26CF1E0EC934A5F9AF820A "点击放大") > 上线效果： > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/fZj3nZxNRmqFg4eoOT9GUQ/zh-cn_image_0000002627155852.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF4B16AEA727C3AFEC9FEC5FC9403D1DE2AA65414F83D68FC29554F70EB14323 "点击放大") > 应用详情页： > ①黄色区域为素材的重心。 > ②红黑色区域为标题和内容介绍放置区域，系统会自动生成蒙层+模糊效果。 > ③蓝色区域为素材的辅助区域，左/右上角出现截断。 > 上线效果： > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/2IB6kaKQR4y6TcwaW403ZA/zh-cn_image_0000002626995942.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB4747DD6D1D9612AA9BD2A2E86B86444075EEF4616F15A5738E947451187766 "点击放大")|
|详情页图片/详情页视频|必填项，用于在内容详情页上展示。 图片支持上传PNG、JPEG、JPG格式文件，大小不超过 500 KB，尺寸1080*1920像素（请确保宽高比9:16）。 视频为选填项，规格支持MP4、MOV格式，大小请在120s内300M以内，建议尺寸1080*1920 > 说明 > 输出样式： > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/bpIO9QbEQyuxaLCDQvx0wA/zh-cn_image_0000002657355199.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=108448E60EFB6B7F4A0DE0939C60D67B212F89CB642E4EEC11CD8F08D09E4121 "点击放大") > 设计规范要求： > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/zjHY0b7cQZCJVzTYEfRIfQ/zh-cn_image_0000002657235251.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B267B7C7F87D7477C4EC1D93AF5BB81F3790B3FAAA31E58B06B7AA8367263E72 "点击放大") > ①蓝色区域为素材的辅助区域，会出现截断。 > ②黄色区域为素材的重心。 > ③红色区域作为底部区域一般会有标题或者应用列表，系统会自动生成蒙层+模糊效果，内容主体应避开该区域。 > 上线效果： > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/CzVzRgn9R-e07Av3vkrgqQ/zh-cn_image_0000002627155854.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=200D42CF2F8B602D4A798CA7D1DE78A75B15D37970799569385D07EBD7EC6B02 "点击放大")|
|内容deeplink|必填项，跳转至应用内的对应内容界面。|

## **管理内容预约任务**

在预约发布服务管理台，可以对预约任务进行管理。

### **修改内容预约任务**

在预约发布管理台处，找到想要修改的内容预约任务，点击"编辑"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/5N5qzmYjRpS_8E0TD2yLJw/zh-cn_image_0000002754506787.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=34D29B6EFE8D70488A44C294B200476FAFC1927883736890033FB4368CCC0073 "点击放大")

### **查看内容预约任务**

在内容预约管理台处，找到想要查看的内容预约任务，点击任务名称即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/tUvM1KmeQwWbPa-SQoUsDQ/zh-cn_image_0000002754467505.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1BF9ED2E3A6082AB0DAEFC77A19FB4CB6FF0128C5571F12BFC38D3D76B28D0B "点击放大")

### **暂停内容预约任务**

在内容预约管理台处，找到想要暂停的预约发布任务，点击任务左侧按钮置灰即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/QOFLexTITXuuMGhMj4HExg/zh-cn_image_0000002657235253.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=136542A96562D58A9812D8E8037875F3214F8CE0E65CD4214C279FA2374B6BDE "点击放大")

### **重启内容预约任务**

在内容预约管理台处，找到想要重启的预约发布任务，点击任务左侧按钮变蓝即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/apexCsDDQP232k_p_5GvJg/zh-cn_image_0000002627155856.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8D09A3A7B3F566727D9FCBB5773F1A6E340DA2532ECBC00ACF1A21273111D04 "点击放大")

### **查看内容预约驳回原因**

在预约发布管理台处，找到被驳回的内容预约项目，最右侧操作栏有【查看报告】按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/Rl9_wm2YR4WcqI-TXh_3Jw/zh-cn_image_0000002724953240.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3480C9B1A1CEFBECB3C42DB80F46907392AB84A6A8F5AD401C3EF9BE0A07545 "点击放大")

点击查看报告即可查看驳回原因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/gR698v5HTia0gz2GTee1Mw/zh-cn_image_0000002754672989.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A84E489E7B5D9E8DC8DAA572380BF2F01B85E2D51A97A876BEC012AB16E1257 "点击放大")

### **删除预约发布任务**

在预约发布管理台处，找到想要删除的预约发布项目，点击"删除"即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/SZRHcl32TL6AhYl1HuPxYg/zh-cn_image_0000002626995948.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C88939FA6D23E4990C64FBC5967EAA5695D9029449DBF11C034F2F00769E041 "点击放大")

## **数据分析**

您可以在[数据分析](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/resources/scheduledService/analysis)页面，对已创建的预约发布任务进行数据分析和导出。当前支持应用、日期、任务维度的检索，查询预约量、展示量、取消预约量以及预约率的数据和趋势。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/Juz6fRftQJy1R5-fVHvMyA/zh-cn_image_0000002657355203.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB3093621C5F722AB37A2BC2A8E6A04D5BB78829EA6B30D033B1E33055451A57 "点击放大")

## **FAQ**

**1.为什么创建内容预约任务时选不到我的应用** **？**

开发者您好，一般有两种情况：1.您的应用在[开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home)状态异常，请确认应用是已经正常上架的状态。2.您登录应用推广引擎的开发者账号没有权限，请用主账号或有授权的账号创建内容预约任务。

**2.如何获取deeplink？**

开发者您好，可以参考[使用Deep Linking实现应用间跳转](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/deep-linking-startup)，构建deeplink。

