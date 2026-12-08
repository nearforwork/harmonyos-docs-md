# 相机旋转角度的术语

在适配相机旋转角度中涉及设备方向、镜头角度、屏幕显示角度等多个术语，开发者可以了解相关概念，帮助理解框架的运作机制。

## 设备自然方向

**设备自然方向**指设备默认的使用方向，以手机为例，如图所示，手机的自然方向为竖屏且充电口向下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/V9jKtoa1T0yRTNl1qcYCSQ/zh-cn_image_0000002801147750.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CDB2C5BF901F9A06165D2F25BFF3C59A73C61A8F8416FB28AD359B62BBC01AA)

## 屏幕显示方向

**屏幕显示方向**指当前用户视角下，设备正确的显示方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/WTQgU7heQniwg46xoiuwXg/zh-cn_image_0000002829707607.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=62CE6E1826DBBAB0DFF6187BED9B20C4E010CA82B70E3D87D35531184589BF2E)

## 屏幕旋转角度

显示设备的屏幕顺时针旋转角度，简称为**屏幕旋转角度**，即设备从自然方向到当前方向的顺时针夹角。

如图所示，图示夹角即为屏幕旋转角度，可通过[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性)获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/IvsLiTICSEeChHlegtt6VA/zh-cn_image_0000002829747549.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB6F731073D0F82844B4BCD6922E07D034E1D10B4E66D93B703F555E30F5DF7A)

## 相机镜头安装角度

**相机镜头安装角度**指相机采集图像方向到设备自然方向在顺时针方向的夹角。

以手机为例，手机后置相机传感器是横屏安装的，当手机在竖屏方向使用后置相机镜头拍摄时，相机采集到的原始图像方向如图所示。

此时图像需要顺时针旋转90度，才能与设备自然方向保持一致，所以**后置相机的镜头角度为90度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/WdM3RhvUSZ24bOsHHda-IA/zh-cn_image_0000002801307698.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC868A16609E0A5990D8A9B468CFD0BE93157AB52CDD3A7CA6ABEFB64500AC75)

而手机前置镜头，是朝向使用者的，当手机在竖屏方向使用前置相机镜头拍摄时，出图方向与后置出图方向互为镜像，如下图所示，**前置相机的镜头角度为270度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/puewL7ZBRgKcmkRu-WdyvQ/zh-cn_image_0000002801147752.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=86F56F47F05F20F3019B2AC538C16CFEDB27C7EF673DCC7E7AAAB211389D1208)

## 预览旋转角度

> 说明
>
> 开发者可参考以下章节，了解框架实现的机制，在实际开发过程中，推荐通过接口[获取预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#预览)。

在预览时，图像旋转角度与屏幕显示旋转角度相关。系统将以原始图像方向为基线，根据相机镜头角度和屏幕显示补偿角度，旋转图像。

计算公式：图像旋转角度=镜头安装角度+屏幕显示补偿角度，屏幕显示补偿角度的值与屏幕旋转角度相等。

以手机设备为例展示相机在预览下如何处理图像，计算的角度设置给系统侧，作用于直接送显场景，应用自绘制参考[应用自绘制预览角度处理](#应用自绘制预览角度处理)。

|设备和镜头方向|处理过程示意图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 90°+0° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/3LFTP0PGSXW46MGVp1nY3g/zh-cn_image_0000002829707609.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F35942444CF0A629C8AF3F04173A80A18FC342363FA5C19B6749FD12B33A6B2)|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/ZbPScNJpRHSvl-CS7id0Sg/zh-cn_image_0000002829747551.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=F55DB68C34061D2BEC55982BE045B8C2E2C28FFA57208088E915F1A64541CBAE)|
|**设备条件：** 手机竖屏、充电口向上。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 180°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 2 - **图像预览旋转角度 = 90°+180° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/jGImR5JgRoeVi99N3UVtOg/zh-cn_image_0000002801307700.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=C328E313975411135D80DAFA72A4AB02985CDC395C23177BF63C28B8E4EF56AF)|
|**设备条件：** 手机横屏、充电口向右。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 270°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 3 - **图像预览旋转角度 = 90°+270° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/P6pGmTPsSfan_w5J5PKerw/zh-cn_image_0000002801147754.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEA0F9C81AE8F3C1C9AE6BC6861540ABE66B9D298C21E0DF54655F7801BEC564)|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/_ennqBIWQwO8bbLTG1cyHg/zh-cn_image_0000002829707611.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EED6962B85C4E82EC2878F809AFB551D83A3FFAD76D7BC8836555A2A0EF85E6)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 270°+90° =0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/ec6vIMXDSsCEwkRmRt027w/zh-cn_image_0000002829747553.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1C0BA151FF6DEE94B47FF1690333682CB7DA83D695869B6B9E7FC7D7AAEBC9A)|
|**设备条件：** 手机竖屏、充电口向上。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 180°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 2 - **图像预览旋转角度 = 270°+180° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/kcd7UqBqSz6MFdqQFgl0Cw/zh-cn_image_0000002801307702.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC2A596A8AB3957154F90652D2908544E869711D785ECAAF9D1936B4B6175253)|
|**设备条件：** 手机横屏、充电口向右。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 270°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 3 - **图像预览旋转角度 = 270°+270° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/vq507pZIReCubkCvRPpi9w/zh-cn_image_0000002801147756.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2CC477CE27FD9EB9B3C40B36278E25E9F4E59FAF2FEA6D0C034F070A4CFD124)|

## 应用自绘制预览角度处理

应用自绘制场景是指应用获取图片后，通过libyuv、GL等图形处理库进行二次处理，生成新的图像数据并送到显示设备进行渲染绘制。

常见的实现方式是通过使用imageReceiver创建的回调流，应用层作为消费端，自行处理图片旋转等操作，以适应自绘制场景的预览角度需求。自绘制场景预览角度与[预览旋转角度](#预览旋转角度)中描述的场景存在细微差异。

主要差异体现在使用前置镜头拍摄预览的场景：

* 自绘制场景可以按照[预览旋转角度](#预览旋转角度)中的图示方式，先根据镜头的安装角度进行旋转，随后进行镜像处理，最后再次旋转以适应屏幕角度。然而，这种方式包含多个步骤，较为繁琐，不被推荐。

* 自绘制场景也可以采取先旋转再镜像的方式，这种方式需要考虑水平镜像和垂直镜像，具体的处理步骤如下图所示，代码实现可参考[自绘制场景预览角度的归一化处理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#自绘制场景预览角度的归一化处理)。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/UJV019SJSfGQx_BQiF_W4A/zh-cn_image_0000002829707613.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8D190F2529FCDFA7F447DE28B66A82FFB06359C470783338DF02B66020FA15F)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 270°+90° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/qWE7WW4zSk-eCyDh9_0v7w/zh-cn_image_0000002829747555.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0D1E1534CB3801536476FE198432D0DC6B43CBE1E2B36C52EE824F53B9EFBDF)|

## 拍照/录像角度

在拍照、录像时，图像旋转角度与设备重力方向（即设备旋转角度）相关。

* 使用后置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)+重力方向。

* 使用前置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)-重力方向。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 设备旋转角度 = 90° - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/LU99KuzyT9uImub_zTeB9A/zh-cn_image_0000002801307704.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D4D1B5A392B9732730622432DC6183CFAB5AB9CCA5F4FA68D0A1806DD2D963C)|

应用需要监听[SensorId.GRAVITY](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-sensor#sensoronsensoridgravity9)事件，获取重力传感器在x、y、z三个方向上的数据，计算得出设备旋转角度，请参考[计算设备旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#计算设备旋转角度)。

