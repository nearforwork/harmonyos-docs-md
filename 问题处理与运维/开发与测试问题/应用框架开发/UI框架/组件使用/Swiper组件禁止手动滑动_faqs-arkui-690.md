# Swiper组件禁止手动滑动

## 问题现象

如何能禁止如下图Swiper组件的手动滑动？

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/e3Ao84H-QySPa_z9K2mv2w/zh-cn_image_0000002628394854.png?HW-CC-KV=V1&HW-CC-Date=20261216T093742Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE9DA9EEF09ED9796C3946A7F21317AE6AF92F8D0B968887C7B88DB2C3D05E2B "点击放大")

## 背景知识

* [disableSwipe](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#disableswipe8)：设置禁用组件滑动切换功能。
* [enabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-enable#enabled)：设置组件是否可交互。当未设置enabled时，组件默认可交互。
* [showNext](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#shownext)：翻至下一页。
* [showPrevious](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#showprevious)：翻至上一页。

## 解决方案

* 方案一：禁止手动滑动，但保留导航点功能。 通过设置Swiper组件的disableSwipe属性为true实现禁止手动滑动功能。

  代码示例如下：

  ```screen
  @Entry
  @Component
  struct DisableSwiperOne {
    private swiperController: SwiperController = new SwiperController();

    build() {
      Swiper(this.swiperController) {
        ForEach(['1', '2', '3'], (item: string) => {
          Text(`Item${item}`)
            .width('100%')
            .height(250)
            .backgroundColor('#F1F3F5')
            .textAlign(TextAlign.Center)
            .fontSize(30)
        })
      }
      .indicator(true)
      .disableSwipe(true) // 设置禁止手势滑动，点击导航点依旧可以滑动
      .displayCount(1)
      .padding(16)
    }
  }
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/9cqqKPEuRP2i8K527DhblA/zh-cn_image_0000002658914073.png?HW-CC-KV=V1&HW-CC-Date=20261216T093742Z&HW-CC-Expire=31536000000&HW-CC-Sign=51BB81A4A758900FD2DADAD81D7B1D9205FE6AC92D192011ADB887D212E5711F "点击放大")
* 方案二：禁止手动滑动和导航点切换。 通过设置enabled属性为false，使Swiper组件不可交互，不响应事件。此时Swiper组件可以通过[SwiperController](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#swipercontroller)的showNext和showPrevious方法进行翻页。

  代码示例如下：

  ```screen
  @Entry
  @Component
  struct DisableSwiperTwo {
    private swiperController: SwiperController = new SwiperController();
    @State canSwiper: boolean = true;// 设置组件是否可交互

    build() {
      Column() {
        Swiper(this.swiperController) {
          ForEach(['1', '2', '3'], (item: string) => {
            Text(`Item${item}`)
              .width('100%')
              .height(250)
              .backgroundColor('#F1F3F5')
              .textAlign(TextAlign.Center)
              .fontSize(30)
          })
        }
        .indicator(true)
        .enabled(this.canSwiper)
        .displayCount(1)
        .padding(16)

        Column({ space: 12 }) {
          Button('showNext')
            .onClick(() => {
              this.swiperController.showNext();
            })
          Button('showPrevious')
            .onClick(() => {
              this.swiperController.showPrevious();
            })
          Button('canSwiper')
            .onClick(() => {
              this.canSwiper = !this.canSwiper;
            })
        }.margin(5)
      }
    }
  }
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/v9sCqEhoRT2V71zz82oHxg/zh-cn_image_0000002658794121.png?HW-CC-KV=V1&HW-CC-Date=20261216T093742Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CA2A762FE9DD799B9C97CFD4011DC07748DDA0365516DAAE541343210AE3D71 "点击放大")

