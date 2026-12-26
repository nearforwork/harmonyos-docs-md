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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/0T-ktctBT-GDZXtObTNBRw/zh-cn_image_0000002843779447.png?HW-CC-KV=V1&HW-CC-Date=20261225T101753Z&HW-CC-Expire=31536000000&HW-CC-Sign=D97C7B9BFAC0E65B70054820DFC8E86364382ABCBA9A1D81F0F460C36A02E901)

Stack容器子组件设置zIndex后的效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/cpann43gSWqwfdIZBj30Xw/zh-cn_image_0000002815739656.png?HW-CC-KV=V1&HW-CC-Date=20261225T101753Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0AA5F70F8554B351C3CFDD2EB31088859DADC1DF50A4D4AF1AF74A197312DEE)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/7I1bpzOtR5y5os3h3io6cQ/zh-cn_image_0000002815579686.png?HW-CC-KV=V1&HW-CC-Date=20261225T101753Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF45E1CAC644017BF76142E03023F0C1B4F586C65E37E04A19A65DBC64A3D39)

点击Button动态修改zIndex，使Text1和Text2的zIndex相等，因为在点击Button前的层级顺序上根据zIndex进行稳定排序，层级顺序不发生改变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/Z3tfXXedQae9MUNVx3i0KA/zh-cn_image_0000002843859429.png?HW-CC-KV=V1&HW-CC-Date=20261225T101753Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8573E1EDA246097D14DB2980FF45A953EA71072EA068E0A44D3A7C14971AD1D)

点击Button动态修改zIndex，使Text2的zIndex大于Text1，层级顺序发生改变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/GRXTJRFTSmy7bbTi-5lE7w/zh-cn_image_0000002843779449.png?HW-CC-KV=V1&HW-CC-Date=20261225T101753Z&HW-CC-Expire=31536000000&HW-CC-Sign=98049A943664A1177F8C4BA15B90F597849203CE084F04BC52C6E1216DED35F8)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/kEpYKlAXSRi9-gTTex7w5g/zh-cn_image_0000002815739658.png?HW-CC-KV=V1&HW-CC-Date=20261225T101753Z&HW-CC-Expire=31536000000&HW-CC-Sign=5102B8DC334B60F6FBB11FD6C912F424EF85CED11EF1D5B862D392545755F8B8)

