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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/jzeAnL2GQg6r-5mRSFLhcQ/zh-cn_image_0000002843858383.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=F06FAF7381789CA2737C7E1C90C75A58CFE284B3D831343B37A0F2DB9239929F)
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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/nH_5RpUURheW1hnQi-H0zw/zh-cn_image_0000002843778403.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=14885C6F3A702CD07DBEFE7495F0C19D8E3D26991813B9F729C8622AB66080F5)
   * 缩放

     ```TypeScript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/idTd0gO1RoWKwG_sywnZaw/zh-cn_image_0000002815738612.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D7005FAEDE80034CB64B6D70AA3D4A310514A0BD4A1FE4325CAB07669400E45)
   * 平移

     ```TypeScript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/az2R1o9MRYuXeT0EnNMXPg/zh-cn_image_0000002815578642.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=E601B7C4B2D90D2B8450CDFDE4B591D2477CA0D7D314171D82B829B6D4C7BCFA)
   * 旋转

     ```TypeScript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/R-y7iQloSEuE3qbsvvYv9Q/zh-cn_image_0000002843858385.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2766B3043F348F2F9BF64EDC5F4D583E326F7EA36D6354BD88B5A463B7ACA96)
   * 翻转

     ```TypeScript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/X4PltU_6RHKZVR0jZMv_fg/zh-cn_image_0000002843778405.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1A0EDC4A06DFCA7D548F627F174D0801AFE777A29C8A277E161C78234BCA2B8)

     ```TypeScript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/IeZm3AODR1CwdcMSt3Ct3A/zh-cn_image_0000002815738614.jpeg?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CA6E88D7EE70ACBC3B9923E11E60B9B12D79DEC1A94259AF26998816509EAE1)
   * 透明度

     ```TypeScript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/KPcA0uG3Q9WZCUiF-j93eQ/zh-cn_image_0000002815578644.png?HW-CC-KV=V1&HW-CC-Date=20261225T101704Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DC281643023D245C94D4185C1BD614DCC76564DA635450DBA62122C8F944F5C)

