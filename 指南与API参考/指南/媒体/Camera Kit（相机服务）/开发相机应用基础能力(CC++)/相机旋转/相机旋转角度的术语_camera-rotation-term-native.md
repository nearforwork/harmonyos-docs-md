# 相机旋转角度的术语

在适配相机旋转角度中涉及设备方向、镜头角度、屏幕显示角度等多个术语，开发者可以了解相关概念，帮助理解框架的运作机制。

## 设备自然方向

**设备自然方向**指设备默认的使用方向，以手机为例，如图所示，手机的自然方向为竖屏且充电口向下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/qMR85fY0TN2_h0VlRaILFQ/zh-cn_image_0000002797992340.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D918DD4A51A8E2F218EBE88CEAD18B338414BBF31924B4ECEDD91F551D18A65)

## 屏幕显示方向

**屏幕显示方向**指当前用户视角下，设备正确的显示方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/s5pDrFHER1yyxSoo5gQp6Q/zh-cn_image_0000002826632207.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BDFD0ACC03D4A49F3FC76A3A9CE0A4D5D1292AC18B625F19AC9B6DCB2708EBC)

## 屏幕旋转角度

显示设备的屏幕顺时针旋转角度，简称为**屏幕旋转角度**，即设备从自然方向到当前方向的顺时针夹角。

如图所示，图示夹角即为屏幕旋转角度，可通过[OH_NativeDisplayManager_GetDefaultDisplayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-manager-h#oh_nativedisplaymanager_getdefaultdisplayrotation)获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/79_LsV0vR9O9iHIJ2uHChg/zh-cn_image_0000002826512267.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=F93FAD67CF0B36034ECCB50072255DE0B5C66E2BEF2B6A2C22C921945E532D06)

## 相机镜头安装角度

**相机镜头安装角度**指相机采集图像方向到设备自然方向在顺时针方向的夹角。

以手机为例，手机后置相机传感器是横屏安装的，当手机在竖屏方向使用后置相机镜头拍摄时，相机采集到的原始图像方向如图所示。

此时图像需要顺时针旋转90度，才能与设备自然方向保持一致，所以**后置相机的镜头角度为90度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/P1nqCFlQTyCpaFheYsZLWQ/zh-cn_image_0000002798152270.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=11269C5E3DDC1FA2F3A684F21A87323B816233C6B3C5393287D9497CF55DF554)

而手机前置镜头，是朝向使用者的，当手机在竖屏方向使用前置相机镜头拍摄时，出图方向与后置出图方向互为镜像，如下图所示，**前置相机的镜头角度为270度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/_X3MBTbnSU6efQyRTQaGsg/zh-cn_image_0000002797992342.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A5E94CA97AA44FE96CCE0F59B3ACC13A6B0B24A146A2224E01A7B75E3746D15)

## 预览旋转角度

