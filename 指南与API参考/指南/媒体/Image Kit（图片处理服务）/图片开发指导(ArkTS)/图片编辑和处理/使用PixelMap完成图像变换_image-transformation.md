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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/r9H9Me-LRQCh4HU3dXAiVA/zh-cn_image_0000002826632221.jpeg?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB78E5310606D4B0A3A329C7B403D1238DBC6FCDDAE7898C2B4E92706385376B)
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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/pbbHdDUjQbqIfDiSFAEhoA/zh-cn_image_0000002826512281.jpeg?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=25FDF44F8510CA3D843C73F732BA04CFEE8819CD31C6642B419460C81B54ECDC)
   * 缩放

     ```TypeScript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/2PUFG6X8QP64TmSLwV7EAg/zh-cn_image_0000002798152284.jpeg?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=D291EBA966EEED15A8909B1C47132854D6B01F1FE1C4BA136565CD3505D66EF7)
   * 平移

     ```TypeScript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/WaDmdHdERSi0FvnLB_cElg/zh-cn_image_0000002797992356.jpeg?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=926AAA8FFD20904821E3AE4F4CC960C2FC360F734D933C5959267FF338850813)
   * 旋转

     ```TypeScript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/l93rDRrPTpaOkiEM9-My5w/zh-cn_image_0000002826632223.jpeg?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=D390C1703CF5F17AD33E3547179B778AD05AF1678D67644747260C5E36269207)
   * 翻转

     ```TypeScript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/ikG_0_aTRGeidjWNlUXVcQ/zh-cn_image_0000002826512283.jpeg?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA59EFA561E32FE5DE790BF580ABDEA3F586C3360E0C042777ECF4961748DF22)

     ```TypeScript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/gMqlNEzBSgm_MlHiUCilDg/zh-cn_image_0000002798152286.jpeg?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE919E72EDAD48DE23932291D73026D424EDBF82F1B7D42B701102171D8F17A7)
   * 透明度

     ```TypeScript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/x73ttMOhQ-KftqhJ_iD9qQ/zh-cn_image_0000002797992358.png?HW-CC-KV=V1&HW-CC-Date=20261130T072727Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A780463627C8E1E505441CC96B77E0A3C7696FC9254872D7367441DC420632B)

