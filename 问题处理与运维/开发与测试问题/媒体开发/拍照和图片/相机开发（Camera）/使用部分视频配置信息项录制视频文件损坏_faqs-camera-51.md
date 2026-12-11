# 使用部分视频配置信息项录制视频文件损坏

## 问题现象

在进行自定义相机开发时，选择部分视频配置信息项[VideoProfile](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-i#videoprofile)进行视频录制，录制出的文件会损坏，无法在视频列表中找到录制的视频，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/9dsPeW__SdiFaEQTPVMS1A/zh-cn_image_0000002658791855.png?HW-CC-KV=V1&HW-CC-Date=20261211T092739Z&HW-CC-Expire=31536000000&HW-CC-Sign=B17862399E7DEA385CB66A9DA98ED6FD1F7CEE30A22B5C546809E8CD228C5C19 "点击放大")

## 解决方案

打印目前所选择的视频配置信息项，结果如下：

```txt
Current video format is 2002 with width 640 and height 480
```

在选择视频配置信息项时，部分[VideoProfile](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-i#videoprofile)的[CameraFormat](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-e#cameraformat)为2002（CAMERA_FORMAT_YCRCB_P010）类型，需要使用[HDR录像](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-hdr-recording)的开发能力，不然会导致文件损坏。普通录像需要选择CameraFormat为1003（CAMERA_FORMAT_YUV_420_SP）的VideoProfile，重新选择VideoProfile后的录制效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/t6dHeTKRRsSiKxppQezJZA/zh-cn_image_0000002628552476.png?HW-CC-KV=V1&HW-CC-Date=20261211T092739Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0E3A311642D8F8AA3E461C0985EBDA1B19BC8697AB513F1ABB990F5CAE84536 "点击放大")

