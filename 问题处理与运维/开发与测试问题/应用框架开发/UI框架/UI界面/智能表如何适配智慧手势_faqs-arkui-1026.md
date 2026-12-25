# 智能表如何适配智慧手势

## 问题现象

智慧手势是智能穿戴设备除屏幕交互、表冠交互和按键交互外的独特感知交互方式，应用如何进行适配？

## 效果预览

1. 佩戴智能表，开启智慧手势识别开关：设置-手势-智慧手势识别。打开应用： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/niReUCi1SsiEZjFYTWA3wg/zh-cn_image_0000002658804083.png?HW-CC-KV=V1&HW-CC-Date=20261225T062438Z&HW-CC-Expire=31536000000&HW-CC-Sign=B58E54056239BE3385E2642D15594B6E0A485E6E99586321C5984EDC3A90E29A "点击放大")

2. 捏合确认，第一个按钮文字变为"Confirmed"： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/X1_TH83cQDyD2llhcT3gUQ/zh-cn_image_0000002628564720.png?HW-CC-KV=V1&HW-CC-Date=20261225T062438Z&HW-CC-Expire=31536000000&HW-CC-Sign=07FD10D04524A479F1B03998D24EAC012187FA941F63179B0E496F87A63B58EB "点击放大")

3. 滑动切焦，焦点从第一个按钮切换到第二个按钮： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/oyYYumzFR0CnT699mlPBCQ/zh-cn_image_0000002658924027.png?HW-CC-KV=V1&HW-CC-Date=20261225T062438Z&HW-CC-Expire=31536000000&HW-CC-Sign=29F3188A6274BF83524529AD7AAB0C4A20074903E51C5A10FBAE9466F5FCF0C1 "点击放大")

4. 捏合确认，第二个按钮文字变为"Confirmed"： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/1NDLDrEPQwiKtcRrrNmUyw/zh-cn_image_0000002628404816.png?HW-CC-KV=V1&HW-CC-Date=20261225T062438Z&HW-CC-Expire=31536000000&HW-CC-Sign=C846C6C6C88879694CAA3015A982FAE549F8F2AED54354A22CDADB81026FB82C "点击放大")

## 背景知识

* 使用智慧手势功能要确保设备上的智慧手势识别开关已打开。
* 手势类型包括捏合确认和滑动切焦。捏合确认会触发组件的[onKeyEvent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-key#onkeyevent)事件，KeyCode为KEYCODE_ENTER，type为KeyType.Down。滑动切焦会分别触发失焦组件和获焦组件的[onBlur](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-focus-event#onblur)和[onFocus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-focus-event#onfocus)事件。

## 解决方案

1. 使用[activate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-focuscontroller#activate14)激活当前界面的焦点激活态。

   ```ts
   aboutToAppear(): void {
     this.getUIContext().getFocusController().activate(true, false);
   }
   ```

2. 激活焦点激活态后，可调用[requestFocus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-focuscontroller#requestfocus12)方法使目标组件获得焦点，随后手势操作方可生效。

   ```ts
   onDidBuild(): void {
     try {
     // register a button to get focus by default.
       this.getUIContext().getFocusController().requestFocus('btn1');
     } catch (error) {
       console.error(`requestFocus function error. Code is ${error.code}, message is ${error.message}.`);
     }
   }
   ```

3. 捏合确认会触发组件的onKeyEvent事件，KeyCode为KEYCODE_ENTER，type为KeyType.Down，应用可以在该条件触发后进行功能执行。

   ```ts
   .onKeyEvent((event: KeyEvent) => {
     if (event.keyCode === KeyCode.KEYCODE_ENTER && event.type === KeyType.Down) {
      // Trigger the pinching gesture
       this.oneButton1Text = 'Confirmed';
     }
   });
   ```

4. 滑动切焦会分别触发失焦组件和获焦组件的onBlur和onFocus事件，应用可以在该条件触发后进行功能执行。

   ```ts
   .onFocus(() => {
     this.oneButton1Text = 'One';
     this.oneButton2Text = 'Two';
   })
   .onBlur(() => {
     this.oneButton1Text = 'One';
   })
   ```

5. 退出页面时，设置当前界面的焦点激活态为false，退出焦点激活态。

   ```ts
   aboutToDisappear(): void {
     this.getUIContext().getFocusController().activate(false);
   }
   ```

完整示例参考如下：

```ts
import { KeyCode } from '@kit.InputKit';
import { ColorMetrics, LengthMetrics } from '@kit.ArkUI';


@Entry
@Component
struct Index {
  @State oneButton1Text: string = 'One';
  @State oneButton2Text: string = 'Two';

  aboutToAppear(): void {
    this.getUIContext().getFocusController().activate(true, false);
  }


  onDidBuild(): void {
    try {
   // register a button to get focus by default.
      this.getUIContext().getFocusController().requestFocus('btn1');
    } catch (error) {
      console.error(`requestFocus function error. Code is ${error.code}, message is ${error.message}.`);
    }
  }


  aboutToDisappear(): void {
    this.getUIContext().getFocusController().activate(false);
  }


  build() {
    NavDestination() {
      Scroll() {
        Column({ space: 20 }) {
          Button(this.oneButton1Text)
            .width(165)
            .height(40)
            .focusBox({
              margin: LengthMetrics.px(10),
              strokeColor: ColorMetrics.rgba(255, 255, 255),
              strokeWidth: LengthMetrics.px(5)
            })
            .defaultFocus(true)
            .id('btn1')

            .onFocus(() => {
              this.oneButton1Text = 'One';
              this.oneButton2Text = 'Two';
            })
            .onBlur(() => {
              this.oneButton1Text = 'One';
            })
            .onKeyEvent((event: KeyEvent) => {
              if (event.keyCode === KeyCode.KEYCODE_ENTER && event.type === KeyType.Down) {
             // Trigger the pinching gesture
                this.oneButton1Text = 'Confirmed';
              }
            });
          Button(this.oneButton2Text)
            .width(165)
            .height(40)
            .focusBox({
              margin: LengthMetrics.px(10),
              strokeColor: ColorMetrics.rgba(255, 255, 255),
              strokeWidth: LengthMetrics.px(5)
            })
            .onFocus(() => {
              this.oneButton1Text = 'One';
              this.oneButton2Text = 'Two';
            })
            .onBlur(() => {
              this.oneButton2Text = 'Two';
            })
            .onKeyEvent((event: KeyEvent) => {
              if (event.keyCode === KeyCode.KEYCODE_ENTER && event.type === KeyType.Down) {
          // Trigger the pinching gesture
                this.oneButton2Text = 'Confirmed';
              }
            });

        }
        .alignItems(HorizontalAlign.Center)
        .justifyContent(FlexAlign.Center)
        .width('100%')
        .height('100%');
      };
    }
    .hideTitleBar(true)
    .width('100%')
    .height('100%');
  }
}
```

