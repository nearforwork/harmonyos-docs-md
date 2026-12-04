# 如何对SelectDialog的单选项进行增减

## 问题现象

如图所示，[纯列表弹出框](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-dialog#示例2纯列表弹出框)提供如下的示意图，如何自定义单选项的数量，使得弹窗属性title的内容是从string数组foreach遍历获取？

问题效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/tWHUuHnrQ26pYpjhcBC9aA/zh-cn_image_0000002658969515.png?HW-CC-KV=V1&HW-CC-Date=20261204T072912Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F0A36A0E8E7EA9313457E32E3799C151BCE9227DB96D07BE8284B242D24C1C1 "点击放大")

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/Xvz-g5RgQGK8zEIJqL7OMw/zh-cn_image_0000002628610296.gif?HW-CC-KV=V1&HW-CC-Date=20261204T072912Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCCAF42F2B3A5D136D3E195150C27BB00FBD3F84164BA3555430C4DA0268D0B2 "点击放大")

## 背景知识

[SelectDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-dialog#selectdialog)：选择类弹出框，弹框中以列表或网格的形式提供可选的内容。

## 解决方案

在aboutToAppear中使用for循环动态初始化SelectDialog的radioContent。

```ts
import { SelectDialog } from '@kit.ArkUI';

@Entry
@Component
struct SelectDialogDemo {
 // title数组
  titleList: string[] = [];
 // SelectDialog的radioContent进行初始化
  radioContent: Array<SheetInfo> = [];
// 设置默认选中radio的index
  radioIndex = 0;
  dialogControllerList: CustomDialogController = new CustomDialogController({
    builder: SelectDialog({
      title: '文本标题',
      selectedIndex: this.radioIndex,
      confirm: {
        value: '取消',
        action: () => {
        },
      },
   // 将初始化后的radioContent赋值给SelectDialog的radioContent属性
      radioContent: this.radioContent
    }),
  });

  build() {
    Row() {
      Stack() {
        Column() {
          Button('纯列表弹出框')
            .width(96)
            .height(40)
            .onClick(() => {
              this.titleList.push('文本');
              this.titleList.push('文本文本');
              this.titleList.push('文本文本文本');
              this.titleList.push('文本文本文本文本');
              this.titleList.push('文本文本文本文本文本');
              this.titleList.push('文本文本文本文本文本文本');

          // 赋值给radioContent
              this.titleList.forEach((value: string, index: number) => {
                let sheetInfo: SheetInfo = {
                  title: value,
                  action: () => {
                    this.radioIndex = index;
                  }
                };
                this.radioContent.push(sheetInfo);
              });
              this.dialogControllerList.open();
            });
        }.margin({ bottom: 300 });
      }
      .align(Alignment.Bottom)
      .width('100%')
      .height('100%');
    }
    .backgroundImageSize({ width: '100%', height: '100%' })
    .height('100%');
  }
}
```

