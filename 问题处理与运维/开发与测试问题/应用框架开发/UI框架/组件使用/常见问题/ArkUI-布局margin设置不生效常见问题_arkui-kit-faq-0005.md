# ArkUI-布局margin设置不生效常见问题

**Q：组件设置margin属性添加外边距未生效？**

```ts
@Entry
@Component
struct Page {
  build() {
    Column() {
      Column() {
        Text('这是一个输入文本')
          .margin({ left: 40, right: 40 })
          .width('100%')
          .height(40)
          .fontSize(16)
          .borderRadius(20)
          .textIndent(20)
          .backgroundColor('#E5E5EA')
      }
      .backgroundColor('#f1f3f5')
      .width('100%')
      .height(72)
      .justifyContent(FlexAlign.Center)
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}
```

问题效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/gmWYxX6RRe6wNvov-zxMQQ/zh-cn_image_0000002792081947.png?HW-CC-KV=V1&HW-CC-Date=20261201T073115Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECAF7110D708768A65CD9C089AA5703B45D0357AEFA246CEE998D118572E40FC "点击放大")

**A**：上述问题是因为子组件设置了宽度为100%，且同时设置了相同的左右margin值，即设置子元素与父元素左右保持相同的距离，但由于宽度为100%，左右设置了相同的margin导致左右边距相互抵消，实际的margin出现在了屏幕之外，想要实现子元素距离父元素左右有一定的距离可以通过下面两种方式进行处理。

* 方案一： 使用calc计算特性，计算出子元素的宽度，并居中显示。

  ```ts
  @Entry
  @Component
  struct PlanA {
    build() {
      Column(){
        Column() {
          Text('这是一个文本')
            .width('calc(100% - 80vp)')
            .height(40)
            .fontSize(16)
            .borderRadius(20)
            .textIndent(20)
            .backgroundColor('#E5E5EA')
        }
        .backgroundColor('#f1f3f5')
        .width('100%')
        .height(72)
        .justifyContent(FlexAlign.Center)
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
  }
  ```

* 方案二： 通过给子元素外层嵌套元素，给外层元素添加padding属性实现。

  ```ts
  @Entry
  @Component
  struct PlanB {
    build() {
      Column(){
        Column() {
          Column() {
            Text('这是一个输入文本')
              .width('100%')
              .height(40)
              .fontSize(16)
              .borderRadius(20)
              .textIndent(20)
              .backgroundColor('#E5E5EA')
          }
          .width('100%')
          .padding({ left: 40, right: 40 })
        }
        .backgroundColor('#f1f3f5')
        .width('100%')
        .height(72)
        .justifyContent(FlexAlign.Center)
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
  }
  ```

  效果预览：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/ACSmA8IqQ1icD-XKSc-xQw/zh-cn_image_0000002762843308.png?HW-CC-KV=V1&HW-CC-Date=20261201T073115Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8F1906608687240DB8F91B9CB7CAC57D679A686B7CD9F9DC24FE31579100E85 "点击放大")

