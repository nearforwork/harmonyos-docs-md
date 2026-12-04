# TextInput组件如何实现文本默认选中效果

## 问题现象

页面初次构建完成时，如何使TextInput组件获取焦点并且默认文本全部选中？

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/-pDk8aGIR1-dU4PsWqXgsw/zh-cn_image_0000002658841263.png?HW-CC-KV=V1&HW-CC-Date=20261204T072912Z&HW-CC-Expire=31536000000&HW-CC-Sign=D96827232DF23B42087654AF9E92DA8008D82EAE11EDE95EC54AA9DDC6304762 "点击放大")

## 背景知识

* [TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)：单行文本输入框组件。
* [defaultFocus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-focus#defaultfocus9)：设置当前组件是否为当前页面上的默认焦点。
* [setTextSelection](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput#settextselection10)：设置文本选择区域并高亮显示。

## 解决方案

1. 使用defaultFocus属性可使TextInput组件在页面初次构建完成时自动获取焦点。
2. 配合setTextSelection方法设置文本选择区域并高亮显示实现文本默认选中效果。

示例参考如下：

```screen
@Entry
@Component
struct SelectedIndex {
  text: string = 'Hello World';
  controller: TextInputController = new TextInputController();

  build() {
    Row() {
      TextInput({
        text: '选中默认文本内容',
        placeholder: 'input your word...',
        controller: this.controller
      })
        .width('100%')
        .defaultFocus(true) // 默认获取焦点
        .onFocus(() => {
          this.controller.setTextSelection(0, this.text.length);// 选择文本区域
        });
    }
    .padding({ left: 16, right: 16 })
    .width('100%')
    .height('100%');
  }
}
```

## 总结

setTextSelection要在TextInput组件获焦时执行才能生效。

