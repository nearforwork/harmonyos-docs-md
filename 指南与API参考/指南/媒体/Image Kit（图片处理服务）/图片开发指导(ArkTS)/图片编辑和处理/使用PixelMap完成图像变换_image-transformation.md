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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/aXm3U3CrTm2dXGI3Nm-r1A/zh-cn_image_0000002810364514.jpeg?HW-CC-KV=V1&HW-CC-Date=20261217T121129Z&HW-CC-Expire=31536000000&HW-CC-Sign=F014908EC8FF2A6684550C1A9F9C199941FEC8A3CE544416A215117B5E8D3F66)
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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/vD3yFhrnTzG0Ox8boavDCA/zh-cn_image_0000002838524411.jpeg?HW-CC-KV=V1&HW-CC-Date=20261217T121129Z&HW-CC-Expire=31536000000&HW-CC-Sign=63251535616331F0E41CD6F47C514ACBD163B9BA5BC43472DC27923D200FC49E)
   * 缩放

     ```TypeScript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/zLg4fgWgSKqYNzZwnFX7vQ/zh-cn_image_0000002810524510.jpeg?HW-CC-KV=V1&HW-CC-Date=20261217T121129Z&HW-CC-Expire=31536000000&HW-CC-Sign=21D979EA736F113A76D5AFD561611B8EEF43C647D39B7618C8B50BF438ADD0AF)
   * 平移

     ```TypeScript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/y92Yx6_-TciqAVoGiDxYnA/zh-cn_image_0000002838484443.jpeg?HW-CC-KV=V1&HW-CC-Date=20261217T121129Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C65E04448CFE7A841151B8FB58C4E96AC00C24EADACB7D09B307F2367BB2D63)
   * 旋转

     ```TypeScript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/0QVxACncRJyKNcyBIT24tQ/zh-cn_image_0000002810364516.jpeg?HW-CC-KV=V1&HW-CC-Date=20261217T121129Z&HW-CC-Expire=31536000000&HW-CC-Sign=B19E0A4012BCC71D468976C01E37EE2D0EDF9760EFA9833F52B98EB3A9F474CA)
   * 翻转

     ```TypeScript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/UEBrVZicQUiusGtVFKAdYw/zh-cn_image_0000002838524413.jpeg?HW-CC-KV=V1&HW-CC-Date=20261217T121129Z&HW-CC-Expire=31536000000&HW-CC-Sign=942461F2DE7DE64B50AC7D54000CCD67F9345EF5E37EF2A9E3F1C88035187BBB)

     ```TypeScript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/U4dKTCuSQfaoYiOh--Y3TA/zh-cn_image_0000002810524512.jpeg?HW-CC-KV=V1&HW-CC-Date=20261217T121129Z&HW-CC-Expire=31536000000&HW-CC-Sign=B367B1117B59233618E37385B0431405B76ED9678B7F5AEA9415C60C100317D5)
   * 透明度

     ```TypeScript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/K5lIOpXSQH6RS0LtsNZvfw/zh-cn_image_0000002838484445.png?HW-CC-KV=V1&HW-CC-Date=20261217T121129Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CDAA08ED8E8D61D06F9CE81C379787F4FD07F2AF79B4DCD4797759BEA01B17D)

