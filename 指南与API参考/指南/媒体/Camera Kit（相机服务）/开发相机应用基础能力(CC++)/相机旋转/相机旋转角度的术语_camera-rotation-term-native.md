# 相机旋转角度的术语

在适配相机旋转角度中涉及设备方向、镜头角度、屏幕显示角度等多个术语，开发者可以了解相关概念，帮助理解框架的运作机制。

## 设备自然方向

**设备自然方向**指设备默认的使用方向，以手机为例，如图所示，手机的自然方向为竖屏且充电口向下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/MGnXY4uJQbmuCYpLBANVFw/zh-cn_image_0000002838484427.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=53C0DE12A2F4C9CAAB2A33D1FAFDA27589BA931E2D2047676D813F02FFEFF92B)

## 屏幕显示方向

**屏幕显示方向**指当前用户视角下，设备正确的显示方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/9EiCFEBTT6C6YhBG4hpCcQ/zh-cn_image_0000002810364500.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D7B529FCF36E35A56DAD092361579ECF6737CD5A3B909886371EFED0872BDB6)

## 屏幕旋转角度

显示设备的屏幕顺时针旋转角度，简称为**屏幕旋转角度**，即设备从自然方向到当前方向的顺时针夹角。

如图所示，图示夹角即为屏幕旋转角度，可通过[OH_NativeDisplayManager_GetDefaultDisplayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-manager-h#oh_nativedisplaymanager_getdefaultdisplayrotation)获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/UOClcafQQhK6nA8u8-UxeA/zh-cn_image_0000002838524397.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB4E789DA4FB2295FEDB9CC6EA7A93A5C8043CBF8E1B2E73126676C4185BF469)

## 相机镜头安装角度

**相机镜头安装角度**指相机采集图像方向到设备自然方向在顺时针方向的夹角。

以手机为例，手机后置相机传感器是横屏安装的，当手机在竖屏方向使用后置相机镜头拍摄时，相机采集到的原始图像方向如图所示。

此时图像需要顺时针旋转90度，才能与设备自然方向保持一致，所以**后置相机的镜头角度为90度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/DVAsWHGdQ-O8XHhYZHKG_Q/zh-cn_image_0000002810524496.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDB29EA56263FFD81316FDFFC7AA14B14481DCB7324DBED8EBF0DA975C366494)

而手机前置镜头，是朝向使用者的，当手机在竖屏方向使用前置相机镜头拍摄时，出图方向与后置出图方向互为镜像，如下图所示，**前置相机的镜头角度为270度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Aqma0brxTpqGahWFWUDcmg/zh-cn_image_0000002838484429.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=01847CF42B0FB9A0B3D71CBBDCCC54ADBBCB5D003007722451CBF9E59AA0555B)

## 预览旋转角度

