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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/qAJedCeFQya-9eJ_X4IBMw/zh-cn_image_0000002834385731.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D6D9DD5EFC514E1EDCA98207F51EE9A97B890C0747E2E4A68F727F1168BB7CC)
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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/b8e4XENwRBWWz7nqud-MRQ/zh-cn_image_0000002805986040.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=A99A8A3286D05B396F4F3351D228BCB610FD686231DEB08C5DE23A10E2DC1A59)
   * 缩放

     ```TypeScript
     // 宽为原来的0.5倍。
     // 高为原来的0.5倍。
     this.pixelMap.scale(0.5, 0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/R9bkxVImQuW-4SIuUtdW8A/zh-cn_image_0000002834465723.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=894239243537F3FA167E8879860623E635FF6E004705D9676F05CA07E9D1A9BA)
   * 平移

     ```TypeScript
     // 向右平移100像素并向下平移100像素。
     this.pixelMap.translate(100, 100).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/ToQhEmGbThu80q0SyYez8A/zh-cn_image_0000002806145972.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DB36DB123AF30229889D98E34FC3F6AC24F759603BE744DAD336E095323D461)
   * 旋转

     ```TypeScript
     // 顺时针旋转90°。
     this.pixelMap.rotate(90).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/z6920Q_MSfy4IURjH7Piww/zh-cn_image_0000002834385733.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAB151218DA26A209DABB45D81D64CFFEC5E58BE56C8030298E9EC2D78D13C8C)
   * 翻转

     ```TypeScript
     // 垂直翻转。
     this.pixelMap.flip(false, true).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/26Hm6PX6TCSIIzXuYWmRlQ/zh-cn_image_0000002805986042.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=14E79A6693AA0E1BD210CDBED5A0A341736E94AD26E000977202BDDFA6B09BCE)

     ```TypeScript
     // 水平翻转。
     this.pixelMap.flip(true, false).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/lzFt3y5pSgW6W-ZjVnviHQ/zh-cn_image_0000002834465725.jpeg?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=5677B8C9BDF8C1BCE3C4B30AEBB3B36842BBA4B5431AA0E755689580E96540D5)
   * 透明度

     ```TypeScript
     // 将所有像素的透明度改为0.5。
     this.pixelMap.opacity(0.5).then(() => {
       // ...
     });
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/zUQKZ5yWT62opCKuim7d9A/zh-cn_image_0000002806145974.png?HW-CC-KV=V1&HW-CC-Date=20261215T061719Z&HW-CC-Expire=31536000000&HW-CC-Sign=82661F64367D4F3D74E7229FA7C481A6F71F7D6C6929186917592245CB6AECB7)

