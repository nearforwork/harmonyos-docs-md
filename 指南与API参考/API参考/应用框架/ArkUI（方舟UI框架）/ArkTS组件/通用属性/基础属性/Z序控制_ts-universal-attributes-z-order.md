# Z序控制

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

组件的Z序，设置同一容器中兄弟组件的堆叠顺序。
> 说明
>
> 从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## zIndex

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

zIndex(value: number): T

设置组件的堆叠顺序。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:----|:-----|:-|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|value|number|是|同一容器中兄弟组件显示层级关系。zIndex值越大，显示层级越高，即zIndex值大的组件会覆盖在zIndex值小的组件上方；不同容器内的组件无法根据zIndex值改变跨容器显示层级。当不涉及新增或减少兄弟节点，动态改变zIndex时会在zIndex改变前层级顺序的基础上进行稳定排序；涉及新增或减少兄弟节点时，zIndex值越大，显示层级越高，zIndex值相等时将按声明顺序显示，即后声明的组件会覆盖在先声明的组件上方。|

**返回值：**

|类型|说明|
|:-|:-------------|
|T|返回当前组件，用于链式调用。|

## 示例

> phone | 2in1 | tablet | tv | car | wearable

### 示例1（设置组件堆叠顺序）

> phone | 2in1 | tablet | tv | car | wearable

该示例通过zIndex设置组件堆叠顺序。

```ts
// xxx.ets
@Entry
@Component
struct ZIndexExample {
  build() {
    Column() {
      Stack() {
        // Stack会重叠组件，默认后定义的在最上面，具有较高zIndex值的元素在zIndex较小的元素前面
        // Text1设置zIndex值为2
        Text('1, zIndex(2)')
          .size({ width: '40%', height: '30%' }).backgroundColor(0xbbb2cb)
          .zIndex(2)
        // Text2设置zIndex值为1
        Text('2, zIndex(1)')
          .size({ width: '70%', height: '50%' }).backgroundColor(0xd2cab3).align(Alignment.TopStart)
          .zIndex(1)
        // Text3设置zIndex值为0
        Text('3, zIndex(0)')
          .size({ width: '90%', height: '80%' }).backgroundColor(0xc1cbac).align(Alignment.TopStart)
          .zIndex(0)
      }.width('100%').height(200)
    }.width('100%').height(200)
  }
}
```

Stack容器内子组件不设置zIndex时，默认按照声明顺序显示，后声明的组件会覆盖在先声明的组件上方。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/_lSOK_ouRLyOaxPPPKgJtQ/zh-cn_image_0000002806147024.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=A495B9DE226A33A6502ABE04CE77C77C5B15280CF40306167FCAF8889DD09E2E)

Stack容器子组件设置zIndex后的效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/7kh-yj5pQwOmLXjnW-5wGw/zh-cn_image_0000002834386785.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=E503835D5BA37F08A1F6500F34573AF00018F4D202B046D15D1FD7716AD321C6)

### 示例2（动态修改zIndex属性）

> phone | 2in1 | tablet | tv | car | wearable

该示例使用Button组件动态修改zIndex属性。

```ts
// xxx.ets
@Entry
@Component
struct ZIndexExample {
  @State zIndex_: number = 0;

  build() {
    Column() {
      // 点击Button改变zIndex后，在点击Button前的层级顺序上根据zIndex进行稳定排序。
      Button('change Text2 zIndex')
        .onClick(() => {
          this.zIndex_ = (this.zIndex_ + 1) % 3;
        })
      Stack() {
        // Text1设置zIndex值为1
        Text('1, zIndex(1)')
          .size({ width: '70%', height: '50%' }).backgroundColor(0xd2cab3).align(Alignment.TopStart)
          .zIndex(1)
        // Text2设置zIndex默认值为0
        Text('2, default zIndex(0), now zIndex:' + this.zIndex_)
          .size({ width: '90%', height: '80%' }).backgroundColor(0xc1cbac).align(Alignment.TopStart)
          .zIndex(this.zIndex_)
      }.width('100%').height(200)
    }.width('100%').height(200)
  }
}
```

不点击Button修改zIndex值的效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/B733ZHGJR3255XAstmwPoA/zh-cn_image_0000002805987094.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=6473910F7AAFB4C86B70BB43198F873772D6C4F4F5AD413D9E50E5408CC37C77)

点击Button动态修改zIndex，使Text1和Text2的zIndex相等，因为在点击Button前的层级顺序上根据zIndex进行稳定排序，层级顺序不发生改变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/TKngPSaUTW6GJwjyZVpi3Q/zh-cn_image_0000002834466779.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=D99EB53C3E469ED767B25A243B11B7BCF4D9A3A25E85A3D06E45D4882C82E783)

点击Button动态修改zIndex，使Text2的zIndex大于Text1，层级顺序发生改变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/KAMP4yqDSqeARRKKndDa6A/zh-cn_image_0000002806147026.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=C94067E7E551E2A871F2F0549F03F1A34FE2DF7C08A1850E78E0ABE54AAFB2D2)

### 示例3（设置不同容器内组件的zIndex属性）

> phone | 2in1 | tablet | tv | car | wearable

该示例在不同容器内设置zIndex属性。其中，Text1、Text2在同一个Stack容器内，Text3在另一个Stack容器内。虽然Text3的zIndex值最小，但Text1、Text2仍无法根据zIndex值显示在Text3的上方。

```ts
// xxx.ets
@Entry
@Component
struct ZIndexExample {
  build() {
    Stack() {
      Stack() {
        // Text1设置zIndex值为2
        Text('1, zIndex(2)')
          .size({ width: '40%', height: '30%' }).backgroundColor(0xbbb2cb)
          .zIndex(2)
        // Text2设置zIndex值为1
        Text('2, zIndex(1)')
          .size({ width: '70%', height: '50%' }).backgroundColor(0xd2cab3).align(Alignment.TopStart)
          .zIndex(1)
      }.width('100%').height(200)

      Stack() {
        // zIndex在不同容器的组件中无法生效，Text3会显示在最上方
        // Text3设置zIndex值为0
        Text('3, zIndex(0)')
          .size({ width: '90%', height: '80%' }).backgroundColor(0xc1cbac).align(Alignment.TopStart)
          .zIndex(0)
      }.width('100%').height(200)
    }.width('100%').height(200)
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/TkV3CS5aTgG-ECvLJpMi8g/zh-cn_image_0000002834386787.png?HW-CC-KV=V1&HW-CC-Date=20261215T061806Z&HW-CC-Expire=31536000000&HW-CC-Sign=59098348E8C084FD3FA88DB397B5E3A476DE985CEB0A648A1BC2DA6C30FA9EC0)

