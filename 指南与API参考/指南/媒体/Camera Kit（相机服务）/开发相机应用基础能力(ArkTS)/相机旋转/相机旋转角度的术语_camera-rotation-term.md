# 相机旋转角度的术语

在适配相机旋转角度中涉及设备方向、镜头角度、屏幕显示角度等多个术语，开发者可以了解相关概念，帮助理解框架的运作机制。

## 设备自然方向

**设备自然方向**指设备默认的使用方向，以手机为例，如图所示，手机的自然方向为竖屏且充电口向下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/Wf_0o85xTfKfY4vcxPzNjA/zh-cn_image_0000002815578626.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B57AA048D14CA066E62AAE9871DAF95C389453DDC80989B663332D21427B3F65)

## 屏幕显示方向

**屏幕显示方向**指当前用户视角下，设备正确的显示方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/bQ0BR0gjTlGHMP0AR4jTWw/zh-cn_image_0000002843858369.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F263D7F4AC2124518C412436232FD2AEB44D09F1DBEDA9909F91AEBF5E126CA)

## 屏幕旋转角度

显示设备的屏幕顺时针旋转角度，简称为**屏幕旋转角度**，即设备从自然方向到当前方向的顺时针夹角。

如图所示，图示夹角即为屏幕旋转角度，可通过[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性)获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/9XTQRM-zQla6TLQ2q7rvPw/zh-cn_image_0000002843778389.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=26750E420F4D1E0211FBD9C669A200596CF64F6C89F6512A1A9A146FADFCCE58)

## 相机镜头安装角度

**相机镜头安装角度**指相机采集图像方向到设备自然方向在顺时针方向的夹角。

以手机为例，手机后置相机传感器是横屏安装的，当手机在竖屏方向使用后置相机镜头拍摄时，相机采集到的原始图像方向如图所示。

此时图像需要顺时针旋转90度，才能与设备自然方向保持一致，所以**后置相机的镜头角度为90度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/FzScNPttQa2-48ODKiv8gQ/zh-cn_image_0000002815738598.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA24346692B7C27BA94E4EB7ABED929E9ED1F4FCCCA4B2297B54E99999B122A4)

而手机前置镜头，是朝向使用者的，当手机在竖屏方向使用前置相机镜头拍摄时，出图方向与后置出图方向互为镜像，如下图所示，**前置相机的镜头角度为270度**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/i3nXPMOtQgSQsp4KXXVqqQ/zh-cn_image_0000002815578628.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=36FDF129EFD2522B17378F1ED1A7066C552E9D1AE85DB79B753984C1D61C90E7)

## 预览旋转角度

> 说明
>
> 开发者可参考以下章节，了解框架实现的机制，在实际开发过程中，推荐通过接口[获取预览旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#预览)。

在预览时，图像旋转角度与屏幕显示旋转角度相关。系统将以原始图像方向为基线，根据相机镜头角度和屏幕显示补偿角度，旋转图像。

计算公式：图像旋转角度=镜头安装角度+屏幕显示补偿角度，屏幕显示补偿角度的值与屏幕旋转角度相等。

以手机设备为例展示相机在预览下如何处理图像，计算的角度设置给系统侧，作用于直接送显场景，应用自绘制参考[应用自绘制预览角度处理](#应用自绘制预览角度处理)。

|设备和镜头方向|处理过程示意图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 90°+0° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/eCPt6VL4STezU8YMFV4KBg/zh-cn_image_0000002843858371.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0DC81E238885F8750C26AC8905B85F1B2D70CAD642D4D584EC78FA71D942A8D)|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/Y48eSPy3QjGaL1oVLrOKXA/zh-cn_image_0000002843778391.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=2578CBEC7208439EC56C565A32D5C5FF3C15733A019E7D5E0D928CD6199897E4)|
|**设备条件：** 手机竖屏、充电口向上。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 180°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 2 - **图像预览旋转角度 = 90°+180° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/SxwxxB1VQKGDIFgJm-gUcg/zh-cn_image_0000002815738600.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E6ADBEA8C19D23CC9A6E481AFE657E3A58022F95114EBDF18C6F017D86C790D)|
|**设备条件：** 手机横屏、充电口向右。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 屏幕旋转角度 = 270°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 3 - **图像预览旋转角度 = 90°+270° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/9yfbraAkRNu31MYWZMGSMQ/zh-cn_image_0000002815578630.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF7A21CCF1905DFAA839F223B62843BE7F6534E9695D5E2C1909CEDA72F7A1ED)|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/r-82aZH5QZKkZNrOp-y85A/zh-cn_image_0000002843858373.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEA73AC58438972BF9D8C7A55D8CA21394155C08903357867DEDAB876431F512)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 270°+90° =0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/6MhUAaL8T4-yGC2sTFAnNA/zh-cn_image_0000002843778393.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=74B0D0DEC44A5C6B653C03E617E6E41B9BDEB3C07C9BFF443E5D33229D4A8AD5)|
|**设备条件：** 手机竖屏、充电口向上。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 180°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 2 - **图像预览旋转角度 = 270°+180° = 90°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/IOK8fqQXQsWQsEXsOJbnXw/zh-cn_image_0000002815738602.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC1F5FFC7F3FE25693BD0EF517A7AEF3CDCC5E708AFF0AF94C1F5B734F06F8D1)|
|**设备条件：** 手机横屏、充电口向右。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 270°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 3 - **图像预览旋转角度 = 270°+270° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/1_Tmc09ZRheMm4miyH0ZYA/zh-cn_image_0000002815578632.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C302402C82F189C1E587E25B2FAD8444D72DAE22D4A590A929404744F799EDE8)|

