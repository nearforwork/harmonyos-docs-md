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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/BmhCv_u_TfyO0E9h9Y0A2A/zh-cn_image_0000002840625515.jpeg?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=19564BB318A82E89B835D05D4FFC55F7A153D302422848C4860AEC5BB3C8D901)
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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/efzRKATsSW2xfGZIOx4bcw/zh-cn_image_0000002812585658.jpeg?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E788045B8CE08B9D2AF50E97833A8D99AED374EA3E44C2E5BB2C0963770FF4C)
   * 缩放

     ```TypeScript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/R9MjxfJoS2-wbFvVKu8YKw/zh-cn_image_0000002812745662.jpeg?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=C94EC7A0AE96BF0E7B7D1ACE9685D119C593F8EA76B23F34BF84C8B0F198BBCB)
   * 平移

     ```TypeScript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/GZHAzuXpT6eWRYaTtyr8jw/zh-cn_image_0000002840745505.jpeg?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8E63A22F3D79CB8B46D668DBA02C0133855F3811546B9D525BF19BB093BF03D)
   * 旋转

     ```TypeScript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/sA9jxRcRQMCWvuQg8bCa6g/zh-cn_image_0000002840625517.jpeg?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C9F2AE31289E098294089E5874EF69AA9E9B1176E82C18C3CD2D525B2E804AA)
   * 翻转

     ```TypeScript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/ZnbGBSk5QV-o9yV6-dr0jw/zh-cn_image_0000002812585660.jpeg?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C65736328BBAC361E8DF1A012E0B00BD5356A790B2242DCBC06D16B5AD0CDFD)

     ```TypeScript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/Pt5tnjfhTtm__HAnHq7EWg/zh-cn_image_0000002812745664.jpeg?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D8A5D716399996C11513EC85A72D6C0C28EF4D777B0A190553CA6A2871F33FB)
   * 透明度

     ```TypeScript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/OOiWa4hZQ26sPQbu6OIJyA/zh-cn_image_0000002840745507.png?HW-CC-KV=V1&HW-CC-Date=20261221T083053Z&HW-CC-Expire=31536000000&HW-CC-Sign=07547C32002D82605C5E1C0EB867B85605488CDE58F61EDB89FB0D74B86F388C)

