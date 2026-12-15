# 相机旋转角度的术语

在适配相机旋转角度中涉及设备方向、镜头角度、屏幕显示角度等多个术语，开发者可以了解相关概念，帮助理解框架的运作机制。

## 设备自然方向

**设备自然方向**指设备默认的使用方向，以手机为例，如图所示，手机的自然方向为竖屏且充电口向下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/Xo2e6kDuT9GBcOHbYvnRvg/zh-cn_image_0000002806145956.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CDE133B3362626E2C92FFDC44D5D53C7CBC4DF7A90161A4A2A187759DD25229)

## 屏幕显示方向

**屏幕显示方向**指当前用户视角下，设备正确的显示方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/1Vj3I23VS0Civ0ZoPrebnQ/zh-cn_image_0000002834385715.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=431D348C0B74CCB6F4A7F5FF3621CD845984D239CCBF08AF32DDDA1A0DD4B763)

## 屏幕旋转角度

显示设备的屏幕顺时针旋转角度，简称为**屏幕旋转角度**，即设备从自然方向到当前方向的顺时针夹角。

如图所示，图示夹角即为屏幕旋转角度，可通过[OH_NativeDisplayManager_GetDefaultDisplayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-manager-h#oh_nativedisplaymanager_getdefaultdisplayrotation)获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/LUDtVSMnSEOLm67HV2z3TA/zh-cn_image_0000002805986026.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=F677D5EC41E6C42201AEE139A1A32FA1F65800238C494D258FDFDBE6D07595E8)

## 相机镜头安装角度

**相机镜头安装角度**指相机采集图像方向到设备自然方向在顺时针方向的夹角。

以手机为例，手机后置相机传感器是横屏安装的，当手机在竖屏方向使用后置相机镜头拍摄时，相机采集到的原始图像方向如图所示。

此时图像需要顺时针旋转90度，才能与设备自然方向保持一致，所以**后置相机的镜头角度为90度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/ZoTIlnGXRQm9JBNaFvpPpw/zh-cn_image_0000002834465709.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F905488A43E25EA744D1B55ABC000FCC6923B7A825F4E4357A2B2D2750102B1)

而手机前置镜头，是朝向使用者的，当手机在竖屏方向使用前置相机镜头拍摄时，出图方向与后置出图方向互为镜像，如下图所示，**前置相机的镜头角度为270度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/vYHLzoexQxeMQ3-bkgJOEA/zh-cn_image_0000002806145958.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AF4FB04C0D57EAC0564422982A96B7887DE8055B42B7C5F0CECBEFAA7E8D7AD)

## 预览旋转角度

