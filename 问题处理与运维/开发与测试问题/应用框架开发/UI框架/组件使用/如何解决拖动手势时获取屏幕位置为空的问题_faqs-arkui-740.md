# 如何解决拖动手势时获取屏幕位置为空的问题

## 问题现象

在实现滑动手势PanGesture时，使用双指操作（做缩放捏合动作，没有添加捏合手势），会造成异常闪退。闪退日志：

```screen
Cannot read property displayX of undefined。
```

问题代码示例参考如下：

```ts
@Entry
@Component
struct GetScreen {
  @State touchX: number = 0;
  @State touchY: number = 0;

  build() {
    Column() {
      Column() {
      }
      .width(300)
      .height(500)
      .border({ width: 0.5, color: '#000' })
      .gesture(
        PanGesture()
          .onActionStart((event: GestureEvent | undefined) => {
            if (event && event.fingerList.length > 0) {
              this.touchX = event.fingerList[0].displayX
              this.touchY = event.fingerList[0].displayY
              console.info(`fingerList: ${JSON.stringify(event.fingerList[0])}`)
          // ...
            }
          })
          .onActionUpdate((event?: GestureEvent | undefined) => {
            if (event && event.fingerList.length > 0) {
              this.touchX = event.fingerList[0].displayX
              this.touchY = event.fingerList[0].displayY
              console.info(`fingerList: ${JSON.stringify(event.fingerList[0])}`)
           // ...
            }
          })
      )
    }
    .height('100%')
    .width('100%')
    .padding(24)
  }
}
```

问题效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/bck_oJtPTmuE0z5vDM1Zxg/zh-cn_image_0000002658914681.gif?HW-CC-KV=V1&HW-CC-Date=20261204T072914Z&HW-CC-Expire=31536000000&HW-CC-Sign=C82D058F660AA5E1F603ECD05275705A49165906F54715AFC4111D1561F293BC "点击放大")

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/NhMSSlX8SUCwKVm5P4_XSA/zh-cn_image_0000002658794731.gif?HW-CC-KV=V1&HW-CC-Date=20261204T072914Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC265D23E8182B7CB2E28664B7C26B5222BF3471B7E50E672A783BF520C5D141 "点击放大")

## 背景知识

* [滑动手势](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-gestures-pangesture)用于触发拖动手势事件，滑动达到最小滑动距离（默认值为5vp）时拖动手势识别成功。
* 事件参数[GestureEvent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-gesture-common#gestureevent对象说明)对象中fingerList中会包含触发事件的所有触点信息。

## 问题定位

根据报错信息：

```screen
Cannot read property displayX of undefined
```

可知event.fingerList[0]上没有displayX属性。

## 分析结论

fingerList[0]会存在值为空的情况。比如两个手指操作的场景，第1、2个手指按下，后面第1个手指先抬起，这时fingerList[0]的值为空。

## 修改建议

处理时加一个判断条件，在fingerList[0]有值的情况下获取其属性。

```ts
@Entry
@Component
struct GetScreen {
  @State touchX: number = 0;
  @State touchY: number = 0;

  build() {
    Column() {
      Column() {
      }
      .width(300)
      .height(500)
      .border({ width: 0.5, color: '#000' })
      .gesture(
        PanGesture()
          .onActionStart((event: GestureEvent | undefined) => {
        // 当event.fingerList[0]有值时，再去获取屏幕位置
            if (event && event.fingerList.length > 0 && event.fingerList[0]) {
              this.touchX = event.fingerList[0].displayX;
              this.touchY = event.fingerList[0].displayY;
              console.info(`fingerList: ${event.fingerList[0]}`);
          // ...
            }
          })
          .onActionUpdate((event?: GestureEvent | undefined) => {
         // 当event.fingerList[0]有值时，再去获取屏幕位置
            if (event && event.fingerList.length > 0 && event.fingerList[0]) {
              this.touchX = event.fingerList[0].displayX;
              this.touchY = event.fingerList[0].displayY;
              console.info(`fingerList: ${JSON.stringify(event.fingerList[0])}`);
          // ...
            }
          })
      );
    }
    .height('100%')
    .width('100%')
    .padding(24);
  }
}
```

