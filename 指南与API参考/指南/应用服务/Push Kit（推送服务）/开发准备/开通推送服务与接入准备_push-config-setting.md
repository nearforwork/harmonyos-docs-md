# 开通推送服务与接入准备

在开通和接入推送服务前，请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"创建项目和应用工程。
> 说明
>
> 从HarmonyOS NEXT Developer Beta2起，开发者接入推送服务无需配置公钥指纹和Client ID。

## 开通步骤

在开发调试或发布使用推送服务能力的应用前，需在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)为项目开通推送服务。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/HQKVy_jpQRiscRPOqQKqDg/zh-cn_image_0000002810525094.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=314ECFE5F5C4B0FB09C5EBD23F7AC65BFCADFC89188E3E057FB1261C75D26CE6)
2. 在项目列表中找到目标项目，在项目下的应用列表中选择需要配置推送服务参数的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/LgJ9LExsREKD_rrTfHh6TA/zh-cn_image_0000002838485027.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B24521A3D356723F2932A87DD568C08E33BE5F3297737333ECB5B5C06DD90BD)
3. 在左侧导航栏选择"增长 > 推送服务"，点击"立即开通"，在弹出的提示框中点击"确定"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/NBzyBgFyStyhiCvJ1HL3ZQ/zh-cn_image_0000002810365100.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFC08DA6773A9DBD2325EC16E1DBDF60240E8F0470EC9FC01CC0E393B812E60B)
   > 说明
   >
   > 推送服务权益为项目级。如果项目中已有其他应用开通过推送服务，则添加新应用时无需再次开通。
4. 若项目当前未配置数据处理位置，系统会弹出提示，在提示框中点击"确定"，然后在弹出的窗口中完成数据处理位置的设置，最后点击"确定"。

   后续需要重新设置或更新，可以参见[设置数据处理位置](#可选设置数据处理位置)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/yQflCwdQSd2TqmPXwmqhQw/zh-cn_image_0000002838524999.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=C253F4E3B3137B2E14E90A4BFC479778E12156F2598F8BB379B1445A264EABBA)
   > 说明
   > * 对于Wearable设备，推送服务支持的国家/地区请参见[支持的国家/地区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-country)，可根据应用的服务范围设定数据处理位置。
   > * 对于其他设备，推送服务仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），数据处理位置固定为中国。

完成以上步骤后，即为项目开通了推送服务。后续可在"项目设置 > 开放能力管理"查看**推送服务**，通过"增长 > 推送服务"设置通知、查阅报告或修改配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/McOmX0PMS4GyzBrtcbFfuA/zh-cn_image_0000002810525096.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5F20E8323DF95625BE4E38ABD4E1EFFA9331DBBD5F131671D3E68980A815F1B)

## 开发调试

开发调试前，需完成密钥和证书请求文件生成、调试证书和Profile申请、设备注册及签名配置。从DevEco Studio 6.0.0 Beta5起，可通过更高效的[自动签名](#自动签名推荐)方案完成以上配置，而之前版本还是需要通过使用[手动签名](#手动签名)方式完成。

### 自动签名（推荐）

[自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto)仅用于开发调试阶段，为开发者提供快速上手的调试测试方案，适用于绝大多数场景。复杂调试场景或应用发布请使用[手动签名](#手动签名)。

1. 在DevEco Studio中打开项目，点击右上角**项目结构** ，在"签名配置"页签中登录已注册待开发项目的[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)账号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/SpIWWY4tQ9mMHB1rNLPkSg/zh-cn_image_0000002838485029.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=327BE093C3E338E34BD63F854115072908266993168E4261C9A40A4964EB28A6)

   登录成功后界面如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/cNUuI0MZSTezRRm_bVLcvg/zh-cn_image_0000002810365102.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BEEF69499940F6E6C73E533B53D15906083F6108A576D5D76FA62C8F4CD80EA)
2. 勾选**自动生成签名文件** 和**关联已注册应用**（确保包名与项目中的应用包名一致）。

3. 滚动至页面底部，点击**开通开放能力**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/pW6v6ouySaqrCcZkYS7R0w/zh-cn_image_0000002838525001.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=18973F9F55E9A9486652786FD2796F86B224B5A1DADA0887960E3AC5C71B47BE)

   在**能力管理** 页面勾选**Push Kit**并确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/Au4msPGCRZmnxIHdO2WE3A/zh-cn_image_0000002810525098.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=94480B0534EA7DFBEFC5B116785D69A712D1DF49E74691045553F7FE3A330254)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/lar8HXO2TAec5PwdAigZ8g/zh-cn_image_0000002810525096.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=002370590C7D96F56FF64A3EFE8BF3507DD40A14282DDAA9177B8A2CBA4D42B6)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/1NjgVaSLRxeWN_Ga5qGdTQ/zh-cn_image_0000002838485031.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FCD37C7ACC7AF7CB197834F95F89FF9C7990B720BFB23D7F66D03339D310863)
5. 设置完成后，点击"保存"。

