# 预约发布

## 概述

您的应用在鸿蒙应用市场上首次发布之前，您可以通过预约发布服务，实现用户从预约到安装应用的全链路闭环，高效触达目标用户。

如果您的鸿蒙应用提供预约发布服务，首先需要在[开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home)上创建应用的简要版本，补充应用信息，再在[应用推广引擎](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/resources/scheduledService/mgt)使用预约发布服务，以便在发布之前吸引用户预约下载该应用。

发布当日，您的鸿蒙应用会自动下载到预约用户的设备上，以便立即开始体验您的应用。
> 注意
>
> 目前应用仅支持中国区域的预约发布服务。
>
> 当前元服务不支持使用预约发布服务。
>
> 若您需要[应用转移](https://developer.huawei.com/consumer/cn/doc/doccenter-distribution/game-center-transfer-0000002660168715#section12544203645011):
>
> 应用转移前，请先在应用推广引擎删除该应用的预约发布任务，否则无法在新主体下创建；
>
> 转移完成后，请在新主体下重新创建对应的预约发布任务。如未重新创建，全网版本发布后，历史已预约用户将无法自动下载。

## 前提条件

1. 已在开发者中心创建鸿蒙应用；若未创建，请参考[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)开始创建。
2. 已在开发者中心补充完整鸿蒙应用的应用信息；若未补充，请参考[发布HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/doccenter-submission/agc-help-release-app-0000002271695230)页面配置应用信息相关文档，并前往[开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home)补充应用信息，其中"应用信息"界面的语言，应用名称，应用图标，应用分类，应用标签为必填项。
3. 您的鸿蒙应用未在鸿蒙应用市场发布。

## 创建预约发布任务

1. 登录[应用推广引擎](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/resources/scheduledService/mgt)，进入预约发布服务页面，点击"新增发布"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/4bi7DKgLT42bSIdWYamzZQ/zh-cn_image_0000002449601249.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE516C3B9ED99574D3B7E064134312FEEC8693B107FD99E291E5C9DCFB0BC9C7 "点击放大")
2. 选择未上架应用创建发布项目，填写相关信息。提交审核，待通过后即可开始预约发布。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/huFtkpAgQJSm6DTRk1ZEUw/zh-cn_image_0000002539970273.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=05B6E46A3C3C8BE8B9AC8F3881752E5E48DAF66251381657B88B99FB90CD0F7F "点击放大") 说明
   > * 若未找到目标应用，请参考[前提条件](#section17149192215207)第1点和第2点，新建鸿蒙应用和补充应用信息。
   > * 若提交任务后系统显示"新增预约发布任务失败，应用基础信息不完整"，请参考[前提条件](#section17149192215207)第2点，补充应用信息。
   > * 若提交审核按钮为灰色，请确认以下预约发布任务必填项是否都已填写。

|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|预约发布任务设置项|说明|
|应用名称|必填项，读取开发者在开发者中心草稿状态下的鸿蒙应用。|
|项目名称|必填项，系统自动初始化名称，支持手动修改。|
|预计上线时间|必填项，应用具体上线时间，暂未明确时可按预估时间填写。|
|上线时间展示|必填项，应用在鸿蒙应用市场展示的上线时间格式，支持以下3种方式选择： 1.展示具体时间(到日)，即在应用市场中展示的预计推出时间会具体到日。 2.展示具体时间(到月)，即在应用市场中展示的预计推出时间会具体到月。 3.不展示具体时间，即在应用市场中不展示预计上线时间。请先补充应用名称后，再选择此选项。|
|投放时间|必填项，项目投放时间，支持以下2种方式选择： 1. 正式上架后结束，应用上架后即停止投放任务。 2. 自定义投放时间，限定时间段开启投放。|
|应用介绍|必填项，应用的详细介绍。|
|应用一句话介绍|必填项，应用的一句话总结介绍。|
|应用素材及截图|必填项，应用的素材形式及截图。|
|版本号|必填项，应用的版本号。|
|隐私政策网址|必填项，应用的隐私政策网址 。|
|应用涉及获取的权限|必填项，应用涉及获取的权限。|
|年龄分级|必填项，应用的年龄分级。 您在[开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home)填写的应用分类，将决定哪些年龄分级可供选择。|
|内容标题|必填项，关于预约应用的内容标题，不超过30个中文。**该标题不可与应用名称重复。**|
|内容简短文案|必填项，关于预约应用的内容简短描述，不超过50个中文。|
|内容完整文案|必填项，关于预约应用的内容详细描述，不超过120个中文。|
|封面图片/封面视频|必填项，关于预约应用的内容封面图片/封面视频。其中视频为选填项，规格支持MP4、MOV格式，大小请在120s内300M以内，建议尺寸1920*1080。设计原则可参考以下： > 说明 > 1.黄色区域为素材的视觉重心。 > 2.蓝色区域为素材的辅助区域，其左上角及右上角系统自带圆角裁切效果。 > 3.红色区域作为底部区域，展示内容标题、内容简短文案或应用列表。请注意：系统将自动生成此区域的模糊蒙层，请勿在该区域上预置同类效果或放置内容主体，避免内容标题被遮挡。 > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/gsMt0hn6T36qhL4q1VVgdA/zh-cn_image_0000002506696036.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED373B133C28F35BE7C4AAC131E5F2DED9EF50FDAA1C764A1B0E0E7EE93274C1 "点击放大")|
|详情页图片/详情页视频|必填项，关于预约应用的内容详情页图片/详情页视频。其中视频为选填项，规格支持MP4、MOV格式，大小请在120s内300M以内，建议尺寸1080*1920，需要使用无文字的图片/视频素材。 > 说明 > 1.蓝色区域为素材的辅助区域，**会出现截断**。 > 2.黄色区域为素材的重心。 > 3.红色区域作为底部区域一般会有标题或者应用列表，**系统会自动生成蒙层+模糊效果，内容主体应避开该区域**。 > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/sK62Bl0ZQGmeV9qK-574Eg/zh-cn_image_0000002658503471.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E2472684370D1640074281AF812B370FA651AFF33D6B2F4E2B47DECF1EBF98E "点击放大")|

