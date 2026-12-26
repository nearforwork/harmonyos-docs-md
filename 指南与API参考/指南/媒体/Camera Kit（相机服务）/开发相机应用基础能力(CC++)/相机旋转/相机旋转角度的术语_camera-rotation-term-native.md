# 相机旋转角度的术语

在适配相机旋转角度中涉及设备方向、镜头角度、屏幕显示角度等多个术语，开发者可以了解相关概念，帮助理解框架的运作机制。

## 设备自然方向

**设备自然方向**指设备默认的使用方向，以手机为例，如图所示，手机的自然方向为竖屏且充电口向下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/5Pbj8z2PQzeAD3reUdIeaQ/zh-cn_image_0000002815578626.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2CCFF920999F47C48361450C23698E311CF59DED042318F1076444DBA627772)

## 屏幕显示方向

**屏幕显示方向**指当前用户视角下，设备正确的显示方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/ebPhSQSjRBCdP7EBP_0SxA/zh-cn_image_0000002843858369.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8ACCC48AA33BFB5A5FDD11F9BD3F1544CBBF940AE8EE196DE5EA0F0E66E6807)

## 屏幕旋转角度

显示设备的屏幕顺时针旋转角度，简称为**屏幕旋转角度**，即设备从自然方向到当前方向的顺时针夹角。

如图所示，图示夹角即为屏幕旋转角度，可通过[OH_NativeDisplayManager_GetDefaultDisplayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-manager-h#oh_nativedisplaymanager_getdefaultdisplayrotation)获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/QJYw68JNT6OIKVODu61-vw/zh-cn_image_0000002843778389.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BF43F545DF4398180B9E0FEB9F2C0DF30C9BA4A0A75DF21C40C2EDEE197FB7E)

## 相机镜头安装角度

**相机镜头安装角度**指相机采集图像方向到设备自然方向在顺时针方向的夹角。

以手机为例，手机后置相机传感器是横屏安装的，当手机在竖屏方向使用后置相机镜头拍摄时，相机采集到的原始图像方向如图所示。

此时图像需要顺时针旋转90度，才能与设备自然方向保持一致，所以**后置相机的镜头角度为90度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/VXdQO5OAQ96oJ1giQpoANg/zh-cn_image_0000002815738598.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=23828108C17C3738EBCA984B8570E8F0945FC4E0C940FEEB1860A041F97D8470)

而手机前置镜头，是朝向使用者的，当手机在竖屏方向使用前置相机镜头拍摄时，出图方向与后置出图方向互为镜像，如下图所示，**前置相机的镜头角度为270度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/kS_dYbmaRQyWBgA5ho2QEw/zh-cn_image_0000002815578628.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C336552F5B4F78E744C9D6794276E34DE16374D0FA29FB50E9DA867314FEBA3)

## 预览旋转角度