> 说明
>
> 开发者可参考以下章节，了解框架实现的机制，在实际开发过程中，推荐通过接口[获取预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation-native#预览)。

在预览时，图像旋转角度与屏幕显示旋转角度相关。系统将以原始图像方向为基线，根据相机镜头角度和屏幕显示补偿角度，旋转图像。

计算公式：图像旋转角度=镜头安装角度+屏幕显示补偿角度，屏幕显示补偿角度的值与屏幕旋转角度相等。

以手机设备为例展示相机在预览下如何处理图像，计算的角度设置给系统侧，作用于直接送显场景，应用自绘制参考[应用自绘制预览角度处理](#应用自绘制预览角度处理)。

|设备和镜头方向|处理过程示意图|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 90°+0° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/wDHTfDYCRdatLrfLoogU-w/zh-cn_image_0000002834385717.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAE38A61C48F49BD96E014F8B22876CE68B4E892398B758077AB6E38EF6E16D3)|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ZDs7TrtSSpKqCWwoVYh9MQ/zh-cn_image_0000002805986028.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AEC730C4B923971CA95897088CD4E2402C7D90B3F17F20DC354CEB5A2179014)|
|**设备条件：** 手机竖屏、充电口向上。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 180°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 2 - **图像预览旋转角度 = 90°+180° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/RA7vE3xQQiCI0-ztruhrMQ/zh-cn_image_0000002834465711.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=92DC654A72E10EABAA7A9BE600CFE82A52EEE88196B2AE31EB598D9B4CFEB46A)|
|**设备条件：** 手机横屏、充电口向右。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 270°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 3 - **图像预览旋转角度 = 90°+270° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/WfCZ8dzXQiCRs2ou7R8Q9Q/zh-cn_image_0000002806145960.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BDFDE900DFE271910899E6705452C15C4C12B36F0EC599C980D30633E0ED219)|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/RbamCYKfQvi0vwA5Uwi_bA/zh-cn_image_0000002834385721.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=05C61AB999F9EE21096CA70D106E91F8AA82C2A7929195B1ED088497B1A61956)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 270°+90° =0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/lEmn4etgTOSINEWj3YVyvg/zh-cn_image_0000002805986030.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BBD56375BB47BDBABB703103B9B16D4EAD54A4ADA2E7033C085876B3DD8DB97)|
|**设备条件：** 手机竖屏、充电口向上。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 180°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 2 - **图像预览旋转角度 = 270°+180° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/BReoacnHTzO1E4UXk5XJsw/zh-cn_image_0000002834465713.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=F260696887BAFCAAC671E2A309AA70BF28824D8BECC56399023BCF009136A3E3)|
|**设备条件：** 手机横屏、充电口向右。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 270°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 3 - **图像预览旋转角度 = 270°+270° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/dO0liSEFR3SZsXwD6msW5g/zh-cn_image_0000002806145962.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=882B09ADD008EBBD4CB150796FB1E580DE3ACB1C2537FF26F9E7E63F9C9ECF3C)|

## 应用自绘制预览角度处理

应用自绘制场景是指应用获取图片后，通过libyuv、GL等图形处理库进行二次处理，生成新的图像数据并送到显示设备进行渲染绘制。

常见的实现方式是通过使用[image_receiver_native.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-image-receiver-native-h)创建的回调流，应用层作为消费端，自行处理图片旋转等操作，以适应自绘制场景的预览角度需求。自绘制场景预览角度与[预览旋转角度](#预览旋转角度)中描述的场景存在细微差异。

主要差异体现在使用前置镜头拍摄预览的场景：

* 自绘制场景可以按照[预览旋转角度](#预览旋转角度)中的图示方式，先根据镜头的安装角度进行旋转，随后进行镜像处理，最后再次旋转以适应屏幕角度。然而，这种方式包含多个步骤，较为繁琐，不被推荐。

* 自绘制场景也可以采取先旋转再镜像的方式，这种方式需要考虑水平镜像和垂直镜像，具体的处理步骤如下图所示。

|设备和镜头方向|处理过程示意图|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/e731L-yQRoCfd80M9j5x7g/zh-cn_image_0000002834385723.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF11C6A252F34E17C3723ED7ACEA3815588E25B184A59A133E99C72CFD8487A0)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 270°+90° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/17iex1dgQ7yuanGe8cFiVw/zh-cn_image_0000002805986032.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=68E5C438D1F57964922AAF2BFD1FFBCAFCF844EF1549C8EE753736CF6A3D23C8)|

## 拍照/录像角度

在拍照、录像时，图像旋转角度与设备重力方向（即设备旋转角度）相关。

* 使用后置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)+重力方向。

* 使用前置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)-重力方向。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 设备旋转角度 = 90° - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/AyyjMhDGSCGQ0UpopQ-Bhg/zh-cn_image_0000002834465715.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CAB6F5B6A43CAB2A614DA3EDEF30D542D7EB609BE61171E976E9BF6ECCB74FF)|

应用需要监听[OH_Sensor_Subscribe](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-sensor-h#oh_sensor_subscribe)，获取重力传感器在x、y、z三个方向上的数据，计算得出设备旋转角度，请参考[计算设备旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation-native#计算设备旋转角度)。

