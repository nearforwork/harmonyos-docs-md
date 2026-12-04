# 在折叠屏展开态下，页面内容重叠

## 问题现象

在折叠屏展开态下，页面部分内容出现了重叠。效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/03SVLvhkQpGZTCRkS-YvwQ/zh-cn_image_0000002658917107.png?HW-CC-KV=V1&HW-CC-Date=20261201T073105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1182B1D34CD0D8BC763A6B4F63E486C61F5FF9FE95313DB1C3A3118F0FFD4D80 "点击放大")

## 背景知识

[尺寸设置](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size)：可设置组件的宽高、边距。通过设置width、height、padding、margin等尺寸通用属性调整组件尺寸。

## 问题定位

使用[DevEco Testing](https://developer.huawei.com/consumer/cn/download/deveco-testing)查看页面布局，发现子组件的高度大于父组件的高度，溢出了父组件的范围。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/tZwb1anFROGL0uUwzSX6Yw/zh-cn_image_0000002628397886.png?HW-CC-KV=V1&HW-CC-Date=20261201T073105Z&HW-CC-Expire=31536000000&HW-CC-Sign=823DB86AD00D1D1E72CDEEDAD04E6AB38E4B1EF5A6EBBD29D7ACB50EDB14A734 "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/B0PwJm4IRRuHOSkCOrWAZA/zh-cn_image_0000002658797155.png?HW-CC-KV=V1&HW-CC-Date=20261201T073105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2424E6763BE44553456ABE2A4CC51DEDA82BD0FB688A46EC6CFA070141158651 "点击放大")

