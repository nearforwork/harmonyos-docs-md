# 拍摄美化类

拍摄美化场景主要包括拍摄、图片视频浏览以及图片视频的美化编辑等。拍摄美化类的应用通常有修图、加水印、加文本、特效处理等功能。在用户进行图像处理后，可以增强图片的观赏性和分享性。

此类应用有如下特点：

* 界面简洁
* 操作方式易于理解
* 图像处理功能丰富
* 支持批量处理，高效率和体验优化

## 沉浸式拍照

### 自适应布局

拍摄时，基于不同设备的物理尺寸和持握方式自动调整快门键等按钮的位置，以便提供大尺寸屏幕上更易操作的使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/cOZyPBQuRTWUczEqK-taiA/zh-cn_image_0000002330924742.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=25B68A66096F41E9087CC1FE44C5255ADE5D49BA6198B2F7B5DA5F2B49DA9395 "点击放大")

## 图片浏览

浏览图片时，建议随着屏幕变宽展示更多的图片数量，但要注意信息过密的问题。手机、折叠屏、平板建议每行分别显示4、6、8张图片，平板上默认显示侧边目录栏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/e9HYhjnKQ0CD9LeKwZcVvQ/zh-cn_image_0000002330924734.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=221E29BD574886BC659C80A35891D94026E8A8189B0E3DC2C313FE4590ED88F8 "点击放大")

图片浏览界面，建议支持通过双指缩放调整列数。

缩放手势调整宫格列数的开发指南，请参阅 [API 参考 (PinchGesture)。](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-gestures-pinchgesture)

## 图片选择器

在进行图片选择器的设计时，建议根据不同屏幕尺寸设备，自动调整布局和大小以适应。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/9XDGbXlFT8KuZZK_yyIzhQ/zh-cn_image_0000002330924746.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=15E23DA849EBD746BC48D682E17B169594AAAE75D101F3ED01582FFBC8BDB145 "点击放大")

## 查看图片详情

全屏查看图片时，应优先确保图片在不同设备上都能完整显示，不存在截断情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/Uq0K5vFaRvetdYhQNuqTTA/zh-cn_image_0000002330924730.png?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=781B49F4FBA522124BE3F9DE2B4625626A3F43F3925A26595BF40E69E7A0D7BF "点击放大")

## 图片编辑

图片或视频编辑时，在手机和折叠屏上，建议默认上下布局，在平板和电脑上建议默认左右布局；在折叠屏上，建议提供布局切换按钮，允许手动调整布局样式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/SX1-DZBXScOX8nczEGRrmg/zh-cn_image_0000002364803189.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T034400Z&HW-CC-Expire=31536000000&HW-CC-Sign=D05C9C44E745759A04EA42E15AC9770E3F04A7CA8B6BA8D8C5E5CBB79ED95F21 "点击放大")

在折叠屏上，通过按钮切换上下布局和左右布局的示例：

自适应布局的开发指南，请参阅[自适应布局场景。](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout)

