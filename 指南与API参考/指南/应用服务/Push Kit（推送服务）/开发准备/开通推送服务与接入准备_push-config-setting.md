# 开通推送服务与接入准备

在开通和接入推送服务前，请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"创建项目和应用工程。
> 说明
>
> 从HarmonyOS NEXT Developer Beta2起，开发者接入推送服务无需配置公钥指纹和Client ID。

## 开通步骤

在开发调试或发布使用推送服务能力的应用前，需在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)为项目开通推送服务。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/RrzfU_0yS6aoD8UUEZYQUQ/zh-cn_image_0000002801308300.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D2DFA41AE771C5D11970CE8D55F9CC4382BFE4EEC39295A29D1D960A06B5264)
2. 在项目列表中找到目标项目，在项目下的应用列表中选择需要配置推送服务参数的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/8b6wmgCHQe2WnNEd02-d7w/zh-cn_image_0000002801148360.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BBF3B2670AA8F99208FE567ACC63CAB5D2AE35E35A9D8F6F3365FEA96DDDF18)
3. 在左侧导航栏选择"增长 > 推送服务"，点击"立即开通"，在弹出的提示框中点击"确定"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/B3FZPdT2S0WaQHVZGm2a2w/zh-cn_image_0000002829708215.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=383A0E569543A35889B6ADB86E1E5E321E3D1BC0302AC0BFD6C58071D51C5672)
   > 说明
   >
   > 推送服务权益为项目级。如果项目中已有其他应用开通过推送服务，则添加新应用时无需再次开通。
4. 若项目当前未配置数据处理位置，系统会弹出提示，在提示框中点击"确定"，然后在弹出的窗口中完成数据处理位置的设置，最后点击"确定"。

   后续需要重新设置或更新，可以参见[设置数据处理位置](#可选设置数据处理位置)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/ua9gSSNEQDaaMXsOmEElwg/zh-cn_image_0000002829748157.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C49690C62D1ECCB0ABF19700EA52FCD63E9E2371DACF69BDDAEC4AED71A51D88)
   > 说明
   > * 对于Wearable设备，推送服务支持的国家/地区请参见[支持的国家/地区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-country)，可根据应用的服务范围设定数据处理位置。
   > * 对于其他设备，推送服务仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），数据处理位置固定为中国。

完成以上步骤后，即为项目开通了推送服务。后续可在"项目设置 > 开放能力管理"查看**推送服务**，通过"增长 > 推送服务"设置通知、查阅报告或修改配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/eD-NhLJFT7O0-fI3oFGoKA/zh-cn_image_0000002801308302.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=40AE5D807D04F7E4C9B20924E574BB931B8BEEA75777030FB02E34A0CAB89106)

## 开发调试

开发调试前，需完成密钥和证书请求文件生成、调试证书和Profile申请、设备注册及签名配置。从DevEco Studio 6.0.0 Beta5起，可通过更高效的[自动签名](#自动签名推荐)方案完成以上配置，而之前版本还是需要通过使用[手动签名](#手动签名)方式完成。

### 自动签名（推荐）

[自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing#section18815157237)仅用于开发调试阶段，为开发者提供快速上手的调试测试方案，适用于绝大多数场景。复杂调试场景或应用发布请使用[手动签名](#手动签名)。

1. 在DevEco Studio中打开项目，点击右上角**项目结构** ，在"签名配置"页签中登录已注册待开发项目的[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)账号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/dfhl4OxNTuab5Yz_b5aZqQ/zh-cn_image_0000002801148362.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B29E7092CC09B11E1908F4AEDB9F6D29602FEF16D8E7CF04F5792E1980B5626)

   登录成功后界面如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/vZJAH2R-RTaBaRAijLaeaA/zh-cn_image_0000002829708217.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=06E2135445978C4C3B47249268B6BA15A5075E58792FBE30DEFC983637A1464A)
2. 勾选**自动生成签名文件** 和**关联已注册应用**（确保包名与项目中的应用包名一致）。

3. 滚动至页面底部，点击**开通开放能力**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/UrHAvBv6SP-mk2f5PUotyg/zh-cn_image_0000002829748159.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D013EFDDBB1105F574740647A7F578F2EBFF5EE21B792DA04CE9A1687101D84)

   在**能力管理** 页面勾选**Push Kit**并确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/V42b6uFIRIWHQyqgsfjklw/zh-cn_image_0000002801308304.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCFBB979BB266354D8B0F39A2AB8D1DA2E97A331D6298D08A5299B54F0A25918)

至此，即可在DevEco Studio中开始调试客户端代码。

### 手动签名

在[自动签名适用限制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing#section54361623194519)场景下或涉及[应用发布](#应用发布)时，请使用[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing#section297715173233)。

1. 在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)官网上[申请调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-cert-0000002283256797)。
2. 在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)官网上[注册调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)。
3. 确保已按[开通步骤](#开通步骤)开通推送服务。
4. 在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)官网上[申请调试Profile文件](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-debug-profile-0000002248181278)。
5. 在DevEco Studio中[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing#section1240072619462)。

详细步骤请参见[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing#section297715173233)。

## 应用发布

应用发布前，需完成发布签名的配置。先确保已按[开通步骤](#开通步骤)开通推送服务，然后重新[申请发布Profile文件](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)并完成[手动签名](#手动签名)。详情请参见[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/vHidVP6dQ5yn6_2N5sOiEw/zh-cn_image_0000002801308302.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D188FF339BE5967967D7C9089C0790736E8B617DFBB5C52A11E19F2BA9C7455)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/XiVmZ99kQamMvdN_KFEQCw/zh-cn_image_0000002801148364.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BE6F4D63E7E0CAD20B599FA45DB8CAC800D57FB477021ADD1B0AF89FC9474F8)
5. 设置完成后，点击"保存"。

