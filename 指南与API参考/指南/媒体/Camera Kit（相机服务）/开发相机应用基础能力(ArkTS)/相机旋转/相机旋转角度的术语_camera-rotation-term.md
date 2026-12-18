# 相机旋转角度的术语

在适配相机旋转角度中涉及设备方向、镜头角度、屏幕显示角度等多个术语，开发者可以了解相关概念，帮助理解框架的运作机制。

## 设备自然方向

**设备自然方向**指设备默认的使用方向，以手机为例，如图所示，手机的自然方向为竖屏且充电口向下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/6qU1HFe0TzCCH-IL_8fC0w/zh-cn_image_0000002838484427.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3DA864240A585B8CBD8E15607062C27CB78E2814C80031E360B02E20DE0A83B)

## 屏幕显示方向

**屏幕显示方向**指当前用户视角下，设备正确的显示方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/1Duq-xbySxW_xuwCkuANvg/zh-cn_image_0000002810364500.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=183182A6AA36805AC141336441625F2B2E485D9D10E305C30DDDB616F3897A2D)

## 屏幕旋转角度

显示设备的屏幕顺时针旋转角度，简称为**屏幕旋转角度**，即设备从自然方向到当前方向的顺时针夹角。

如图所示，图示夹角即为屏幕旋转角度，可通过[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性)获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/lcoeTr9ORuaOX8h5kxGFZA/zh-cn_image_0000002838524397.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=85F851C945FECBF7BE67165D8585EB68FD8C462D53EC7B9D79343A395B5F06BF)

## 相机镜头安装角度

**相机镜头安装角度**指相机采集图像方向到设备自然方向在顺时针方向的夹角。

以手机为例，手机后置相机传感器是横屏安装的，当手机在竖屏方向使用后置相机镜头拍摄时，相机采集到的原始图像方向如图所示。

此时图像需要顺时针旋转90度，才能与设备自然方向保持一致，所以**后置相机的镜头角度为90度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/MPCdTiUhSSO7nTgNqcLtTg/zh-cn_image_0000002810524496.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=F47F3DD6170D2BB31BF6DFCEC1412B76DD0C00D6D8A6E1B77DFD804AEF22E722)

而手机前置镜头，是朝向使用者的，当手机在竖屏方向使用前置相机镜头拍摄时，出图方向与后置出图方向互为镜像，如下图所示，**前置相机的镜头角度为270度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/ujZnNHWzQVWFy7em2_SfMg/zh-cn_image_0000002838484429.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FD9EB622EC63F676F3800F3501CABEFC1DF3E95BD2B9BB0D984473EE1789DF4)

## 预览旋转角度

