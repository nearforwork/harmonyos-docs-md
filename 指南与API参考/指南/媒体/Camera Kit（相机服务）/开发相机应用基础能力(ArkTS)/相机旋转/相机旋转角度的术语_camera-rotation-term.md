# 相机旋转角度的术语

在适配相机旋转角度中涉及设备方向、镜头角度、屏幕显示角度等多个术语，开发者可以了解相关概念，帮助理解框架的运作机制。

## 设备自然方向

**设备自然方向**指设备默认的使用方向，以手机为例，如图所示，手机的自然方向为竖屏且充电口向下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/LLIuFU5tTVipTOjaJ05SFA/zh-cn_image_0000002797992340.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DC49269E6FA6CE89E2A036E6CF28A90C7B4D5463C6952F3DA7A3552E317A272)

## 屏幕显示方向

**屏幕显示方向**指当前用户视角下，设备正确的显示方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/rqcYE6-rR5WNtS46z1n4zQ/zh-cn_image_0000002826632207.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=591ED472F16F6598C1E3BB59EEE346FBC061F7F4ADABAFBD9D04D49508867AF7)

## 屏幕旋转角度

显示设备的屏幕顺时针旋转角度，简称为**屏幕旋转角度**，即设备从自然方向到当前方向的顺时针夹角。

如图所示，图示夹角即为屏幕旋转角度，可通过[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性)获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/Y0omhSDaRROVI1jwfngKNw/zh-cn_image_0000002826512267.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=97D70351EE9E90E4FE5C7EAC8B69CF310D5EB5582250F590C0B8194C65151B3A)

## 相机镜头安装角度

**相机镜头安装角度**指相机采集图像方向到设备自然方向在顺时针方向的夹角。

以手机为例，手机后置相机传感器是横屏安装的，当手机在竖屏方向使用后置相机镜头拍摄时，相机采集到的原始图像方向如图所示。

此时图像需要顺时针旋转90度，才能与设备自然方向保持一致，所以**后置相机的镜头角度为90度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/UVDj_UkcTOqhbh6pDA6x-g/zh-cn_image_0000002798152270.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=321D150720AFD5C991D4B2E6288F18DE65C569AB4E0414176863544E29DBEA30)

而手机前置镜头，是朝向使用者的，当手机在竖屏方向使用前置相机镜头拍摄时，出图方向与后置出图方向互为镜像，如下图所示，**前置相机的镜头角度为270度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/CzSEuWrIQg-kl3BlVt4Ujg/zh-cn_image_0000002797992342.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A3C4B56A381F3C39FA8784DB5E89CEE72D964060A4CD7A79CB600B0F7ECEDD8)

## 预览旋转角度