> 说明
>
> 开发者可参考以下章节，了解框架实现的机制，在实际开发过程中，推荐通过接口[获取预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation-native#预览)。

在预览时，图像旋转角度与屏幕显示旋转角度相关。系统将以原始图像方向为基线，根据相机镜头角度和屏幕显示补偿角度，旋转图像。

计算公式：图像旋转角度=镜头安装角度+屏幕显示补偿角度，屏幕显示补偿角度的值与屏幕旋转角度相等。

以手机设备为例展示相机在预览下如何处理图像，计算的角度设置给系统侧，作用于直接送显场景，应用自绘制参考[应用自绘制预览角度处理](#应用自绘制预览角度处理)。

|设备和镜头方向|处理过程示意图|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 90°+0° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/32Qct9YLR-2cwlP4_RS79g/zh-cn_image_0000002810364502.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A5AE0DE7D2B0DCCE7EED9EF0126174821DC0EDBA801862D07ECCCF638F8DD00)|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/i9RG-OC9R76x7C82G3k6Yg/zh-cn_image_0000002838524399.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=07B4939F8F1732A69F70316BDC8A77F1B0A2F4FB1A770855FC2B64E47101EE24)|
|**设备条件：** 手机竖屏、充电口向上。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 180°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 2 - **图像预览旋转角度 = 90°+180° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/T7FoXlAPS3a5bXE4tRbbJg/zh-cn_image_0000002810524498.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C753A06BD1727C4F817B23C894BBE1D808CA0399C16BAEBA1498C27BC3EE4D3)|
|**设备条件：** 手机横屏、充电口向右。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 270°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 3 - **图像预览旋转角度 = 90°+270° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/U-hshAORS1ezXr0BkdZN6g/zh-cn_image_0000002838484431.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6421A0921A9C2C44BED4C08BB28991C1E78C6A37D271992ABD01B125A568D6D)|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/Lw_uxG7ERreeyw0Tl-tJEA/zh-cn_image_0000002810364504.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2E2E98F082134DB463C6A33C52C7E0B7AA46BC2ACD5E9DDA7DD6CD4F19EBD7F)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 270°+90° =0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/nM8MOb1iQWaW62j9kmm7Ww/zh-cn_image_0000002838524401.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8BB0B968F4218CB65D5071C10FFA8DD8AA005517A944B51B2F0CCE209E37BAF)|
|**设备条件：** 手机竖屏、充电口向上。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 180°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 2 - **图像预览旋转角度 = 270°+180° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/MF_CQEWmSpW3j2PN9VLcCA/zh-cn_image_0000002810524500.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=6136E9CDE34235C123CB30435E2D35C7D8302313261715FBE41000D4B1840759)|
|**设备条件：** 手机横屏、充电口向右。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 270°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 3 - **图像预览旋转角度 = 270°+270° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/r47XVEtrR3-6zkJY43QKxA/zh-cn_image_0000002838484433.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=390DC05F4B08D8EF8E72B0355E64E895CAFEDEA6A1EB13A9BBA3D61069AF4D68)|

## 应用自绘制预览角度处理

应用自绘制场景是指应用获取图片后，通过libyuv、GL等图形处理库进行二次处理，生成新的图像数据并送到显示设备进行渲染绘制。

常见的实现方式是通过使用[image_receiver_native.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-image-receiver-native-h)创建的回调流，应用层作为消费端，自行处理图片旋转等操作，以适应自绘制场景的预览角度需求。自绘制场景预览角度与[预览旋转角度](#预览旋转角度)中描述的场景存在细微差异。

主要差异体现在使用前置镜头拍摄预览的场景：

* 自绘制场景可以按照[预览旋转角度](#预览旋转角度)中的图示方式，先根据镜头的安装角度进行旋转，随后进行镜像处理，最后再次旋转以适应屏幕角度。然而，这种方式包含多个步骤，较为繁琐，不被推荐。

* 自绘制场景也可以采取先旋转再镜像的方式，这种方式需要考虑水平镜像和垂直镜像，具体的处理步骤如下图所示。

|设备和镜头方向|处理过程示意图|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/vu2yyfgcSjqihDdOl6BRbg/zh-cn_image_0000002810364506.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1752176E34C01878FF64F94A34055E6B62DED317E5D96B3E7D997A906EE0420)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[displayRotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-display-info-h#nativedisplaymanager_rotation) = 1 - **图像预览旋转角度 = 270°+90° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/IKugvaz7SOiGqFKVnF-JPg/zh-cn_image_0000002838524403.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=7420AAB8382D6BCFFFAED723ABA9B4DDAB07A17C17FE790C10B661B330C5634D)|

## 拍照/录像角度

在拍照、录像时，图像旋转角度与设备重力方向（即设备旋转角度）相关。

* 使用后置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)+重力方向。

* 使用前置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)-重力方向。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 设备旋转角度 = 90° - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/jzf-drhaQP6HBLQ1aXXIPQ/zh-cn_image_0000002810524502.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=44E6B05609110F3C4131CF846D2C55F7C1AD0D7BA5F1E7A2A63AAD1365BF1018)|

应用需要监听[OH_Sensor_Subscribe](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-sensor-h#oh_sensor_subscribe)，获取重力传感器在x、y、z三个方向上的数据，计算得出设备旋转角度，请参考[计算设备旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation-native#计算设备旋转角度)。