> 说明
>
> 开发者可参考以下章节，了解框架实现的机制，在实际开发过程中，推荐通过接口[获取预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation-native#预览)。

在预览时，图像旋转角度与屏幕显示旋转角度相关。系统将以原始图像方向为基线，根据相机镜头角度和屏幕显示补偿角度，旋转图像。

计算公式：图像旋转角度=镜头安装角度+屏幕显示补偿角度，屏幕显示补偿角度的值与屏幕旋转角度相等。

以手机设备为例展示相机在预览下如何处理图像，计算的角度设置给系统侧，作用于直接送显场景，应用自绘制参考[应用自绘制预览角度处理](#应用自绘制预览角度处理)。

|设备和镜头方向|处理过程示意图|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 90°+0° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/I_ApMn3FRQC4WUJMXVRJPw/zh-cn_image_0000002826632209.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7B25352431D49BB3C2E6BC23DFA606D0A96D201251B14543C3FE6898E866DCA)|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/Qhc2BrvHTJK4GUua4_ng2w/zh-cn_image_0000002826512269.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=992F5D0B049F2447E75B885054DBAECE3DAA878CE6A9D8087DC13043E5B346C8)|
|**设备条件：** 手机竖屏、充电口向上。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 180°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 2 - **图像预览旋转角度 = 90°+180° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/CqJXbn1GTfC3nvE0z6lGuA/zh-cn_image_0000002798152272.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE66ABA5D9B1ED173F88C96CF27063573799314558F16515F4EE7637B3A23DBF)|
|**设备条件：** 手机横屏、充电口向右。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 270°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 3 - **图像预览旋转角度 = 90°+270° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/bw4mm8ZBR2-kTiNU8Lxn0g/zh-cn_image_0000002797992344.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB0DEA10683C75F34BCD217B85CAB3D3BD7D47FA98881D00AA166065B30D9F7F)|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/rNV5AtasSFayzePgcAML9A/zh-cn_image_0000002826632211.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=74C0E54B9839EBF88716092A3ACF252B78E5859A6A27F440661512E88AF5D68F)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 270°+90° =0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/HgZ0uwvKR5iFHSwQFddM8A/zh-cn_image_0000002826512271.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D12FF35BA2E4EE10D332762D96B9BA5B9A466345D57D31C42B7A714895D6E8D)|
|**设备条件：** 手机竖屏、充电口向上。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 180°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 2 - **图像预览旋转角度 = 270°+180° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/dJdnrxInSZKov_OkWB3CRQ/zh-cn_image_0000002798152274.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0D31BDC8C8EDE0A3C8227E30ACDCCADA1C1E49C3B3627D080A5D70494709408)|
|**设备条件：** 手机横屏、充电口向右。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 270°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 3 - **图像预览旋转角度 = 270°+270° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/A4EvcFN4QzGlH5Qg6AYXAg/zh-cn_image_0000002797992346.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B47D42BDAD188F64D57AE325F34502B1478F855BC8027246ECA109BD815F218)|

## 应用自绘制预览角度处理

应用自绘制场景是指应用获取图片后，通过libyuv、GL等图形处理库进行二次处理，生成新的图像数据并送到显示设备进行渲染绘制。

常见的实现方式是通过使用[image_receiver_native.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-image-receiver-native-h)创建的回调流，应用层作为消费端，自行处理图片旋转等操作，以适应自绘制场景的预览角度需求。自绘制场景预览角度与[预览旋转角度](#预览旋转角度)中描述的场景存在细微差异。

主要差异体现在使用前置镜头拍摄预览的场景：

* 自绘制场景可以按照[预览旋转角度](#预览旋转角度)中的图示方式，先根据镜头的安装角度进行旋转，随后进行镜像处理，最后再次旋转以适应屏幕角度。然而，这种方式包含多个步骤，较为繁琐，不被推荐。

* 自绘制场景也可以采取先旋转再镜像的方式，这种方式需要考虑水平镜像和垂直镜像，具体的处理步骤如下图所示。

|设备和镜头方向|处理过程示意图|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/0fBORbOiTMq2eU5btCXaNg/zh-cn_image_0000002826632213.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=C50E7D4FBBCA86067615F75A39E1545E57E0DEFABAB7D57C2F80054490AB8D5E)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 270°+90° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/G6cesbEKTUWy4tcxZyT1dA/zh-cn_image_0000002826512273.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF274E7A0565CACF12543364D22B12142AA75FB3F977351EDE3D555E03CF3427)|

## 拍照/录像角度

在拍照、录像时，图像旋转角度与设备重力方向（即设备旋转角度）相关。

* 使用后置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)+重力方向。

* 使用前置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)-重力方向。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 设备旋转角度 = 90° - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/ITXhhzIJRvaKBL4xDlCFwA/zh-cn_image_0000002798152276.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2E73D996ADC73B85F6FC397AC0DD23A6B3D57D0074C0362B4E9AAC629D16B92)|

应用需要监听[OH_Sensor_Subscribe](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-sensor-h#oh_sensor_subscribe)，获取重力传感器在x、y、z三个方向上的数据，计算得出设备旋转角度，请参考[计算设备旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation-native#计算设备旋转角度)。

