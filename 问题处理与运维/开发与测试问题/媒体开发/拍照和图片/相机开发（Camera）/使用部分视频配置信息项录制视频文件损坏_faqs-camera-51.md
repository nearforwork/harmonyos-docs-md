# 使用部分视频配置信息项录制视频文件损坏

## 问题现象

在进行自定义相机开发时，选择部分视频配置信息项[VideoProfile](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-i#videoprofile)进行视频录制，录制出的文件会损坏，无法在视频列表中找到录制的视频，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/9dsPeW__SdiFaEQTPVMS1A/zh-cn_image_0000002658791855.png?HW-CC-KV=V1&HW-CC-Date=20261209T083832Z&HW-CC-Expire=31536000000&HW-CC-Sign=82568E5542E9CC18F6CBCB2BD81E8D0E8F7BBA8784B9AFBD9E99201CC95978C9 "点击放大")

## 解决方案

打印目前所选择的视频配置信息项，结果如下：

```txt
Current video format is 2002 with width 640 and height 480
```

在选择视频配置信息项时，部分[VideoProfile](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-i#videoprofile)的[CameraFormat](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-e#cameraformat)为2002（CAMERA_FORMAT_YCRCB_P010）类型，需要使用[HDR录像](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-hdr-recording)的开发能力，不然会导致文件损坏。普通录像需要选择CameraFormat为1003（CAMERA_FORMAT_YUV_420_SP）的VideoProfile，重新选择VideoProfile后的录制效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/t6dHeTKRRsSiKxppQezJZA/zh-cn_image_0000002628552476.png?HW-CC-KV=V1&HW-CC-Date=20261209T083832Z&HW-CC-Expire=31536000000&HW-CC-Sign=58D566AD533F8B80CD064193F9262419535E3E4940D5880E058C5C75892E047F "点击放大")

