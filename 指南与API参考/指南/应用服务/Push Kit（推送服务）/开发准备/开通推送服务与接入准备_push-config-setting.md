# 开通推送服务与接入准备

在开通和接入推送服务前，请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"创建项目和应用工程。
> 说明
>
> 从HarmonyOS NEXT Developer Beta2起，开发者接入推送服务无需配置公钥指纹和Client ID。

## 开通步骤

在开发调试或发布使用推送服务能力的应用前，需在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)为项目开通推送服务。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/vbMoEEopS3yNCYxQsmOIwQ/zh-cn_image_0000002812746248.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D74362F9AE63729009A2C95D40E53F70DDF270FEE8F6685F1957F4EB8C3D131)
2. 在项目列表中找到目标项目，在项目下的应用列表中选择需要配置推送服务参数的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/EZ-AlA69QOWJ2I9Gdwu_HA/zh-cn_image_0000002840746091.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD8F4B755245AABCC37B1E8A23C9534EBD42118B4AC6BCEAF8679A8EB9BAA09C)
3. 在左侧导航栏选择"增长 > 推送服务"，点击"立即开通"，在弹出的提示框中点击"确定"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/mo0j0sc5QkesV7vB28LR_g/zh-cn_image_0000002840626101.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=326C1D945F7EF98C956C3A11F03C09E7B8C22E4957637CF45DB25D37F2AEFE3D)
   > 说明
   >
   > 推送服务权益为项目级。如果项目中已有其他应用开通过推送服务，则添加新应用时无需再次开通。
4. 若项目当前未配置数据处理位置，系统会弹出提示，在提示框中点击"确定"，然后在弹出的窗口中完成数据处理位置的设置，最后点击"确定"。

   后续需要重新设置或更新，可以参见[设置数据处理位置](#可选设置数据处理位置)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/8eObeV6SR_uXfXgWRz9KrQ/zh-cn_image_0000002812586246.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=B290855297AE7F0ECDD59600050F51B2CC7F97072ABC8F8C2005BB3EB06B1BFE)
   > 说明
   > * 对于Wearable设备，推送服务支持的国家/地区请参见[支持的国家/地区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-country)，可根据应用的服务范围设定数据处理位置。
   > * 对于其他设备，推送服务仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），数据处理位置固定为中国。

完成以上步骤后，即为项目开通了推送服务。后续可在"项目设置 > 开放能力管理"查看**推送服务**，通过"增长 > 推送服务"设置通知、查阅报告或修改配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/M_FDqy5-SYy276zy5v064w/zh-cn_image_0000002812746250.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=2017212E5C4F749FC20232720A8974401C7F064F8644CE5B6DDD5C35D001C81A)

## 开发调试

开发调试前，需完成密钥和证书请求文件生成、调试证书和Profile申请、设备注册及签名配置。从DevEco Studio 6.0.0 Beta5起，可通过更高效的[自动签名](#自动签名推荐)方案完成以上配置，而之前版本还是需要通过使用[手动签名](#手动签名)方式完成。

### 自动签名（推荐）

[自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto)仅用于开发调试阶段，为开发者提供快速上手的调试测试方案，适用于绝大多数场景。复杂调试场景或应用发布请使用[手动签名](#手动签名)。

1. 在DevEco Studio中打开项目，点击右上角**项目结构** ，在"签名配置"页签中登录已注册待开发项目的[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)账号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/LIeodmCcTFGncJoEVhft6g/zh-cn_image_0000002840746093.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=23A4B4CC5708BFD7F8337DD496E885AAF46BBFE6738A10927E782EC64D6A9AA4)

   登录成功后界面如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/eiJzhCuMRwOsJridCjWKpg/zh-cn_image_0000002840626103.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DE55698B2F0C078EFF88CFC55DC74929D3433ED8F82DA3A90DA0328EF2F5898)
2. 勾选**自动生成签名文件** 和**关联已注册应用**（确保包名与项目中的应用包名一致）。

3. 滚动至页面底部，点击**开通开放能力**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/PTRdHX9lR6a7kN8s94_uiQ/zh-cn_image_0000002812586248.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CC877592A345BF8DD8F54D74CF8216B81B0F8FE9360AF56925A8AAD98F99EA8)

   在**能力管理** 页面勾选**Push Kit**并确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/02LfcpKaTF-5vnBj6osjbg/zh-cn_image_0000002812746252.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F831176FF44513A39891E07FBE39C9B885C0E359311D80D029695E3B8E4BCD8)

至此，即可在DevEco Studio中开始调试客户端代码。

### 手动签名

在[自动签名适用限制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto#section2511949371)场景下或涉及[应用发布](#应用发布)时，请使用[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。

1. 在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)官网上[申请调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-cert-0000002283256797)。
2. 在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)官网上[注册调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)。
3. 确保已按[开通步骤](#开通步骤)开通推送服务。
4. 在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)官网上[申请调试Profile文件](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-debug-profile-0000002248181278)。
5. 在DevEco Studio中[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual#section15586174616)。

详细步骤请参见[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。

## 应用发布

应用发布前，需完成发布签名的配置。先确保已按[开通步骤](#开通步骤)开通推送服务，然后重新[申请发布Profile文件](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)并完成[手动签名](#手动签名)。详情请参见[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/_cXixQgmTt-G2s43SEDI-g/zh-cn_image_0000002812746250.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=4790A433115D0A91EAB4E0DD014A7A474341FE2C3F3C5E485EFA2AC0F566B0AC)

## 申请推送场景化消息权益

推送服务支持多种场景化消息类型，其中部分场景化消息类型需要申请特殊权益才能正常发送，具体包括：通知消息自分类权益、推送语音播报消息权益、推送MDM消息权益和推送应用内通话消息权益。各权益申请方法详见[申请推送场景化消息权益](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-apply-right)。
> 说明
>
> 未申请通知消息自分类权益时，**Push Kit默认将通知消息分类为资讯营销类消息** 。资讯营销类消息每天可发送消息数量根据应用类型分为**2条** 或**5条**。若发送通知消息被频控，请尝试发送测试消息或申请自分类权益。

## （可选）配置消息回执

开发者可借助[消息回执](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-msg-receipt)获取消息下达端侧后的状态，定位问题等。通过"增长 > 推送服务 > 配置"，在"配置"页签开通或关闭项目级和应用级的[消息回执](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-msg-receipt)。
> 说明
>
> * 若项目级的消息回执权益开通，应用级的消息回执权益未开通，则该应用消息回执权益取项目级的。
>
> * 若项目级的消息回执权益开通，应用级的消息回执权益开通，则该应用消息回执权益取应用级的。

## （可选）设置数据处理位置

在[开通推送服务](#开通步骤)时会第一次设置数据处理位置，后续开发者可以在"项目设置 > 数据处理位置"页面重新设置或更新数据处理位置。
> 说明
>
> 如果设置的数据处理位置与服务器位置不一致，或者与应用所服务的用户所在地不一致，都可能导致推送消息无法下发。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"开发与服务"，在项目列表中选择对应的项目，左侧导航栏选择"项目设置"。

2. 在项目列表中点击需要设置数据处理位置的项目。

3. 进入"项目设置 > 数据处理位置"页面，点击"管理"。

4. 按需设置数据处理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/qkxR5icETiWsQ4tWEUHJHA/zh-cn_image_0000002840746095.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B64B0C000602EDAC3E395DF26812037E24BA12F50C4579CA065F1C665D19102)
5. 设置完成后，点击"保存"。

