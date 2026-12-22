# 人脸检测FaceRectangle坐标值偏差问题

## 问题现象

参考[人脸检测指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/core-vision-face-detector)检测照片并获取了人脸数据，但返回的数据中，[FaceRectangle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/core-vision-face-detector-api#facerectangle)数据看起来较大，并且看起来不对应于设备屏幕中的实际位置。

## 定位过程

1. 排查是否是[像素单位](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-pixel-units)问题：接口返回的数据值看起来比较大，是否是像素单位不一致导致的。使用对应像素单位进行转换后发现还是数值较大。
2. 排查[faceDetector.detect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/core-vision-face-detector-api#facedetectordetect)接口返回的数据[FaceRectangle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/core-vision-face-detector-api#facerectangle)是相对宽高（数据值没有问题），还是绝对宽高。

## 分析结论

不是像素单位的问题，FaceRectangle是表示人脸的矩形框，宽高是相对图片尺寸的宽高，不是在设备屏幕中位置。

## 修改建议

人脸检测使用方法可参考[官网示例demo](https://developer.huawei.com/consumer/cn/codelabsPortal/carddetails/tutorials_Next-CoreVisionKit)。人脸检测通过[faceDetector.detect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/core-vision-face-detector-api#facedetectordetect)返回的结果中包含人脸数据的相关信息，数据中[FaceRectangle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/core-vision-face-detector-api#facerectangle)表示的是人脸在检测图片中的位置，其宽高是相对于图片的尺寸宽高，并不是相对于屏幕的位置，不存在坐标值偏差问题。

