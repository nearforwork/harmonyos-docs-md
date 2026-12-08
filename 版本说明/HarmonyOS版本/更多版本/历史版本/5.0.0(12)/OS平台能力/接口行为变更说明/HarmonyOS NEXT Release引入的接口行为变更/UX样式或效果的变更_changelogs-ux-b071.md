# UX样式或效果的变更

## showToast接口TOP_MOST模式行为变更

**变更原因**

toast层级过高，会挡住权限弹窗等敏感内容，存在安全隐患。

**变更影响**

此变更涉及应用适配。

API version 12及以后，TOP_MOST模式弹出的Toast的层级发生改变，即：

变更前：Toast层级较高，可以悬浮显示在输入法、系统授权弹窗之上。输入法弹出后不避让，保持在原来的位置。

变更后：

1. Toast不能悬浮显示在输入法之上，如果Toast与输入法有重叠，则将Toast避让到输入法上方固定80vp处。
2. Toast在系统敏感内容显示时不显示或被覆盖。
3. 在画中画窗口和悬浮窗中不支持创建TOP_MOST模式的Toast。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/UogC6LHBQmaxU6jnvnLG-Q/zh-cn_image_0000002087445937.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=326E1379EDB9DE40B5392035E118EAF70FB270FDF940CC90F246428A7E500D2D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/AzlZdhWERq2Lu2KlywZryA/zh-cn_image_0000002051328526.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=346B9E075533D2A3EDE1364151EE6F362C901F5CB210F6D6C45D5F9B13B93027)|

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/5sgcc8LuQHG6TS-QMGgsew/zh-cn_image_0000002087327329.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAA08586F66BC3CB910FAAFD9C137F9AF2C4F8F8CBD247F9D3E3CACAD19996A0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/d400vazjRwqT9dND1uOZyg/zh-cn_image_0000002051486834.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E483126F9DB9C446A71E35ECA82B9D6FF1DFC11F23B42869EF26CCB16C625DA)|

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/bGkBCaOMQt6f9cx-Xts9gA/zh-cn_image_0000002087445941.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=283E38DEE623D5FED61D082A847989464FD24DE0B3B06B84A09182C72D569B78)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/XrA0syl0TiSW9RlpiZRZag/zh-cn_image_0000002051328530.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=0416A03EE05317BAEA5ADFD168BEF75E7EA7963A50CD709326F0BEBDB5DC60B2)|

**起始API Level**

11

**变更的接口/组件**

showToast接口

**适配指导**

1. 对于输入法的场景，开发者可以设置高度将Toast放到合适的位置，主动避开输入法。
2. 对于敏感内容的场景，开发者无法适配。
3. 对于画中画和悬浮窗的场景，开发者可以改为使用DEFAULT模式。

## 模态UIExtension创建默认行为变更

**访问级别**

公开接口

**变更原因**

通过各个应用或者kit提供的开放能力创建出来的模态UIExtension，可能被三方应用组件或窗口遮挡，造成安全风险。

各个应用或者kit是通过CreateModalUIExtension这个系统接口来创建模态UIExtension，

本质上是这个接口的默认行为发生了变化

**变更影响**

此变更涉及应用适配。

模态UIExtension不允许被不安全窗口遮挡，拉起模态UIExtension时，会隐藏三方应用已创建的不安全窗口和组件，并阻止三方应用创建新的不安全窗口

变更前后行为如下表所示：

|变更前|变更后|
|:-------------------|:---------------------|
|允许不安全窗口遮挡，允许三方应用组件遮挡|不允许不安全窗口遮挡，不允许三方应用组件遮挡|

不安全窗口的定义新增宿主创建的Dialog窗口，变更前后不安全窗口包含的窗口类型如下表所示。

|变更前|变更后|
|:------------------|:-----------------------------------|
|非系统全局悬浮窗 宿主创建的非系统子窗|非系统全局悬浮窗 宿主创建的非系统子窗 宿主创建的非系统Dialog窗口|

**变更前**：