## 应用自绘制预览角度处理

应用自绘制场景是指应用获取图片后，通过libyuv、GL等图形处理库进行二次处理，生成新的图像数据并送到显示设备进行渲染绘制。

常见的实现方式是通过使用imageReceiver创建的回调流，应用层作为消费端，自行处理图片旋转等操作，以适应自绘制场景的预览角度需求。自绘制场景预览角度与[预览旋转角度](#预览旋转角度)中描述的场景存在细微差异。

主要差异体现在使用前置镜头拍摄预览的场景：

* 自绘制场景可以按照[预览旋转角度](#预览旋转角度)中的图示方式，先根据镜头的安装角度进行旋转，随后进行镜像处理，最后再次旋转以适应屏幕角度。然而，这种方式包含多个步骤，较为繁琐，不被推荐。

* 自绘制场景也可以采取先旋转再镜像的方式，这种方式需要考虑水平镜像和垂直镜像，具体的处理步骤如下图所示，代码实现可参考[自绘制场景预览角度的归一化处理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#自绘制场景预览角度的归一化处理)。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机竖屏、充电口向下。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度= 0°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 0 - **图像预览旋转角度 = 270°+0° = 270°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/3pcKLEAgTVua4lStoGZyJA/zh-cn_image_0000002843858375.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE04E1CDE6CE655A26883AEDA2895E2F1FD6F53088E193244DF7E7FBA50FEC42)|
|**设备条件：** 手机横屏、充电口向左。 使用前置相机拍摄。 **可得：** - 前置相机镜头角度 = 270° - 前置相机镜像出图 - 屏幕旋转角度 = 90°，[Display.rotation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#属性) = 1 - **图像预览旋转角度 = 270°+90° = 0°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/WTz0B445Tke16PmzvIXbuA/zh-cn_image_0000002843778395.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6178C5ED64B98AC3995A4B8E786E7A7F9FECCAC527C9B0D6CD9E8D9C7AC31BE)|

## 拍照/录像角度

在拍照、录像时，图像旋转角度与设备重力方向（即设备旋转角度）相关。

* 使用后置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)+重力方向。

* 使用前置相机拍摄时，图像旋转角度=[镜头安装角度](#相机镜头安装角度)-重力方向。

|设备和镜头方向|处理过程示意图|
|:------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**设备条件：** 手机横屏、充电口向左。 使用后置相机拍摄。 **可得：** - 后置相机镜头角度 = 90° - 设备旋转角度 = 90° - **图像预览旋转角度 = 90°+90° = 180°**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/TzqYLhDKTACoFWgKzn7Cnw/zh-cn_image_0000002815738604.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEEB4411C1B692BFD73FF0DDF398EF9D5FBC0E7C52750FDDC065C13D613B3EE2)|

应用需要监听[SensorId.GRAVITY](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-sensor#sensoronsensoridgravity9)事件，获取重力传感器在x、y、z三个方向上的数据，计算得出设备旋转角度，请参考[计算设备旋转角度](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-rotation-angle-adaptation#计算设备旋转角度)。

