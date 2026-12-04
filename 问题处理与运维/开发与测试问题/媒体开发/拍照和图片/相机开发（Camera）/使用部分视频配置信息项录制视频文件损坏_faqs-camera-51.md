# 使用部分视频配置信息项录制视频文件损坏

## 问题现象

在进行自定义相机开发时，选择部分视频配置信息项[VideoProfile](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-i#videoprofile)进行视频录制，录制出的文件会损坏，无法在视频列表中找到录制的视频，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/9dsPeW__SdiFaEQTPVMS1A/zh-cn_image_0000002658791855.png?HW-CC-KV=V1&HW-CC-Date=20261201T073118Z&HW-CC-Expire=31536000000&HW-CC-Sign=826848FF348DF02B35C14D4E96668FFBD9B41FCBCE99911EA36CE8D77EB27633 "点击放大")

## 解决方案

打印目前所选择的视频配置信息项，结果如下：

```txt
Current video format is 2002 with width 640 and height 480
```

在选择视频配置信息项时，部分[VideoProfile](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-i#videoprofile)的[CameraFormat](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-e#cameraformat)为2002（CAMERA_FORMAT_YCRCB_P010）类型，需要使用[HDR录像](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-hdr-recording)的开发能力，不然会导致文件损坏。普通录像需要选择CameraFormat为1003（CAMERA_FORMAT_YUV_420_SP）的VideoProfile，重新选择VideoProfile后的录制效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/t6dHeTKRRsSiKxppQezJZA/zh-cn_image_0000002628552476.png?HW-CC-KV=V1&HW-CC-Date=20261201T073118Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC75CD841E1711DB12E9A3F21861711C36491DC7D62A8FC2B767A316BC1CCA0B "点击放大")