> 说明
>
> 开发者可参考以下章节，了解框架实现的机制，在实际开发过程中，推荐通过接口[获取预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#预览)。

在预览时，图像旋转角度与屏幕显示旋转角度相关。系统将以原始图像方向为基线，根据相机镜头角度和屏幕显示补偿角度，旋转图像。

计算公式：图像旋转角度=镜头安装角度+屏幕显示补偿角度，屏幕显示补偿角度的值与屏幕旋转角度相等。

以手机设备为例展示相机在预览下如何处理图像，计算的角度设置给系统侧，作用于直接送显场景，应用自绘制参考[应用自绘制预览角度处理](#应用自绘制预览角度处理)。

|设备和镜头方向|处理过程示意图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 90°+0° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/kRqtEjgyRfuWMRO6tyorHQ/zh-cn_image_0000002810364502.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=28248ABC81BEFCB55B3C8DC7A785DE9247827E6215038A4ECC5FD96041C28DD3)|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/SASmeMj_R4yfu8RN3vo_zg/zh-cn_image_0000002838524399.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AFAB83145E5D420030D851EE091C9E5C8B45BA03E6FDC005527F9544A94505C)|
|**设备条件：** 手机竖屏、充电口向上。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 180°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 2 - **图像预览旋转角度 = 90°+180° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/3fLdmYGTRpm_o2oI43m-IA/zh-cn_image_0000002810524498.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=30F2771EA23A9824F3A886D6EC39757335479832A60A697DCF4839F2C8F1975A)|
|**设备条件：** 手机横屏、充电口向右。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 270°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 3 - **图像预览旋转角度 = 90°+270° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/V74jS2S5Se29QUkR42Mcuw/zh-cn_image_0000002838484431.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB4059D054EA2516A5F8E8E70B5D9FED20BB21A44C38325140D380A04B836C7F)|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/SCSzzeYkQ3Wl8e3rRgBOhw/zh-cn_image_0000002810364504.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=9977DBB86C14CF0CCBA9CAA83AC64C16F93210A4907436A9F3500CB69681E930)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 270°+90° =0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/K4lQROJuRNKxxX8JVneRvw/zh-cn_image_0000002838524401.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A37C044422B7C408CC3222F3675DD8F09486E29580588F9F353B6A567D6D3A6)|
|**设备条件：** 手机竖屏、充电口向上。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 180°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 2 - **图像预览旋转角度 = 270°+180° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/Afa82_Z6Tqu2LW6rexHupA/zh-cn_image_0000002810524500.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=692B4E2A9B706150A3471AC2847F264B7F11DEF369E8EA425CCA01FFF74DD2C4)|
|**设备条件：** 手机横屏、充电口向右。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 270°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 3 - **图像预览旋转角度 = 270°+270° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/XfvWwDElRiiWQc_zLZQo9g/zh-cn_image_0000002838484433.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=80454B3425724D83D8EDEC9CFD242ABB71AF95C9DEA800F31FE98932815E94BB)|

## 应用自绘制预览角度处理

应用自绘制场景是指应用获取图片后，通过libyuv、GL等图形处理库进行二次处理，生成新的图像数据并送到显示设备进行渲染绘制。

常见的实现方式是通过使用imageReceiver创建的回调流，应用层作为消费端，自行处理图片旋转等操作，以适应自绘制场景的预览角度需求。自绘制场景预览角度与[预览旋转角度](#预览旋转角度)中描述的场景存在细微差异。

主要差异体现在使用前置镜头拍摄预览的场景：

* 自绘制场景可以按照[预览旋转角度](#预览旋转角度)中的图示方式，先根据镜头的安装角度进行旋转，随后进行镜像处理，最后再次旋转以适应屏幕角度。然而，这种方式包含多个步骤，较为繁琐，不被推荐。

* 自绘制场景也可以采取先旋转再镜像的方式，这种方式需要考虑水平镜像和垂直镜像，具体的处理步骤如下图所示，代码实现可参考[自绘制场景预览角度的归一化处理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#自绘制场景预览角度的归一化处理)。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/5XhMubSUTxeiA6Ymk_j8cQ/zh-cn_image_0000002810364506.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9B6D7273AD6AEB5232D48CABA7987E9FF1E7546EE26BDF3A2AFDD7714844CC9)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 270°+90° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/hQuDLerPQem05Tuodw8Taw/zh-cn_image_0000002838524403.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E405275A14BB2E80D57208ACF67061D4F81A4823B753BBBEEF928653624CAFC)|

## 拍照/录像角度

在拍照、录像时，图像旋转角度与设备重力方向（即设备旋转角度）相关。

* 使用后置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)+重力方向。

* 使用前置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)-重力方向。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 设备旋转角度 = 90° - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/7xT3RKH6SSix7ILY5aSS_g/zh-cn_image_0000002810524502.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF506AFE3D52B0AA4CAD3C3108E3293AE8181E4A7B532E854D408E57FA6A20E2)|

应用需要监听[SensorId.GRAVITY](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-sensor#sensoronsensoridgravity9)事件，获取重力传感器在x、y、z三个方向上的数据，计算得出设备旋转角度，请参考[计算设备旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#计算设备旋转角度)。