> 说明
>
> 开发者可参考以下章节，了解框架实现的机制，在实际开发过程中，推荐通过接口[获取预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#预览)。

在预览时，图像旋转角度与屏幕显示旋转角度相关。系统将以原始图像方向为基线，根据相机镜头角度和屏幕显示补偿角度，旋转图像。

计算公式：图像旋转角度=镜头安装角度+屏幕显示补偿角度，屏幕显示补偿角度的值与屏幕旋转角度相等。

以手机设备为例展示相机在预览下如何处理图像，计算的角度设置给系统侧，作用于直接送显场景，应用自绘制参考[应用自绘制预览角度处理](#应用自绘制预览角度处理)。

|设备和镜头方向|处理过程示意图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 90°+0° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/nub2q4HSTuKG-mUohzESzw/zh-cn_image_0000002826632209.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=29241FFDE7469CEBD9D0F260A3E5311811BCFE2DD0E145B3FB7F2E30310248C1)|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/VffnxIx6TeOqrc0-VYKDFQ/zh-cn_image_0000002826512269.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=C696E5CBDCA8E48D7B83E2AEB7A94FB074C5C10F1FDF014CD1508E00FF6CB1DF)|
|**设备条件：** 手机竖屏、充电口向上。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 180°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 2 - **图像预览旋转角度 = 90°+180° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/nrYdLibSTTaXc_ezHBPd1w/zh-cn_image_0000002798152272.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=C454F63A3BABB4CD5F87089908719057578F17E4F5240676355DB65487722F88)|
|**设备条件：** 手机横屏、充电口向右。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 270°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 3 - **图像预览旋转角度 = 90°+270° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/mTaGgUZSSyGK3gl5Sw5ZRw/zh-cn_image_0000002797992344.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F5C7538264365883B24EBF9BB7EAACCEF254968D98351AB7EE8FAD3CA8FEE04)|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/zBbeEc5gRg6PlQgYr0_WXg/zh-cn_image_0000002826632211.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AB7EE1C45BCB293883765B9BD207CE4005E2CD97CFCB4B6175613DAE18F15BA)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 270°+90° =0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/d17INYABTaKzVvrlhrUXdA/zh-cn_image_0000002826512271.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AAEF8015478F1A78B14B9847576EC9C59AFDBCD08D73B8068E9784E8DF6C5BF)|
|**设备条件：** 手机竖屏、充电口向上。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 180°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 2 - **图像预览旋转角度 = 270°+180° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/7IDZWyU8QM6ZR8h2Mce_tw/zh-cn_image_0000002798152274.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=F77882E47F58965199DD463052CDA999B8E68CBDD599E832D5447A15F0EA844C)|
|**设备条件：** 手机横屏、充电口向右。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 270°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 3 - **图像预览旋转角度 = 270°+270° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/Oees9WLmRj27pCgSFO83iA/zh-cn_image_0000002797992346.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BD3C1752A2D8A6EF19F3989AEAC138EC3A71DB99247F95EA5906A3417B08C77)|

## 应用自绘制预览角度处理

应用自绘制场景是指应用获取图片后，通过libyuv、GL等图形处理库进行二次处理，生成新的图像数据并送到显示设备进行渲染绘制。

常见的实现方式是通过使用imageReceiver创建的回调流，应用层作为消费端，自行处理图片旋转等操作，以适应自绘制场景的预览角度需求。自绘制场景预览角度与[预览旋转角度](#预览旋转角度)中描述的场景存在细微差异。

主要差异体现在使用前置镜头拍摄预览的场景：

* 自绘制场景可以按照[预览旋转角度](#预览旋转角度)中的图示方式，先根据镜头的安装角度进行旋转，随后进行镜像处理，最后再次旋转以适应屏幕角度。然而，这种方式包含多个步骤，较为繁琐，不被推荐。

* 自绘制场景也可以采取先旋转再镜像的方式，这种方式需要考虑水平镜像和垂直镜像，具体的处理步骤如下图所示，代码实现可参考[自绘制场景预览角度的归一化处理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#自绘制场景预览角度的归一化处理)。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/79DK35EfTd2EE28V2fa6_Q/zh-cn_image_0000002826632213.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=27958790B82AA0AB15EFC2C2CB4DBFE00BACC87F7A4F095CC8F93DB09C92B45B)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 270°+90° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/4o2GJyOYS_-KOIVTXFE4jg/zh-cn_image_0000002826512273.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA6ED54F1468B32D11B74E983A2BFEEC066ABE0FB56AEF1721B8232106E87967)|

## 拍照/录像角度

在拍照、录像时，图像旋转角度与设备重力方向（即设备旋转角度）相关。

* 使用后置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)+重力方向。

* 使用前置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)-重力方向。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 设备旋转角度 = 90° - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/e1HPWnqDTG-GwyBC9f2kVQ/zh-cn_image_0000002798152276.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=13131292539A9E12FAEDC9009577C522A987E5DD3FFF77B75BC4BFB7C7413344)|

应用需要监听[SensorId.GRAVITY](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-sensor#sensoronsensoridgravity9)事件，获取重力传感器在x、y、z三个方向上的数据，计算得出设备旋转角度，请参考[计算设备旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#计算设备旋转角度)。