## 管理预约发布任务

您可以在预约发布管理台处对已创建的预约发布任务进行修改，暂停，删除等操作。同一个未上架应用仅支持创建一个预约发布任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/490nshjmQbqbUsh_2Rniwg/zh-cn_image_0000002473988100.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=75309BE8315D40F60DA37B31E54458DD26F306A5B4941CE7E617C5BE87751491 "点击放大")

### 查看预约发布任务

在预约发布管理台处，找到想要查看的预约发布任务，点击任务名称即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/wc-DLvJTTGe3kw9dsSIpmg/zh-cn_image_0000002506108047.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F0313973DCCB37B1569F1E9BDD2200EFB500AAE2BE9673E51C20E9D044A9656 "点击放大")
> 注意
>
> 投放中的预约推广任务以通过审核的应用信息为准。
>
> 若您后续在开发者中心更新了应用信息，则需要修改预约推广任务，重新提交审核。

### 修改预约发布任务

1. 在预约发布管理台处，找到想要修改的预约发布任务，点击"编辑"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/g8XtGsEFTSq0io_w02uLAw/zh-cn_image_0000002506227901.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2FEB08F82325FABCE3D6FF017D3D443F489105ABF93C6C4419E26A72590561B "点击放大")

2. 选择想要修改的信息，重新编辑。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/drFqIaDaSmWIZGILoRXZRA/zh-cn_image_0000002522980799.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=15C6BECCE36BEBE47CD2F123EF7B523A3CD2E9B6A8A55B37CB43B76C95819668 "点击放大")

3. 重新提交，待审核通过后，预约推广任务即修改成功。任务审核通常会在7个工作日内完成。 注意
   >
   > 若需涉及到应用名称及应用图标的编辑，则需要在开发者中心处修改。待5分钟后，数据会同步到应用推广引擎。
   >
   > 数据同步后，即可使用最新的应用信息。

### 暂停预约发布任务

在预约发布管理台处，找到想要暂停的预约发布任务，点击任务左侧按钮置灰即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/JeOkELzEQFW-csICwwr3bg/zh-cn_image_0000002506106857.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=28EEC3AECF7E4DE5A2A2FBD618E29A4BDFF266AD1ABE742E3AD8F3304F6575BA "点击放大")

### 重启预约发布任务

在预约发布管理台处，找到想要重启的预约发布任务，点击任务左侧按钮变蓝即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/5wvoEWYsTLShua2683dboA/zh-cn_image_0000002473826508.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=659D255D10BB075F1ED262C08CC5543B5BC87EFBE6DB43E61718E2F52EA67B9E "点击放大")

### 删除预约发布任务

在预约发布管理台处，找到想要删除的预约发布项目，点击"删除"即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/iLCXIfFQROGY96jB3gnUyQ/zh-cn_image_0000002473986332.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFBA29B0809422680C9A2EEA57E49E469D2EAB95F6A4435054BB46C1F22874C8 "点击放大")

## 数据分析

您可以在[数据分析](https://developer.huawei.com/consumer/cn/service/apcs/aggrowth/chassis/resources/scheduledService/analysis)页面，对已创建的预约发布任务进行数据分析和导出。当前支持应用、日期、任务维度的检索，查询预约量、展示量、取消预约量以及预约率的数据和趋势。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/gwksUbGOQm-HFRCic-o1Xw/zh-cn_image_0000002476773640.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D319679F4CE29101E267F9741DB865A8D2DDF2787AF938429EDEFD9B43291F9A "点击放大")

## FAQ

**1. 鸿蒙** **应用和鸿蒙游戏都可以使用"预约发布"服务吗？会展示在哪里？**

感谢您的关注与支持。当前分发至中国大陆的鸿蒙应用和鸿蒙游戏首次发布之前均可通过应用推广引擎进行"预约发布"。预约发布任务审核通过后，即会展示在鸿蒙应用市场，抢先一步为您锁定潜在用户。

**2.** **"预约发布"服务需要付费才能使用吗？**

感谢您的关注与支持。"预约发布"服务全面免费开放给开发者，助力开发者高效触达目标用户。

**3.** **可以使用"预约发布"服务宣传应用/游戏更新版本更新吗？**

感谢您的关注与支持。当前不支持为应用/游戏更版创建"预约发布"任务。"预约发布"服务仅支持您的鸿蒙应用/游戏在首次发布之前，通过预约发布任务触达目标用户。

**4.** **"预约发布"任务创建后需要审核吗？审核期是多长？**

感谢您的关注与支持。创建"预约发布"任务后会进入审核阶段，任务审核通常会在7个工作日内完成。请您按照贵司的应用预热、上架计划提前进行"预约发布"任务创建。

**5.** **"预约发布"任务支持展示在哪些设备类型上的鸿蒙应用市场？**

感谢您的关注与支持。当前"预约发布"任务支持展示在手机和平板鸿蒙应用市场。后续会逐渐支持在更多设备上展示，敬请期待。

**6.创建"预约发布"任务时系统提示"基础信息不完整"该怎么办？**

通常是因为开发者中心中的应用基础信息填写有误或填写不完整（例如标签填错）。请前往开发者中心界面检查并完善相关信息。