> 说明
>
> 开发者可参考以下章节，了解框架实现的机制，在实际开发过程中，推荐通过接口[获取预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation-native#预览)。

在预览时，图像旋转角度与屏幕显示旋转角度相关。系统将以原始图像方向为基线，根据相机镜头角度和屏幕显示补偿角度，旋转图像。

计算公式：图像旋转角度=镜头安装角度+屏幕显示补偿角度，屏幕显示补偿角度的值与屏幕旋转角度相等。

以手机设备为例展示相机在预览下如何处理图像，计算的角度设置给系统侧，作用于直接送显场景，应用自绘制参考[应用自绘制预览角度处理](#应用自绘制预览角度处理)。

|设备和镜头方向|处理过程示意图|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 90°+0° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/OS-tnhAoRRiMmEUPeARJXg/zh-cn_image_0000002843858371.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B57C5D5540C76C7D45A95D810210E6D6138E9203840D241C278B8008B32E27B5)|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/BJpx9WueSPaY_iCih9m59Q/zh-cn_image_0000002843778391.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=44DF3B01EDC453C863D24F135EA25596F2E0C2B24E0A49CE98CBC43D18C68E07)|
|**设备条件：** 手机竖屏、充电口向上。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 180°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 2 - **图像预览旋转角度 = 90°+180° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/laTdhUiSR3OpvznWzFiXxA/zh-cn_image_0000002815738600.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C75D50209575D4C52B3387C6BC91F0D06C933D68A9B5E88972EA12B47EC65A8)|
|**设备条件：** 手机横屏、充电口向右。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 270°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 3 - **图像预览旋转角度 = 90°+270° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/7es1VkaIRtSMrsrUe_NDjw/zh-cn_image_0000002815578630.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=39DEC128C44C345610183130CB1635E0E90DFBB40DFA7420B964285B1446A155)|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/EiytxeKRTXW19if0UZolaA/zh-cn_image_0000002843858373.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C66DA0223754D097664694E684533E2EF16B8329834CDCCF79F82DF57844F11)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 270°+90° =0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/FzEQDWU5RLSBxLBWCYOnzA/zh-cn_image_0000002843778393.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2826B663E3DE7BC49ABFDA82041D25C77690848D0F581D55D20767CF6B9C149)|
|**设备条件：** 手机竖屏、充电口向上。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 180°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 2 - **图像预览旋转角度 = 270°+180° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/AES_gvsgQHa9GBl1nZV4FA/zh-cn_image_0000002815738602.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=45B10FE57E188241E7376C8F9C17B982823F26490555E7B12E269790766CDA3F)|
|**设备条件：** 手机横屏、充电口向右。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 270°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 3 - **图像预览旋转角度 = 270°+270° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/cw_LpkR0Rq6gRADHndUyhg/zh-cn_image_0000002815578632.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4B1227F81DE59141AF8200F5A7C722EFB3807B046833678DA075FEF92CCA58D)|

## 应用自绘制预览角度处理

应用自绘制场景是指应用获取图片后，通过libyuv、GL等图形处理库进行二次处理，生成新的图像数据并送到显示设备进行渲染绘制。

常见的实现方式是通过使用[image_receiver_native.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-image-receiver-native-h)创建的回调流，应用层作为消费端，自行处理图片旋转等操作，以适应自绘制场景的预览角度需求。自绘制场景预览角度与[预览旋转角度](#预览旋转角度)中描述的场景存在细微差异。

主要差异体现在使用前置镜头拍摄预览的场景：

* 自绘制场景可以按照[预览旋转角度](#预览旋转角度)中的图示方式，先根据镜头的安装角度进行旋转，随后进行镜像处理，最后再次旋转以适应屏幕角度。然而，这种方式包含多个步骤，较为繁琐，不被推荐。

* 自绘制场景也可以采取先旋转再镜像的方式，这种方式需要考虑水平镜像和垂直镜像，具体的处理步骤如下图所示。

|设备和镜头方向|处理过程示意图|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/1VhuCDlqT4y7Rmaw9TTDMA/zh-cn_image_0000002843858375.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF22CA35CE4DB59550239B92AE9DA25E6F3D1D78BAF649C6C676ED0548685ED9)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 270°+90° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/seVpXxotQoi-B4fxXSJX2w/zh-cn_image_0000002843778395.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABC5828FAA518E96F24AB7F3B5EEA44565E45956A43962249EACDBB1C33D951F)|

## 拍照/录像角度

在拍照、录像时，图像旋转角度与设备重力方向（即设备旋转角度）相关。

* 使用后置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)+重力方向。

* 使用前置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)-重力方向。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 设备旋转角度 = 90° - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/6r80PYEOSgerutDCM5Woww/zh-cn_image_0000002815738604.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=774731B9439E9294EA7E733DF261E55839165B71FCF01E3AA161F148C049AB28)|

应用需要监听[OH_Sensor_Subscribe](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-sensor-h#oh_sensor_subscribe)，获取重力传感器在x、y、z三个方向上的数据，计算得出设备旋转角度，请参考[计算设备旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation-native#计算设备旋转角度)。

