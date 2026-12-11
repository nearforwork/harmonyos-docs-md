# 系统相册大图加载与解码报错问题定位

## 问题现象

应用侧保存分辨率40320x25200大图到系统相册无法正常加载，且无法正常使用图片解码，如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/iDOAhEZ3S9qtB_fxiPk-Yg/zh-cn_image_0000002789316857.png?HW-CC-KV=V1&HW-CC-Date=20261211T092740Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD608706CE3602FA74E12B6E1728D533272AB3DC0E5412324A2550453A7C39E9 "点击放大")

## 定位过程

测试使用代码如下：

```ts
async createPixel() {
  const resourceManager = this.getUIContext().getHostContext()?.resourceManager;
  const imageData = await resourceManager!.getMediaContent($r('app.media.startIcon').id);
  let arrayBuffer = imageData.buffer;
  const imageSource = image.createImageSource(arrayBuffer);
  console.info('createImageSource success')
  let imageInfo = imageSource.getImageInfoSync(0);
  let width = imageInfo.size.width;
  let height = imageInfo.size.height;
  const opts: image.DecodingOptions = {
    editable: true,
    desiredSize:{width:width,height:height},
    desiredPixelFormat: image.PixelMapFormat.BGRA_8888
  };
  let pixel = await imageSource.createPixelMap(opts);
  console.info('createPixelMap success')
  const imagePackerApi: image.ImagePacker = image.createImagePacker()
  let packOpts: image.PackingOption = {
    format:'image/jpeg',
    quality:100
  }
  try{
    imagePackerApi.packToData(pixel,packOpts).then(()=>{
      console.info('imagePacking success')
    })
  }catch (err){
    console.error('imagePacking failed',err)
  }
  console.info('imagePacking complete')
}
```

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/yFXl5XlVT3iZiFMyizkPcQ/zh-cn_image_0000002759918096.png?HW-CC-KV=V1&HW-CC-Date=20261211T092740Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC75F2C453B1ECD02CC9D60B0800D1768C989E10A49DE2160EF9A2B813A070E0 "点击放大")

可以看到使用超大图解码后，Heap存在明显上涨且长时间无回落。查询日志相关信息，通过日志发现尽管图片解码实例创建成功，但后续创建PixelMap以后的程序并未顺利执行，日志打印如下所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/7OPdo9UBTLebH7qsNjsUqA/zh-cn_image_0000002759918110.png?HW-CC-KV=V1&HW-CC-Date=20261211T092740Z&HW-CC-Expire=31536000000&HW-CC-Sign=B366F4D7D6A94243339B78EDBF8AD31ACE7D4F9E3E54ECC17005BFD676FB8AD9 "点击放大")

## 分析结论

当图片分辨率过大（像素数超过4亿）时，此时解码占用内存高，触发严重的整机性能问题。图片分辨率降低后可以在图库中正常显示且解码正常。

## 修改建议

HarmonyOS的图片解码对图片分辨率及文件占用的空间有限制，单张图片的文件占用空间大小不能超过2G，单个应用运行内存占用达到4G会触发整机性能问题。建议在图片解码前将图片压缩到指定大小，既可展示图片，又可以保证系统的稳定运行。正常日志打印效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/f_Lgm9EARl6lna0WDSE8dA/zh-cn_image_0000002789316945.png?HW-CC-KV=V1&HW-CC-Date=20261211T092740Z&HW-CC-Expire=31536000000&HW-CC-Sign=798279F083A7441C4BB2759EB4D4E9FE1B30B520D8F6F5A060332DE842E242DB "点击放大")

针对大图加载、图片编辑及长图预览场景，参考[图片区域解码与下采样指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-region-and-downsampling)和[图片解码内存优化](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-allocator-type)。

