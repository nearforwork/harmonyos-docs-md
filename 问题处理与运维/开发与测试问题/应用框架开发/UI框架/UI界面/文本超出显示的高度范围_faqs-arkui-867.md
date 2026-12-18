# 文本超出显示的高度范围

## 问题现象

文本超出了当前显示的高度范围，与背景框冲突。

## 背景知识

* [Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)：显示一段文本的组件，默认自动折行。
* [textOverflow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#textoverflow)：设置文本超长时的显示方式。
* [maxLines](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#maxlines)：设置文本的最大行数。默认情况下，文本是自动折行的，如果指定此属性，则文本最多不会超过指定的行。如果有多余的文本，可以通过[textOverflow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#textoverflow)来指定截断方式。
* [bindContextMenu](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-menu#bindcontextmenu8)：给组件绑定菜单，控制菜单显隐的触发方式为长按或右键点击，弹出的菜单项需自定义。

## 问题定位

1. 通过DevEco Testing For Device的UIViewer工具可以看到[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)组件的宽为1197，高为130。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/xCFXgrG-QNCgdOk8UxJ7qQ/zh-cn_image_0000002628558798.png?HW-CC-KV=V1&HW-CC-Date=20261218T030512Z&HW-CC-Expire=31536000000&HW-CC-Sign=01E9B8F6B4D2E858C622B321AFAE3FC49BAEFA6BD69C66705F0C4FFF478E28B7 "点击放大")
2. 父组件Column的宽为1216，高为260。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/c6myHv7_TduQriiJ4OAdPA/zh-cn_image_0000002658918115.png?HW-CC-KV=V1&HW-CC-Date=20261218T030512Z&HW-CC-Expire=31536000000&HW-CC-Sign=78880937DF19FF2E1EF5C689AEC8188071ABE9C655DA65AC829D7800028865C7 "点击放大")

3. [Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)文本组件和其父组件宽高属性正常，但文本显示高度明显超过了[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)和其父组件的高度范围。

## 分析结论

[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)文本组件是默认自动折行，当文本内容过多时，会超过组件的显示区域。

## 修改建议

* 方案一：使用滚动组件嵌套[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)组件，当[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)的文本内容超出范围时，可以通过滚动显示。

  ```screen
  @Entry
  @Component
  struct LongTextSolution1 {
    textContent: string =
      "这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。" +
        "这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。";

    build() {
      Column() {
        Scroll() {
          Column() {
            Text(this.textContent)
              .fontSize(16);
          }
          .width('100%');
        }
        .width('90%')
        .height(100)
        .padding(10)
        .borderRadius(12)
        .scrollBar(BarState.Off)
        .backgroundColor('#f1f3f5');
      }
      .width('100%')
      .alignItems(HorizontalAlign.Center)
      .margin({ top: 16 });
    }
  }
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/tFAP-GPsSPGq9nQfnuOKJg/zh-cn_image_0000002628398898.png?HW-CC-KV=V1&HW-CC-Date=20261218T030512Z&HW-CC-Expire=31536000000&HW-CC-Sign=57169EC068A92193331C4D09E182DAB4848111689F53F31478F002494CD768CD "点击放大")
* 方案二：配置[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)组件的[maxLines](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#maxlines)和[textOverflow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#textoverflow)属性，使得文本最大显示行数在组件高度范围内，并且超出部分通过省略号显示。长按文本通过bindContextMenu绑定菜单显示完整内容。

  ```screen
  @Entry
  @Component
  struct LongTextSolution2 {
    textContent: string =
      "这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。" +
        "这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。";

    build() {
      Column() {
        Column() {
          Text(this.textContent)
            .fontSize(16)
            .maxLines(4)
            .width('100%')
            .textOverflow({ overflow: TextOverflow.Ellipsis })
            .bindContextMenu(this.buildContextMenu, ResponseType.LongPress, { backgroundColor: Color.White });
        }
        .width('90%')
        .height(100)
        .padding(10)
        .borderRadius(12)
        .backgroundColor('#f1f3f5');
      }
      .width('100%')
      .alignItems(HorizontalAlign.Center)
      .margin({ top: 16 });
    }

    @Builder
    buildContextMenu() {
      Text(this.textContent)
        .fontSize(16)
        .margin(24);
    }
  }
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/avGlTapAR0uUjV3YRh2tIg/zh-cn_image_0000002658798175.png?HW-CC-KV=V1&HW-CC-Date=20261218T030512Z&HW-CC-Expire=31536000000&HW-CC-Sign=185456AA108C0D58E4FAAD5FC7AD610C7D0CB1462D9D4DFA48F4155DF1F048C2 "点击放大")
* 方案三：[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)父组件高度设置为auto或自定义高度。

  ```screen
  @Entry
  @Component
  struct LongTextSolution3 {
    textContent: string =
      "这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。" +
        "这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。这是一段测试文本。";

    build() {
      Column() {
        Column() {
          Text(this.textContent)
            .fontSize(16)
            .height('auto');

        }
        .width('90%')
        .height('auto')
        .padding(10)
        .borderRadius(12)
        .backgroundColor('#f1f3f5');
      }
      .width('100%')
      .alignItems(HorizontalAlign.Center)
      .margin({ top: 16 });
    }
  }
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/fgcwYDMlTpm80ZOFX8fNTQ/zh-cn_image_0000002628558802.png?HW-CC-KV=V1&HW-CC-Date=20261218T030512Z&HW-CC-Expire=31536000000&HW-CC-Sign=39D15A3877AE5C46481D4B619A3C3917E140AD7DDB8AFE39C35BF5C4067D0E96 "点击放大")

