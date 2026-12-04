# 图片全屏预览蒙层未遮住背景

## 问题现象

点击图片进行全屏预览，蒙层未遮住背景，导致背景内容仍可查看。

问题效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/C8uA7WxkRZqBZrNGFQgiQA/zh-cn_image_0000002658907829.gif?HW-CC-KV=V1&HW-CC-Date=20261201T073108Z&HW-CC-Expire=31536000000&HW-CC-Sign=D853CAD2D4B566364BA1C8C299A4194639C59F916C3042B1C6DD6ECF7FBE9FE4 "点击放大")

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/p5D2-U9yTMijD01oHhRlcA/zh-cn_image_0000002658787893.gif?HW-CC-KV=V1&HW-CC-Date=20261201T073108Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F666F4FCD90A99322A272DDF6D64B78015F44C22CF7745DBCC5FF2E1E580B4C "点击放大")

## 背景知识

[层叠布局](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-stack-layout)（StackLayout）用于在屏幕上预留一块区域来显示组件中的元素，提供元素可以重叠的布局。层叠布局通过Stack容器组件实现位置的固定定位与层叠，容器中的子元素依次入栈，后一个子元素覆盖前一个子元素，子元素可以叠加，也可以设置位置。

## 问题定位

1. 排查是否使用Stack布局，添加了一个类似蒙层的背景色。
2. 排查控制显隐的变量是否只对蒙层进行了控制。

```ts
@Entry
@Component
struct ImagePage {
  @State isFullScreen: boolean = false;

  build() {
    Column() {
      Stack() {
        if (this.isFullScreen) {
          Column() {
            Image($r('app.media.startIcon'))   // 大图
              .width(200)
              .height(200)
          }
          .height('100%')
          .width('100%')
          .alignItems(HorizontalAlign.Center)
          .justifyContent(FlexAlign.Center)
          .backgroundColor(this.isFullScreen ? '#ffb5b5b5' : '') //蒙层的背景色
        }
        Column() {
          Image($r('app.media.startIcon')) // 小图
            .width(40)
            .height(40)
            .onClick(() => {
              this.isFullScreen = true;
            })

        }
        .onClick(() => {
          this.isFullScreen = false;
        })
        .height('100%')
        .width('100%')
      }

    }
    .height('100%')
    .width('100%')
  }
}
```

## 分析结论

1. 使用Stack布局添加一个蒙层背景。
2. 未对背景模块进行显隐控制，导致蒙层模块和背景同时展示。

## 修改建议

通过添加显隐变量，预览时不展示背景模块。

```ts
@Entry
@Component
struct FullScreenImagePage {
  @State isFullScreen: boolean = false;

  build() {
    Column() {
      Stack() {
        if (this.isFullScreen) {
          Column() {
            Image($r('app.media.startIcon'))
              .width(200)
              .height(200)
          }
          .height('100%')
          .width('100%')
          .alignItems(HorizontalAlign.Center)
          .justifyContent(FlexAlign.Center)
          .backgroundColor(this.isFullScreen ? '#FF808080' : '')  //使用Stack布局添加一个蒙层背景。
        }
        Column() {
        // 通过添加显隐变量，预览时不展示背景模块
          if (!this.isFullScreen) {
            Image($r('app.media.startIcon'))
              .width(40)
              .height(40)
              .onClick(() => {
                this.isFullScreen = true;
              })
          }

        }
        .onClick(() => {
          this.isFullScreen = false;
        })
        .height('100%')
        .width('100%')
      }

    }
    .height('100%')
    .width('100%')
  }
}
```

