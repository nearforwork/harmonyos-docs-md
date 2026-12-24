# 相机旋转角度的术语

在适配相机旋转角度中涉及设备方向、镜头角度、屏幕显示角度等多个术语，开发者可以了解相关概念，帮助理解框架的运作机制。

## 设备自然方向

**设备自然方向**指设备默认的使用方向，以手机为例，如图所示，手机的自然方向为竖屏且充电口向下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/bjpQSgLkTHKY_F06GySOhQ/zh-cn_image_0000002840745489.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=50D644AF1637BB661CD0CA0AD53C86293A8B1D87A62645FD38DE4AB55B60A35C)

## 屏幕显示方向

**屏幕显示方向**指当前用户视角下，设备正确的显示方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/KjxP_mEVR4i3Nw-o-Zs6bg/zh-cn_image_0000002840625501.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=22908E6D2D39C80EEAC2530E7EB68422E6D99B1373B1F356826524033FFB932C)

## 屏幕旋转角度

显示设备的屏幕顺时针旋转角度，简称为**屏幕旋转角度**，即设备从自然方向到当前方向的顺时针夹角。

如图所示，图示夹角即为屏幕旋转角度，可通过[OH_NativeDisplayManager_GetDefaultDisplayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-manager-h#oh_nativedisplaymanager_getdefaultdisplayrotation)获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/Jbl_JHlIRsaXDh6y8hC95Q/zh-cn_image_0000002812585644.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=366A7926009C8D06C9BCEBEF3D233D38F9DD3BCAB2CE495C29BAE0EB10F0D503)

## 相机镜头安装角度

**相机镜头安装角度**指相机采集图像方向到设备自然方向在顺时针方向的夹角。

以手机为例，手机后置相机传感器是横屏安装的，当手机在竖屏方向使用后置相机镜头拍摄时，相机采集到的原始图像方向如图所示。

此时图像需要顺时针旋转90度，才能与设备自然方向保持一致，所以**后置相机的镜头角度为90度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/ZQZQJ7FoSVWxiN3F4ey62w/zh-cn_image_0000002812745648.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EDC927BA4926D879109B0A0C94973615516FC74E4A2E9B3B6B893F6373788CE)

而手机前置镜头，是朝向使用者的，当手机在竖屏方向使用前置相机镜头拍摄时，出图方向与后置出图方向互为镜像，如下图所示，**前置相机的镜头角度为270度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/Jm4HlCZ1SQ-YE8yG92l3ag/zh-cn_image_0000002840745491.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CDA19264962331201D73508B29C223ED82D0A2CBEB811C170644B90CA16BFC8)

## 预览旋转角度

