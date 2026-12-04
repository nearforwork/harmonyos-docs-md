# attach设置软键盘属性inputAttribute不生效

## 问题现象

inputAttribute属性用于设置enter键的功能类型，enterKeyType:5表示"下一步"。TextInput使用attach方法唤起的软键盘，设置的inputAttribute属性初次生效，enter键的功能为"下一步"，关闭键盘后再拉起键盘，inputAttribute属性失效，enter键的功能为"完成"。

问题代码示例参考如下：

```screen
onFocus(() => {
  let textConfig: inputMethod.TextConfig = {
    inputAttribute: {
      textInputType: 0,
      enterKeyType: 5
    }
  };
  let inputMethodController = inputMethod.getController()
  inputMethodController.attach(true, textConfig, () => {
  });
})
```

问题效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/s1c36w3bS9mNKTS7SnuFUg/zh-cn_image_0000002658916947.gif?HW-CC-KV=V1&HW-CC-Date=20261204T072914Z&HW-CC-Expire=31536000000&HW-CC-Sign=10DE9EE70793A88FF26D9137761E0B5882B7390EAF72518AA4AF760E2115BEBB "点击放大")

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/xmZPO9KmQmyrW-OAOm0m_g/zh-cn_image_0000002628397738.gif?HW-CC-KV=V1&HW-CC-Date=20261204T072914Z&HW-CC-Expire=31536000000&HW-CC-Sign=02D34853D8CCD86CEB2AC82CBAEBB3A9B1CAC987A0FE7E15A27E62F38BCE63CA "点击放大")

## 背景知识

* [attach](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inputmethod#attach10)：自绘控件绑定输入法。使用callback异步回调。
* [updateAttribute](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inputmethod#updateattribute10)：更新编辑框属性信息。使用callback异步回调。当编辑框属性信息更新成功时，err为undefined；否则为错误对象。

## 解决方案

使用updateAttribute方法设置inputAttribute属性。

```screen
import { inputMethod } from '@kit.IMEKit';

@Entry
@Component
struct CustomPopup {
  @State message: string = '';

  build() {
    Column() {
      TextInput({ text: this.message, placeholder: '请输入正确内容' })
        .onChange((value: string) => {
          this.message = value;
        })
        .focusable(true)
        .margin({ top: 100, left: 10, right: 10 })
        .onFocus(() => {
          let inputAttribute: inputMethod.InputAttribute = { textInputType: 0, enterKeyType: 5 };
          let inputMethodController = inputMethod.getController();
          inputMethodController.updateAttribute(inputAttribute, () => {
          });
        });
    }
    .width('100%')
    .height('100%');
  }
}
```

