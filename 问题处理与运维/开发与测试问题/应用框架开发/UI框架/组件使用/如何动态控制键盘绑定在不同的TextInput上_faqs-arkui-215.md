# 如何动态控制键盘绑定在不同的TextInput上

软键盘的收起和弹出与输入框的获焦和失焦相关。可以通过 focusControl 动态控制输入框焦点的转移，从而控制软键盘的显示和隐藏。将焦点转移到目标输入框可以实现键盘的动态切换。参考代码如下：

```ts
@Entry
@Component
struct DynamicControlKeyboard {
 // Whether focus is on "key1" TextInput
  private flag: boolean = true;
  @Builder
  customKeyboardBuilder() {
    Row() {
      Text('Customize keyboard')
    }
    .justifyContent(FlexAlign.Center)
    .width('1260px')
    .height('1161px')
    .backgroundColor(Color.Brown)
  }
  build() {
    Column({space: 10}) {
      TextInput()
        .key('key1')
        .onAppear(() => {
          focusControl.requestFocus('key1');
        })
        .defaultFocus(true)
      TextInput()
        .key('key2')
        .customKeyboard(this.customKeyboardBuilder())
      Button('Switch TextInput')
        .onClick(() => {
          if (this.flag) {
            console.info('TextInput2 ==> ' + focusControl.requestFocus('key2'));
          } else {
            console.info('TextInput1 ==> ' + focusControl.requestFocus('key1'));
          }
          this.flag = !this.flag;
        })
      Button()
        .width(0)
        .height(0)
        .key('key3')
    }
    .padding({ top: 20 })
    .width('100%')
    .height('100%')
    .onClick(() => {
      focusControl.requestFocus('key3');
    })
  }
}
```

效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/wGDETjghRXOD3CicJeBXmQ/zh-cn_image_0000002624475924.png?HW-CC-KV=V1&HW-CC-Date=20261204T072910Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D74527A04696622761CE00C3579FA0FEA765CCA6CDBF0B7AAE2346F3ABB743A)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/HP-KjRIjTjOLpXTeWZx2Og/zh-cn_image_0000002654835233.png?HW-CC-KV=V1&HW-CC-Date=20261204T072910Z&HW-CC-Expire=31536000000&HW-CC-Sign=E609ECEAB7F21E2C42884928F44147770E6903E742560E3B40B6DFA4E283112D "点击放大")

**参考链接**

[focusControl](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-focus#focuscontrol9)

