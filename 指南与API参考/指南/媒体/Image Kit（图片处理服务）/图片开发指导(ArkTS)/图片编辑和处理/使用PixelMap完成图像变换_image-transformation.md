# 使用PixelMap完成图像变换

图片处理指对PixelMap进行相关的操作，如获取图片信息、裁剪、缩放、偏移、旋转、翻转、设置透明度、读写像素数据等。图片处理主要包括图像变换、[位图操作](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-pixelmap-operation)，本文介绍图像变换。

## 开发步骤

图像变换相关API的详细介绍请参见[Interface (PixelMap)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-image-pixelmap)。

1. 完成[图片解码](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-decoding)，获取PixelMap对象。

2. 获取图片信息。

   ```TypeScript
   // 获取图片大小。
   await this.pixelMap.getImageInfo().then((info: image.ImageInfo) => {
     this.imageInfo = info;
     Logger.info('Image width: ', info.size.width.toString());
     Logger.info('Image height: ', info.size.height.toString());
   }).catch((err: BusinessError) => {
     Logger.error('Failed to obtain the image pixel map information. The error is: ', String(err));
   });
   ```

3. 进行图像变换操作。

   原图：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/KU2NPzg3Qcu_V6F3QSLSzg/zh-cn_image_0000002829707623.jpeg?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=30E2DBCA94533B0495C903EC2D4BC90680357EF69C366FE02A288645F7017AE5)
   * 裁剪

     ```TypeScript
     const imageInfo = this.pixelMap.getImageInfoSync();
     const cropWidth = Math.min(400, imageInfo.size.width); // 原图宽度小于400时防止裁剪区域超出范围。
     const cropHeight = Math.min(400, imageInfo.size.height); // 原图高度小于400时防止裁剪区域超出范围。
     // x：裁剪起始点横坐标0。
     // y：裁剪起始点纵坐标0。
     // width：原图宽度不小于400时，裁剪宽度400，方向为从左到右（裁剪后的图片宽度为400）。
     // height：原图高度不小于400时，裁剪高度400，方向为从上往下（裁剪后的图片高度为400）。
     this.pixelMap.crop({ x: 0, y: 0, size: { width: cropWidth, height: cropHeight } }).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/OvFiwVK7TAOrvoY_pzsTFA/zh-cn_image_0000002829747563.jpeg?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8B3C322553A16C70AFBDA3198F65E11B220647C4348E348F44AA097689AD796)
   * 缩放

     ```TypeScript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/PbfNEKlqRNuV2PjXRFrwpQ/zh-cn_image_0000002801307712.jpeg?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5BA1BD9C41DAEF759A1D81B8DD55FCA6E3602FA2CFE6535CBAF1A709438632A)
   * 平移

     ```TypeScript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/rrA2qp0FS4ab9wx845629g/zh-cn_image_0000002801147766.jpeg?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6CDFFB486670A1EB22361A730A85C2D1E382CDC12128A129DE7B155019F2A0D)
   * 旋转

     ```TypeScript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/NeVqHTzaR1muuFfXiRvaUw/zh-cn_image_0000002829707625.jpeg?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAFAA37B56CDA3E1ABC0E9082918193F00A5499BD6EC76252EFB4BC06D44AD89)
   * 翻转

     ```TypeScript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/KQ2AwZdqTA-YT7ZnAYQ-MQ/zh-cn_image_0000002829747565.jpeg?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C503C6346E0D8E1CC16FACB619F1F45699E34B00C2582C3AD302A7D044A9364)

     ```TypeScript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/u_wN9-e1QKSi2NDLX5NYOw/zh-cn_image_0000002801307714.jpeg?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1EC5D0D6D6488B5B512216C50332D66A837641E25146089BED8ADAE1C3A65EC)
   * 透明度

     ```TypeScript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/D9SpinsqR12ISMLMCPehJw/zh-cn_image_0000002801147768.png?HW-CC-KV=V1&HW-CC-Date=20261208T060752Z&HW-CC-Expire=31536000000&HW-CC-Sign=088E6226052F7FFF7B2356045F800AE1D9F2BE4E3A91BD7DE5A65FCD18BC15C5)

