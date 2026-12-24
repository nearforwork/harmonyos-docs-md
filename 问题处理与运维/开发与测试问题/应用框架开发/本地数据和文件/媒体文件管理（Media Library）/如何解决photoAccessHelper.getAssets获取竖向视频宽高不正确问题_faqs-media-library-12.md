# 如何解决photoAccessHelper.getAssets获取竖向视频宽高不正确问题

## 问题现象

图库显示宽高1080*1920。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/WUvSosLFSE6bKpInuCykTw/zh-cn_image_0000002659258335.png?HW-CC-KV=V1&HW-CC-Date=20261224T071136Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC6E883A2D1DB40266A38BD2E3BD9A27301B8CB03593F5BEA06D1B2B1967CA9A "点击放大")

通过API获取到的视频高为1080，宽为1920，API获取的值宽高与实际相反。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/phi2rBotTK2-79K1D18u-A/zh-cn_image_0000002628899116.png?HW-CC-KV=V1&HW-CC-Date=20261224T071136Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE50AC3F06E693FD74624EFE48228EF5341FCAC1482DB246AF6A06EBF8BD6C72 "点击放大")

## 背景知识

* 使用[PhotoAccessHelper.getAssets](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-photoaccesshelper-photoaccesshelper#getassets-1)获取媒体资源。
* 使用[PhotoAsset.get](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-photoaccesshelper-photoasset#get)获取图片和视频文件关键信息。

## 问题定位

获取横屏视频做对比，两个视频在手机上显示的尺寸宽高数值相反。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/g0-kqcWeS32vHiShjzbmfQ/zh-cn_image_0000002659138385.png?HW-CC-KV=V1&HW-CC-Date=20261224T071136Z&HW-CC-Expire=31536000000&HW-CC-Sign=B148827CA43F10A34F7F38061FC77846D00A7C7AAED02EB2ED7B278D187D4090 "点击放大")

通过API获取到的两个视频同样高为1080，宽为1920，但是竖向视频有90°旋转，因此怀疑是旋转导致的问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/xRwCvw4qQoCVEhGYxqPpsw/zh-cn_image_0000002629059034.png?HW-CC-KV=V1&HW-CC-Date=20261224T071136Z&HW-CC-Expire=31536000000&HW-CC-Sign=B79FF75948167CA45721457C07ED44FED203ECE37FDE2E920CBEBD48D243DC0E "点击放大")

再对比下旋转180°和270°的情况，旋转度数除以180余数为90的时候，需要长宽的数值互换，才能得出手机上看到的结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/bh1OcYzoQ4eQ49JysgxNGw/zh-cn_image_0000002659258337.png?HW-CC-KV=V1&HW-CC-Date=20261224T071136Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF2EECA2353DB36202FFA94B7266F8B1963CD12F121E6C9DDCC2262B2798D69D "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/UtyoaDXtSb-0CoQQTho2GQ/zh-cn_image_0000002628899118.png?HW-CC-KV=V1&HW-CC-Date=20261224T071136Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D3973008941CDB1E61EACE4F2A87624AF191A635BEA3ADD8A5A4DC20C78F141 "点击放大")

## 分析结论

获取视频或图片长宽时，还需要判断是否有旋转，如果旋转度数除以180余数为90即视频是竖屏时，需要长宽的数值互换，才能得出手机上看到的结果。

## 修改建议

通过photoAsset.get('orientation')判断视频是否旋转，来判断视觉效果上的长宽和参数的对应关系：

```screen
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { dataSharePredicates } from '@kit.ArkData';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct PhAccessHelperGetAssets {
  @State phName: string = '';
  @State phHeight: number = 0;
  @State phWidth: number = 0;
  @State phOrientation: number = 0;

  async testMethod() {
    const photoSelectOptions = new photoAccessHelper.PhotoSelectOptions();
    photoSelectOptions.MIMEType = photoAccessHelper.PhotoViewMIMETypes.IMAGE_VIDEO_TYPE; // 过滤选择媒体文件类型为IMAGE
    photoSelectOptions.maxSelectNumber = 1;// 选择媒体文件的最大数目
    let uris: Array<string> = [];
    const photoViewPicker = new photoAccessHelper.PhotoViewPicker();
   // 拉起相册
    photoViewPicker.select(photoSelectOptions).then(async (photoSelectResult: photoAccessHelper.PhotoSelectResult) => {
      uris = photoSelectResult.photoUris;
      console.info('photoViewPicker.select to file succeed and uris are:' + uris);
      if (uris.length === 0) {
        return;
      }
      let context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
      let phAccessHelper = photoAccessHelper.getPhotoAccessHelper(context);
      let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
      let uri = uris[0];// 需保证此uri已存在
      predicates.equalTo(photoAccessHelper.PhotoKeys.URI, uri.toString());
      let fetchOptions: photoAccessHelper.FetchOptions = {
        fetchColumns: [
          'title',
          photoAccessHelper.PhotoKeys.WIDTH,// 图片宽度
          photoAccessHelper.PhotoKeys.HEIGHT, // 图片高度
          photoAccessHelper.PhotoKeys.DURATION,// 持续时间
          photoAccessHelper.PhotoKeys.SIZE, //文件大小
          photoAccessHelper.PhotoKeys.DISPLAY_NAME, // 显示名字
          photoAccessHelper.PhotoKeys.ORIENTATION, //图片文件的方向
          photoAccessHelper.PhotoKeys.PHOTO_SUBTYPE], //媒体文件的子类型
        predicates: predicates
      };
      let fetchResult: photoAccessHelper.FetchResult<photoAccessHelper.PhotoAsset> =
        await phAccessHelper.getAssets(fetchOptions);
      let photoAsset: photoAccessHelper.PhotoAsset = await fetchResult.getFirstObject();
      let title: photoAccessHelper.PhotoKeys = photoAccessHelper.PhotoKeys.TITLE;
      let paTitle = photoAsset.get(title.toString());
      this.phName = paTitle.toString();
      this.phOrientation = photoAsset.get('orientation') as number; // 获取旋转角度
      if (this.phOrientation % 180 == 90) {
        this.phName = paTitle.toString();
        this.phWidth = photoAsset.get('height') as number;
        this.phHeight = photoAsset.get('width') as number;
        this.phOrientation = photoAsset.get('orientation') as number;
      } else {
        this.phWidth = photoAsset.get('width') as number;
        this.phHeight = photoAsset.get('height') as number;
      }
     // 释放FetchResult实例并使其失效
      fetchResult.close();
      return photoAsset;
    }).catch((err: BusinessError) => {
      console.error(`Invoke photoViewPicker.select failed, code is ${err.code}, message is ${err.message}`);
    });
    return;
  }

  build() {
    Column() {
      Button('选择图片或视频')
        .id('PhAccessHelperGetAssetsHelloWorld')
        .fontSize(30)
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        })
        .onClick(() => {
          this.testMethod();
        });
      Text(`图片：${this.phName},属性长：${this.phHeight}宽：${this.phWidth}角度：${this.phOrientation}`);
    }
    .height('100%')
    .width('100%')
    .alignItems(HorizontalAlign.Center)
    .justifyContent(FlexAlign.Center);
  }
}
```