图中的分享框就是一个模态UIExtension，该组件弹出后，带有"Sub Window"字样的子窗不会被隐藏，并且盖在分享框的上面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/BdU69R4SSWeHr94z7g2L2Q/zh-cn_image_0000002078063544.gif?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6E9E3251B6CC084E851439C34F463225F6C3F1D1C4D7619CDE936DEA22C5021 "点击放大")

**变更后**：

图中的分享框就是一个模态UIExtension，该组件弹出后，带有"Sub Window"字样的子窗被隐藏，关闭分享框后这个子窗重新展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/pfzjUYPLQqCT5D0IdxpN3w/zh-cn_image_0000002113588317.gif?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=BABEAC2716CE6168163C60BE7ACBDC5D31AF03322984A73A1A5DD5EB4DBB8415 "点击放大")

**起始API Level**

11

**变更的接口/组件**

|kit名称|接口名/组件名|
|:----------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Core File Kit|DocumentViewPicker组件|
|Store Kit|productViewManager.loadService productViewManager.loadProduct|
|Media Library Kit|PhotoAccessHelper.createDeleteRequest PhotoAccessHelper. removeAssets PhotoAccessHelper.showAssetsCreationDialog PhotoAccessHelper.createAssetWithShortTermPermission PhotoAccessHelper.select|
|Scan Kit|scanBarcode.startScanForResult|
|Ads Kit|advertising.showAd|
|ShareKit|SystemShare.show|
|Map Kit|sceneMap.chooseLocation sceneMap.queryLocation sceneMap.selectDistrict|
|Account Kit|authentication.executeRequest.LoginWithHuaweiID authentication.executeRequest.AuthorizationWithHuaweiID extendService.verifyAccount extendService.startAccountCenter loginComponent.LoginWithHuaweiIDButton loginComponent.LoginPanel loginComponent.startFacialRecognitionVerification realName.startFacialRecognitionVerification shippingAddress.chooseAddress minorsProtection.verifyMinorsProtectionCredential minorsProtection.leadToTurnOnMinorsMode minorsProtection.leadToTurnOffMinorsMode|
|ArkUI|TextInput输入框组件(仅系统密码自动填充服务场景涉及, InputType设置为USER_NAME/Password/NEW_PASSWORD类型)|

**适配指导**

默认行为变更，应注意变更后的行为是否对整体应用逻辑产生影响。

## 安全控件offset属性设置行为变更

**变更原因**

应用在集成安全控件时，安全控件通过offset属性设置相对父组件的偏移后，若被父组件裁剪不能完整显示时，其仍可响应点击授权，存在隐私安全风险，可能被恶意应用利用。
> 说明
>
> 该变更在10月18日更新的系统ROM版本引入，ROM版本号为NEXT.0.0.72。

**变更影响**

此变更涉及应用适配。

变更前：

应用在集成安全控件时，安全控件通过offset属性设置相对父组件的偏移后，且被父组件裁剪不能完整显示时，其仍可响应点击授权。

例如：

安全控件设置offset属性后被父组件裁剪不能完整显示时，安全控件仍可响应点击授权。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/31NeSj-qT7KqklpiB2G_vg/zh-cn_image_0000002087445945.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B8FFFEA944396731433CFE39E04CB78EC385D119FF9B72E980F93227631AB66)

变更后：

应用在集成安全控件时，安全控件通过offset属性设置相对父组件的偏移后，且被父组件裁剪不能完整显示时，其不可响应点击授权。

例如：

安全控件设置offset属性后被父组件裁剪不能完整显示时，安全控件不响应点击授权。

**起始API Level**

10

**变更的接口/组件**

@internal/component/ets/location_button.d.ts中 LocationButton接口。

@internal/component/ets/save_button.d.ts中 SaveButton接口。

@internal/component/ets/paste_button.d.ts中 PasteButton接口。

**适配指导**

安全控件设置offset属性后被父组件裁剪不能完整显示时，可通过调整offset({x: value, y: value})中x或y值，使得安全控件完整显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/YMJRrje5Rqi0YPbDev6SiQ/zh-cn_image_0000002051328534.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=F39CAE49FEE76B07F9408AE8010CBBE57D17663084188418F0442199F801B9C8)

