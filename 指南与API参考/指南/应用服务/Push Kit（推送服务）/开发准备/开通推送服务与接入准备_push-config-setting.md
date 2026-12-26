# 开通推送服务与接入准备

在开通和接入推送服务前，请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"创建项目和应用工程。
> 说明
>
> 从HarmonyOS NEXT Developer Beta2起，开发者接入推送服务无需配置公钥指纹和Client ID。

## 开通步骤

在开发调试或发布使用推送服务能力的应用前，需在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)为项目开通推送服务。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/MPxZOjvLQgGcMq_JPEifYw/zh-cn_image_0000002843858969.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=F36027FFF0EFE482BF752717454DB3C02941E4A8698A66C5535DB65635C69821)
2. 在项目列表中找到目标项目，在项目下的应用列表中选择需要配置推送服务参数的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/kCMa9pC-SiCb3u78cO_diQ/zh-cn_image_0000002843778989.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=B278CBDD5E0ADD48BE60E2EE9A0348AB080F498EED436753106A0AC5C4D21070)
3. 在左侧导航栏选择"增长 > 推送服务"，点击"立即开通"，在弹出的提示框中点击"确定"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/w5mWcZfeQ7iEbPyW5B0vPg/zh-cn_image_0000002815739198.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=92CF757F25F6A5E4BBD958065C039AC539C11821B3382ABC8FAC7EF2280F419F)
   > 说明
   >
   > 推送服务权益为项目级。如果项目中已有其他应用开通过推送服务，则添加新应用时无需再次开通。
4. 若项目当前未配置数据处理位置，系统会弹出提示，在提示框中点击"确定"，然后在弹出的窗口中完成数据处理位置的设置，最后点击"确定"。

   后续需要重新设置或更新，可以参见[设置数据处理位置](#可选设置数据处理位置)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/05YgLahET3uhiDsuL8r7eA/zh-cn_image_0000002815579228.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBEEACE3533BC0AF13B75231EA8AA10F65AE80DFC4049FA33325DF2B8310DBD2)
   > 说明
   > * 对于Wearable设备，推送服务支持的国家/地区请参见[支持的国家/地区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-country)，可根据应用的服务范围设定数据处理位置。
   > * 对于其他设备，推送服务仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），数据处理位置固定为中国。

完成以上步骤后，即为项目开通了推送服务。后续可在"项目设置 > 开放能力管理"查看**推送服务**，通过"增长 > 推送服务"设置通知、查阅报告或修改配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/L4junAqCTQmk1B0thskp4A/zh-cn_image_0000002843858971.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=68116127F6E196130C9A4D304355FDECA4C65447821E62103DF60D8283FF027C)

## 开发调试

开发调试前，需完成密钥和证书请求文件生成、调试证书和Profile申请、设备注册及签名配置。从DevEco Studio 6.0.0 Beta5起，可通过更高效的[自动签名](#自动签名推荐)方案完成以上配置，而之前版本还是需要通过使用[手动签名](#手动签名)方式完成。

### 自动签名（推荐）

[自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto)仅用于开发调试阶段，为开发者提供快速上手的调试测试方案，适用于绝大多数场景。复杂调试场景或应用发布请使用[手动签名](#手动签名)。

1. 在DevEco Studio中打开项目，点击右上角**项目结构** ，在"签名配置"页签中登录已注册待开发项目的[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)账号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/LimFMfd8Tpejg95v2SjZCw/zh-cn_image_0000002843778991.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=E72940CEF65D32E1F42A709FFF98E894BCD88667062AD0D5C464E4B9C81EED3E)

   登录成功后界面如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/Y6JuEhCpSi6YOhEr8VmgKA/zh-cn_image_0000002815739200.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F2C873D5AB786B5EB7C2C35E5DD252A770AD23B5EBFCFAB2A1CCB4AE061E6E0)
2. 勾选**自动生成签名文件** 和**关联已注册应用**（确保包名与项目中的应用包名一致）。

3. 滚动至页面底部，点击**开通开放能力**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/rsLo4yOnTnihXZbJ5FRQTQ/zh-cn_image_0000002815579230.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=352090C07D442648610448BC00E010EBF67251F552929BDED57AC9D8C994CA83)

   在**能力管理** 页面勾选**Push Kit**并确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/yqRXA-NjQWqqB-EPIlWJRg/zh-cn_image_0000002843858973.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDA964E3A1406E2E94E7305B21B1B86F96409DD6AC9594A50B41F982A42A9782)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/97h5dyZnTE2gAFu_5XNvnQ/zh-cn_image_0000002843858971.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEFC75B5AF300AD7255D22297AF7812A3ECF537D7ACBF27B2576265FE3B145F6)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/_miRa4apQAmmZmhmtSh3rw/zh-cn_image_0000002843778993.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=AADF9963B735B46291D4CE865D8CA593FC1F3F10DB65EAA5EDB1A8C19946D14C)
5. 设置完成后，点击"保存"。