> 说明
>
> 开发者可参考以下章节，了解框架实现的机制，在实际开发过程中，推荐通过接口[获取预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation-native#预览)。

在预览时，图像旋转角度与屏幕显示旋转角度相关。系统将以原始图像方向为基线，根据相机镜头角度和屏幕显示补偿角度，旋转图像。

计算公式：图像旋转角度=镜头安装角度+屏幕显示补偿角度，屏幕显示补偿角度的值与屏幕旋转角度相等。

以手机设备为例展示相机在预览下如何处理图像，计算的角度设置给系统侧，作用于直接送显场景，应用自绘制参考[应用自绘制预览角度处理](#应用自绘制预览角度处理)。

|设备和镜头方向|处理过程示意图|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 90°+0° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/0Y-AvAttS0SDx2lx0zaBmA/zh-cn_image_0000002840625503.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A96FC46CCB92793F8945CD936D4EDB6D820A8F3AAC14026DD02956AF165ACF9)|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/gD-xH3ehTluEtukPOwk8Gg/zh-cn_image_0000002812585646.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFEF526C12A12F62343EF7DD9BA58CFA8685A64D42B0B3ADFAEF1597BE87A744)|
|**设备条件：** 手机竖屏、充电口向上。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 180°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 2 - **图像预览旋转角度 = 90°+180° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/cBJst8ZCQHuagh-wo2dTSA/zh-cn_image_0000002812745650.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB6FDC3C94473FBDC61A6A5107A2D0AD77BE20D7BB4C1C2629D19C5DC235FD43)|
|**设备条件：** 手机横屏、充电口向右。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 270°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 3 - **图像预览旋转角度 = 90°+270° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/cfYshYjxQMu5jIEUsIJq4A/zh-cn_image_0000002840745493.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=98ED751D3D801BDDC5C1A3F9B678C98BED7B4B875168C9D016DD4CC7D92A11CE)|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/7pw9AYS6TnW1AKzmy5b-dg/zh-cn_image_0000002840625505.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=27906EF2577C74B19C6576C4B2ED4B2326CAC932DDC1676D7647D3EF88FD77C1)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 270°+90° =0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/qWau4kqCQ2m_iLLkJVmA9Q/zh-cn_image_0000002812585648.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=C29F411DBC64D2F6D055A5712FB4037A15387084408D5B7D99B4A802EB4ECEB8)|
|**设备条件：** 手机竖屏、充电口向上。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 180°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 2 - **图像预览旋转角度 = 270°+180° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/vsWiPVmqRWyXMZch6JJkOw/zh-cn_image_0000002812745652.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=F878B4DF3F49CAB4EF1AC9FD160D92C219D4AFA50B75C5FD0E1ECA40096B5002)|
|**设备条件：** 手机横屏、充电口向右。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 270°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 3 - **图像预览旋转角度 = 270°+270° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ZtGi22OzTq-VBH9cNZA0AA/zh-cn_image_0000002840745495.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A51E40409B67E17640FB0B572F38213FC28688C09ACE5513A07A122E8212971)|

## 应用自绘制预览角度处理

应用自绘制场景是指应用获取图片后，通过libyuv、GL等图形处理库进行二次处理，生成新的图像数据并送到显示设备进行渲染绘制。

常见的实现方式是通过使用[image_receiver_native.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-image-receiver-native-h)创建的回调流，应用层作为消费端，自行处理图片旋转等操作，以适应自绘制场景的预览角度需求。自绘制场景预览角度与[预览旋转角度](#预览旋转角度)中描述的场景存在细微差异。

主要差异体现在使用前置镜头拍摄预览的场景：

* 自绘制场景可以按照[预览旋转角度](#预览旋转角度)中的图示方式，先根据镜头的安装角度进行旋转，随后进行镜像处理，最后再次旋转以适应屏幕角度。然而，这种方式包含多个步骤，较为繁琐，不被推荐。

* 自绘制场景也可以采取先旋转再镜像的方式，这种方式需要考虑水平镜像和垂直镜像，具体的处理步骤如下图所示。

|设备和镜头方向|处理过程示意图|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/pjAKIVZkQReoPTveSKduKQ/zh-cn_image_0000002840625507.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=2289D483B24356B0BA0D76EAD6B8ED0E74C29F0D456A75EBD671E29914E5E681)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 270°+90° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/tvH9Ie9QREyY-vOqgpXKFQ/zh-cn_image_0000002812585650.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=54D18A2D5C4BA007D0E5BA8B5FA954765E893678FA48721735313F829BF594DD)|

## 拍照/录像角度

在拍照、录像时，图像旋转角度与设备重力方向（即设备旋转角度）相关。

* 使用后置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)+重力方向。

* 使用前置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)-重力方向。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 设备旋转角度 = 90° - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/n3Htd7nKRq-vwi9vmWpVWg/zh-cn_image_0000002812745654.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=49247D6683BFAA650F5ED0C0924651F66CE06B4E18493CA435E78D3ACABEA9B4)|

应用需要监听[OH_Sensor_Subscribe](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-sensor-h#oh_sensor_subscribe)，获取重力传感器在x、y、z三个方向上的数据，计算得出设备旋转角度，请参考[计算设备旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation-native#计算设备旋转角度)。

