# Badge组件如何实现点击灰点处和按钮事件都生效

## 问题现象

点击按钮蓝色部分才会响应点击事件，被灰点遮挡的部分点击无响应，如何实现点击灰点处和按钮事件都生效？

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/twEjq4VIT7yKglSaTuICSg/zh-cn_image_0000002658969083.png?HW-CC-KV=V1&HW-CC-Date=20261201T073115Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2CD5BEA0E88E6A265B6ECA4162C58A9DC1518FC6BAA1C9ADBDCF8166F00FEFA "点击放大")

问题代码示例参考如下：

```ts
@Entry
@Component
struct BadgeClickTest {
  @State badgeCount: number = 80;

  build() {
    Stack() {
      Badge({
        count: this.badgeCount,
        maxCount: 99,
        position: { x: 90, y: 5 },
        style: {
          fontSize: '20vp',
          badgeColor: '#ddd',
          badgeSize: 30,
          borderWidth: 0
        }
      }) {
        Button('点击+1')
          .width(170)
          .padding({ left: 25 })
          .fontSize(18)
          .align(Alignment.Start)
          .onClick(() => {
            this.badgeCount += 1
          })
          .backgroundColor('#0D5AF5')
      }
    }.width('100%').height('100%')
  }
}
```

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/WeGnw8SbR1y-eFYdmBafcQ/zh-cn_image_0000002658849135.gif?HW-CC-KV=V1&HW-CC-Date=20261201T073115Z&HW-CC-Expire=31536000000&HW-CC-Sign=02C5221D6985049588B80D27A1EC0D54D57DAC4760FF93383FA16BEEC72C8C2B "点击放大")

## 背景知识

* [Badge](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-badge)：信息标记组件，可以附加在单个组件上用于信息提醒的容器组件。
* [Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)：堆叠容器，子组件按照顺序依次入栈，后一个子组件覆盖前一个子组件。

## 解决方案

将按钮点击事件迁移至Badge组件，可以实现点击灰点处和按钮事件都生效。

```ts
@Entry
@Component
struct BadgeClickTest {
  @State badgeCount: number = 80;

  build() {
    Stack() {
      Badge({
        count: this.badgeCount,
        maxCount: 99,
        position: { x: 90, y: 5 },
        style: {
          fontSize: '20vp',
          badgeColor: '#ddd',
          badgeSize: 30,
          borderWidth: 0
        }
      }) {
        Button('点击+1')
          .width(170)
          .padding({ left: 25 })
          .fontSize(18)
          .align(Alignment.Start)
      }
      .onClick(() => {
        //将按钮点击事件迁移至Badge组件
        this.badgeCount += 1;
      })
    }
    .width('100%')
    .height('100%')
  }
}
```

