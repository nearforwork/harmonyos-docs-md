# 在折叠屏展开态下，页面内容重叠

## 问题现象

在折叠屏展开态下，页面部分内容出现了重叠。效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/03SVLvhkQpGZTCRkS-YvwQ/zh-cn_image_0000002658917107.png?HW-CC-KV=V1&HW-CC-Date=20261204T072909Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8793C8E34E510CCD8721D556AAE35D6F7187C3A8C777C50729D39BFFE37E191 "点击放大")

## 背景知识

[尺寸设置](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size)：可设置组件的宽高、边距。通过设置width、height、padding、margin等尺寸通用属性调整组件尺寸。

## 问题定位

使用[DevEco Testing](https://developer.huawei.com/consumer/cn/download/deveco-testing)查看页面布局，发现子组件的高度大于父组件的高度，溢出了父组件的范围。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/tZwb1anFROGL0uUwzSX6Yw/zh-cn_image_0000002628397886.png?HW-CC-KV=V1&HW-CC-Date=20261204T072909Z&HW-CC-Expire=31536000000&HW-CC-Sign=9008D5F009AD117B262DB5947BAB22AB976EE41DF8CBAA7E448035030647F01A "点击放大")

## 分析结论

当前页面子组件的高度大于父组件的高度，溢出了父组件的范围，导致在折叠屏展开态下，页面内容重叠。

## 修改建议

父组件不设置高度或将高度设置为auto，使父容器的高度自适应子组件的高度。示例代码如下：

```ts
@Entry
@Component
struct HeightAutoPage {
  message: string = 'Hello World';
  controller: VideoController = new VideoController();

  build() {
    Column() {
      Scroll() {
        Column() {
          Column() {
            Image($r('app.media.startIcon'))// 请替换成实际资源图片
              .width('20%')
              .objectFit(ImageFit.Contain);
            Text(this.message)
              .fontSize(20)
              .fontWeight(600)
              .margin({ top: 16, bottom: 16 });
            Image($r('app.media.startIcon')) // 请替换成实际资源图片
              .width('20%')
              .objectFit(ImageFit.Contain);
            Text(this.message)
              .fontSize(20)
              .fontWeight(600)
              .margin({ top: 16, bottom: 16 });
            Image($r('app.media.startIcon')) // 请替换成实际资源图片
              .width('20%')
              .objectFit(ImageFit.Contain);
            Text(this.message)
              .fontSize(20)
              .fontWeight(600)
              .margin({ top: 16, bottom: 16 });
            Image($r('app.media.startIcon')) // 请替换成实际资源图片
              .width('20%')
              .objectFit(ImageFit.Contain);
          }
          .width('100%')
          .height('auto') // 父组件高度设置为auto，使父容器的高度自适应子组件的高度
          .margin({ top: 16 });

          Text(this.message)
            .fontSize(20)
            .fontWeight(600)
            .margin({ top: 16, bottom: 16 });
          Column()
            .width('100%')
            .height(300)
            .backgroundColor('#f1f3f5');
        }
        .justifyContent(FlexAlign.Start);
      }
      .height('100%')
      .width('100%')
      .scrollBar(BarState.Off);
    }
    .height('100%')
    .width('100%');
  }
}
```

效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/B0PwJm4IRRuHOSkCOrWAZA/zh-cn_image_0000002658797155.png?HW-CC-KV=V1&HW-CC-Date=20261204T072909Z&HW-CC-Expire=31536000000&HW-CC-Sign=A78ECD3CB50C1CFEED89FF95EAB6166041E076926C8B8807E81221EDD9748785 "点击放大")

