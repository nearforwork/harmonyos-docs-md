# 设置应用内主题换肤

## 概述

对于采用ArkTS开发的应用，提供了应用内组件的主题换肤功能，支持局部的深浅色切换及动态换肤。目前，该功能只支持设置应用内主题换肤，暂不支持在UIAbility或窗口层面进行主题设置，同时也不支持C-API和Node-API。

## 自定义主题色

当应用需要使用换肤功能时，应自定义主题颜色。[CustomTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#customtheme)用于自定义主题色的内容，其属性可选，仅需对需要修改的token字段赋值，其余token将继承系统默认颜色值，可参考[系统默认的token颜色值](#系统缺省token色值)。请参照以下示例自定义主题色：

```TypeScript
import { CustomColors, CustomTheme } from '@kit.ArkUI';

export class AppColors implements CustomColors {
  // 自定义主题色
  public brand: ResourceColor = '#FF75D9';
  // 使用$r，让一级警示色在深色和浅色模式下，设置为不同的颜色
  public warning: ResourceColor = $r('sys.color.ohos_id_color_warning');
}

export class AppTheme implements CustomTheme {
  public colors: AppColors = new AppColors();
}

export let gAppTheme: CustomTheme = new AppTheme();
```

## 设置应用内组件自定义主题色

* 若在页面入口处设置应用内组件自定义主题色，需确保在页面build前执行[ThemeControl](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#themecontrol).[setDefaultTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#setdefaulttheme)。

  示例代码中，[onWillApplyTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-custom-component-lifecycle#onwillapplytheme12)回调函数用于使自定义组件获取当前生效的Theme对象。

  ```TypeScript
  // Index.ets
  import { Theme, ThemeControl } from '@kit.ArkUI';
  import { gAppTheme } from './AppTheme';

  // 在页面build前执行ThemeControl
  ThemeControl.setDefaultTheme(gAppTheme);

  @Entry
  @Component
  struct DisplayPage {
    @State menuItemColor: ResourceColor = $r('sys.color.background_primary');

    onWillApplyTheme(theme: Theme) {
      this.menuItemColor = theme.colors.backgroundPrimary;
    }

    build() {
      Column() {
        List({ space: 10 }) {
          ListItem() {
            Column({ space: '5vp' }) {
              Text('Color mode')
                .margin({ top: '5vp', left: '14fp' })
                .width('100%')
              Row() {
                Column() {
                  Text('Light')
                    .fontSize('16fp')
                    .textAlign(TextAlign.Start)
                    .alignSelf(ItemAlign.Center)
                  Radio({ group: 'light or dark', value: 'light' })
                    .checked(true)
                }
                .width('50%')

                Column() {
                  Text('Dark')
                    .fontSize('16fp')
                    .textAlign(TextAlign.Start)
                    .alignSelf(ItemAlign.Center)
                  Radio({ group: 'light or dark', value: 'dark' })
                }
                .width('50%')
              }
            }
            .width('100%')
            .height('90vp')
            .borderRadius('10vp')
            .backgroundColor(this.menuItemColor)
          }

          ListItem() {
            Column() {
              Text('Brightness')
                .width('100%')
                .margin({ top: '5vp', left: '14fp' })
              Slider({ value: 40, max: 100 })
            }
            .width('100%')
            .height('70vp')
            .borderRadius('10vp')
            .backgroundColor(this.menuItemColor)
          }

          ListItem() {
            Column() {
              Row() {
                Column({ space: '5vp' }) {
                  Text('Touch sensitivity')
                    .fontSize('16fp')
                    .textAlign(TextAlign.Start)
                    .width('100%')
                  Text('Increase the touch sensitivity of your screen' +
                    ' for use with screen protectors')
                    .fontSize('12fp')
                    .fontColor(Color.Blue)
                    .textAlign(TextAlign.Start)
                    .width('100%')
                }
                .alignSelf(ItemAlign.Center)
                .margin({ left: '14fp' })
                .width('75%')

                Toggle({ type: ToggleType.Switch, isOn: true })
                  .margin({ right: '14fp' })
                  .alignSelf(ItemAlign.Center)
              }
              .width('100%')
              .height('80vp')
            }
            .width('100%')
            .borderRadius('10vp')
            .backgroundColor(this.menuItemColor)
          }
          ListItem() {
            Column() {
              Text('Warning')
                .width('100%')
                .margin({ top: '5vp', left: '14fp' })
              Button('Text')
                .type(ButtonType.Capsule)
                .role(ButtonRole.ERROR)
                .width('40%')
            }
            .width('100%')
            .height('70vp')
            .borderRadius('10vp')
            .backgroundColor(this.menuItemColor)
          }
        }
      }
      .padding('10vp')
      .backgroundColor('#dcdcdc')
      .width('100%')
      .height('100%')
    }
  }
  ```

* 若在UIAbility中设置应用内组件自定义主题色，需在onWindowStageCreate()方法的windowStage.[loadContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#loadcontent9)的完成时回调中调用[ThemeControl](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#themecontrol).[setDefaultTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#setdefaulttheme)，设置应用内组件的自定义主题色。

  ```TypeScript
  // EntryAbility.ets
  import {AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';
  import { window, CustomColors, ThemeControl } from '@kit.ArkUI';

  class AppColors implements CustomColors {
    fontPrimary = 0xFFD53032;
    iconOnPrimary = 0xFFD53032;
    iconFourth = 0xFFD53032;
  }

  const abilityThemeColors = new AppColors();

  export default class EntryAbility extends UIAbility {
    onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
      hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onCreate');
    }

    onDestroy() {
      hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onDestroy');
    }

    onWindowStageCreate(windowStage: window.WindowStage) {
      // Main window is created, set main page for this ability
      hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageCreate');

      windowStage.loadContent('pages/Index', (err, data) => {
        if (err.code) {
          hilog.error(0x0000, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err) ?? '');
          return;
        }
        hilog.info(0x0000, 'testTag', 'Succeeded in loading the content. Data: %{public}s', JSON.stringify(data) ?? '');
        // 在onWindowStageCreate()方法中setDefaultTheme
        ThemeControl.setDefaultTheme({ colors: abilityThemeColors });
        hilog.info(0x0000, 'testTag', '%{public}s', 'ThemeControl.setDefaultTheme done');
      });
    }
  }
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/t-Mt1SyARpiM4ZhnGPvmww/zh-cn_image_0000002843777691.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AFFAF5C1BECE12DD92B863D5D7B65E36694E1EDBC7B59D83E801ACB0F0F823E)
  > 说明
  > * 当setDefaultTheme的参数为undefined时，会清除先前设置的自定义主题，默认token值对应的色值参考[系统缺省token色值](#系统缺省token色值)。
  >
  > * setDefaultTheme需要在ArkUI初始化后即windowStage.loadContent的完成时回调中使用。

## 设置应用局部页面自定义主题风格

通过设置[WithTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-with-theme)，将自定义主题Theme的配色应用于内部组件的默认样式。在WithTheme的作用范围内，组件的配色会根据Theme的配色进行调整。
> 说明
>
> 在自定义节点[BuilderNode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-buildernode)中使用[WithTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-with-theme)，为了确保显示效果正确，需手动传递系统环境变化事件，触发节点的全量更新，详细请参考BuilderNode系统环境变化更新[updateConfiguration](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-buildernode#updateconfiguration12)。

如示例所示，使用WithTheme({ theme: this.customTheme })可将作用域内组件的配色设置为自定义主题风格。后续可以通过更新this.customTheme来更换主题风格。[onWillApplyTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-custom-component-lifecycle#onwillapplytheme12)回调函数用于使自定义组件能够获取当前生效的Theme对象。

```TypeScript
import { CustomColors, CustomTheme, Theme } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';
// 请将$r('app.color.xxx')替换为实际资源文件
class AppColors implements CustomColors {
  public fontPrimary: ResourceColor = $r('app.color.brand_purple');
  public backgroundEmphasize: ResourceColor = $r('app.color.brand_purple');
}

class AppColorsSec implements CustomColors {
  public fontPrimary: ResourceColor = $r('app.color.brand');
  public backgroundEmphasize: ResourceColor = $r('app.color.brand');
}

class AppTheme implements CustomTheme {
  public colors: AppColors = new AppColors();
}

class AppThemeSec implements CustomTheme {
  public colors: AppColors = new AppColorsSec();
}

@Entry
@Component
struct DisplayPage1 {
  @State customTheme: CustomTheme = new AppTheme();
  // 请将$r('app.string.SetCustomThemeStyle')替换为实际资源文件，在本示例中该资源文件的value值为"设置应用局部页面自定义主题风格"
  @State message: ResourceStr = $r('app.string.SetCustomThemeStyle');
  count = 0;

  build() {
    WithTheme({ theme: this.customTheme }) {
      Row(){
        Column() {
          Text('WithTheme')
            .fontSize(30)
            .margin({bottom: 10})
          Text(this.message)
            .margin({bottom: 10})
          Button('change theme').onClick(() => {
            this.count++;
            if (this.count > 1) {
              this.count = 0;
            }
            switch (this.count) {
              case 0:
                this.customTheme = new AppTheme();
                break;
              case 1:
                this.customTheme = new AppThemeSec();
                break;
              default:
                break;
            }
          })
        }
        .width('100%')
      }
      .height('100%')
      .width('100%')
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/MFaycp-RQ32NbmEVubrBmA/zh-cn_image_0000002815737902.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=22A7122873338D5F2EDA1B4B57C46954927C7EEB4394362E9C9343FB2D1BBFB4)

## 设置应用页面局部深浅色

通过[WithTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-with-theme)可以设置三种颜色模式，跟随系统模式，浅色模式和深色模式。

在WithTheme的作用范围内，组件的样式资源值会根据指定的模式，读取对应的深浅色模式系统和应用资源值。这意味着，在WithTheme作用范围内，组件的配色会根据所指定的深浅模式进行调整。

如下面的示例所示，通过WithTheme({ colorMode: ThemeColorMode.DARK })，可以将作用范围内的组件设置为深色模式。

设置局部深浅色时，需要添加dark.json资源文件，深浅色模式才会生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/GbsWd2W7SIqJ0uwAAmi77Q/zh-cn_image_0000002815577932.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A45E60CBD3F6BED4069E40B7BA6D6D8FEABCBB952C5119FDC7AAF52B9BF9DF7)

dark.json数据示例：

```ts
  {
    "color": [
      {
        "name": "start_window_background",
        "value": "#000000"
      }
    ]
  }
```

```TypeScript
import { ThemeControl } from '@kit.ArkUI';

ThemeControl.setDefaultTheme(undefined);

@Entry
@Component
struct DisplayPage3 {
  @State message: string = 'Hello World';
  @State colorMode: ThemeColorMode = ThemeColorMode.DARK;

  build() {
    WithTheme({ colorMode: this.colorMode }) {
      Row() {
        Column() {
          Text(this.message)
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
          Button('Switch ColorMode').onClick(() => {
            if (this.colorMode === ThemeColorMode.LIGHT) {
              this.colorMode = ThemeColorMode.DARK;
            } else if (this.colorMode === ThemeColorMode.DARK) {
              this.colorMode = ThemeColorMode.LIGHT;
            }
          })
        }
        .width('100%')
      }
      .backgroundColor($r('sys.color.background_primary'))
      .height('100%')
      // 扩展安全区，实现沉浸式深浅色变更效果
      .expandSafeArea(
        [SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.END, SafeAreaEdge.BOTTOM, SafeAreaEdge.START])
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/MwFG3LqKRruHvV5qggFvAg/zh-cn_image_0000002843857675.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=7518A7F8D01EF8C6CC2D12A424B8C1FED297E3987DABF35C4FBEE7AF9844B726)

## 系统缺省token色值

|Token|场景类别|Light|说明|Dark|说明|
|:-----------------------------------------|:------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|theme.colors.brand|品牌色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/Ixzxm4EkSm-GZvTSRVVaJQ/zh-cn_image_0000002843777693.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1C7BAAFDA8F0283C48A690E13468D2A5AAB7AF18E0C0D5E09AFC0D2064F3EE9)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/RKIcv3BgTy2w9raq-zaFRg/zh-cn_image_0000002815737904.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F02AE9699616528A632B74AAF9D6005F9305D64DFB8FB34D55A726BA4283DB4)|
|theme.colors.warning|一级警示色|#ffe84026|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/y9XVnFMgQ2CYBMHSTo7IeA/zh-cn_image_0000002815577934.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DB5745BB1085555087BD343C31B74279EC7FD2C649B176B0FDE13BA7548EFD8)|#ffd94838|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/C9EkWDLCQciegoUlp1nKnA/zh-cn_image_0000002843857677.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E23857ECEE0CA7EAF7514632DAB66120B519DF4ADFE441DAD3040D64EF9B256E)|
|theme.colors.alert|二级警示色|#ffed6f21|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/9C_u6VZVSSasOMjZP8cYTA/zh-cn_image_0000002843777695.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=23029088C55DD81B2E0F309ED8BCA33E5186A1795B5B0E359FE7CA1D890257C7)|#ffdb6b42|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/KYGLbBZCQae62YGrRGYdzA/zh-cn_image_0000002815737906.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7FACC3F0D5BCBE583BB7D2BEC24AD025F39C4DBB5A29DE70CC66A0C5D09D8B1)|
|theme.colors.confirm|确认色|#ff64bb5c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/nJyIE57iTLez2J599Zg9hg/zh-cn_image_0000002815577936.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F8A4D7A3067A72FCB69A2D147DAE2C96334F975F591A6EC236DD6887104A00D)|#ff5be854|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/Kh5_7IvxRkKQ4QJSItvdqg/zh-cn_image_0000002843857679.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F9AD1452E4E82628CC5C4C36D4C7C212BC114FD20FE71188B072DF1B0EFB590)|
|theme.colors.fontPrimary|一级文本|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/wz1noBTsQwyltDGmg0fOtw/zh-cn_image_0000002843777697.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0BAF4ACC5813A48947BD75C6E4EC25A7FC4DEF43907F598B4FB83AC12E594B5)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/_QMVgqk0QNqziFhv7GrovA/zh-cn_image_0000002815737908.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB36A7517C8C30C07BE0E570D46E2A6D5201D0B88DB88E7B9DA57DA118F93FF9)|
|theme.colors.fontSecondary|二级文本|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/7Ff3BuqwQYOMXFTQN51tNg/zh-cn_image_0000002815577938.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F3A236E48E4B090D6215135B71060C80B31C3DAE83023FD63939FC0513888B4)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/Ei6SxKnQSlaYPLx5vNSJ7g/zh-cn_image_0000002843857681.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7DB7773170F08417E61C9DCEBEE17C0110D1A6206339A1120593A0FD51E8246)|
|theme.colors.fontTertiary|三级文本|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/cg_F1mgGTomLkjC3CeIe1g/zh-cn_image_0000002843777699.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=47B78399CDB65E51D3F06F43B01EAB669EDC322856C6A6E47DF20635708A39CF)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/don9hV8eRm2MJfCrowQIvQ/zh-cn_image_0000002815737910.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BD65162348320FC9D9B30B0489409A8F582E979F090A039E34AAA854BE81962)|
|theme.colors.fontFourth|四级文本|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/24RT-fgFS9GxKZqN4woK1w/zh-cn_image_0000002815577940.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FDFDF2300DD33C0F902C1C7E9F2FE140A740854B404E11CFA399B153D76A6A6)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/j3loov9DSBCImk2XhBq4AA/zh-cn_image_0000002843857683.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=321814C0BEF8E3D7F9839AE068AD232815CB41712769AC0398CE71C03F903094)|
|theme.colors.fontEmphasize|高亮文本|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/y7TMQ2KwQpS1VAa4SqFvBw/zh-cn_image_0000002843777693.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3AF166C5376880BB080BE453657DCAF6DEA5346A912D72306108F8060470427)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/D_zyuO4SQXix5yo3gQsUbg/zh-cn_image_0000002815737904.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEC86FBFD70F004D45A0B45A0F1F975920E37C8D3F9223A3E0C37B4594F39CE3)|
|theme.colors.fontOnPrimary|一级文本反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/FER7th2jTKqprCE2uRAHaA/zh-cn_image_0000002843777701.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA3B060246CD840ECBACAFFEF1F1619C4DBCFB86F3073583ABA75082CCD37205)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/ol1T8iVkRD2G3zWSZGzawQ/zh-cn_image_0000002815737912.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7DE5F9F1863FB71B85F56CA0868CE0E702DD8029CC38D38C9E90BE0C5B4A57F)|
|theme.colors.fontOnSecondary|二级文本反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/RKrhCUZpRLmJotFZg1a0aQ/zh-cn_image_0000002843857681.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF4CA86626A5CAC3C867E0A2113A634D630F463E1EB30DA111B9136A21ACEFF5)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/Rz8lYr37T-CFOgp31S5lyQ/zh-cn_image_0000002815577938.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=C95502A86DAAD357CEE431DF4ED1D7247C2562855BF9B00BC73E1B017976D7D5)|
|theme.colors.fontOnTertiary|三级文本反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/A48hX_EIRwCu5Xo_jnamRg/zh-cn_image_0000002815737910.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=39B31FD6CAF88DD0E340541E28E56E1043ACC56EEABAB679CAC4F037C282A626)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/0vucZ55mTtOXAAcJ3hdzqw/zh-cn_image_0000002843777699.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE6225221AD7E40FBD0DA775CF38CDFF9AD1BBD95D8A47937C3E4FFBB5A2826E)|
|theme.colors.fontOnFourth|四级文本反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/pWVvnczDSdSpP2lhTstygA/zh-cn_image_0000002843857683.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=341C89301163761C71EA3F7247055B32E66B31E8D2D9055B5F5635A4DC17D648)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/ngXk82TYQa6gQpddMauYEw/zh-cn_image_0000002815577940.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=137C3F39EACBA0A1CB239F209D0099D2CC8012B752DA27340C3BE34E5B5F2FAA)|
|theme.colors.iconPrimary|一级图标|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/fWd7uftKQweSnNCxYKn3Yw/zh-cn_image_0000002843777697.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=9308C4345AB499B47376019C02BC39CAFBCE1911062D553CA4D85667DB280C4A)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/KOxdsfsmTm-7qF-fSmx7GQ/zh-cn_image_0000002815737908.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA672847790A000D49A380815AADB50B1E3E4BC68241D9BE1D1A2383CA81B9C8)|
|theme.colors.iconSecondary|二级图标|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/0x7yDNkRTqmDyxTt14ho0A/zh-cn_image_0000002815577938.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5DA86CDC3F306602578FCE290BF6A4A1C570A1440DB828B0558803F2CC9EDA5)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/9AI7QId_Sua1ozIe2k8qXg/zh-cn_image_0000002843857681.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F6D46A5F500ECAB7F41CB8D4B5E2F92872E056FFD7F01C520843A5D0A2F654F)|
|theme.colors.iconTertiary|三级图标|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/gMMHtHQFS8iG62YGe7AUoA/zh-cn_image_0000002843777699.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F65F9B8F6F7A33797A3A0592199B5EC706A984E43EC65B7B2B389695BD7E6DB)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/x71hgscwRkSmygdJj54PYg/zh-cn_image_0000002815737910.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=C280E5FC0CD609C71387B16ECCCC01C8AAE4893DCD023FDB4A535D14186E607F)|
|theme.colors.iconFourth|四级图标|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/26QsR6nQSziCA6oiv1M4UA/zh-cn_image_0000002815577940.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EBFC330FBCD9B876244DB949783239044B9D861A5993487EEEE2E4A831274D0)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/m4JmoqOuR3m-6GMJ0x2c_w/zh-cn_image_0000002843857683.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=047D933FE736E4816D129D31BB1E14971FFAF1AD35355E62C88799E60F1372CF)|
|theme.colors.iconEmphasize|高亮图标|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/VWCj0gzQScyVDtzD0o8Htg/zh-cn_image_0000002843777693.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE90F9511C043313CF9F1F30A211B9736205D347D088B841A9B17FE26D8275C1)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/hncqk-30QG2SZTq49uTgXg/zh-cn_image_0000002815737904.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C632FA01FD0BB9C0A38232932957C82344CF21C397F1DEB932320CDA847013)|
|theme.colors.iconSubEmphasize|高亮辅助图标|#660a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/-SyXg-trROOhSmiMcaOesw/zh-cn_image_0000002815577942.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B89F8DF63E4015AB950370E0FDAA8B59E68A711AC22FF3A4742254FDFDBF603)|#66317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/RaZ8Ej1GTyeUo7PkU1CtZQ/zh-cn_image_0000002843857685.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=8403B7F3A27B000A673543416D93356E517A73AB316BF14DAE3C48655D3645B6)|
|theme.colors.iconOnPrimary|一级图标反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/IWv8hbGlRYiVkrT4tNs6Lg/zh-cn_image_0000002843777701.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A27CFD9D8515CB36B44871123AB925EE659C8564DA98D857C707560597B667A)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/dZn1T9cnSBGFmKI50642qA/zh-cn_image_0000002815737912.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EBF8F6704840A776C865D0FDED42272360E26169A9C9ADD607048104405833A)|
|theme.colors.iconOnSecondary|二级图标反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/tJDllPNJSRC5cuy0PF5uZA/zh-cn_image_0000002843857681.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8EDD8C9AF71B137C667CE11526DBEBD87648DC0A5FD4726C86EBA368C9A3ABA)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/UqOiVKRRQ7mFCSSIqX8KhA/zh-cn_image_0000002815577938.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F896AAE554F38738C1DC1E643A4FFE64844E3ED3E41880E74D40EC1F536F50A)|
|theme.colors.iconOnTertiary|三级图标反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/OEpX2e7eS_ebTxf4kg-l-A/zh-cn_image_0000002815737910.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EC9E7AA43B21F2E0F55B03E0D4FD3DD37FD55ADDA3DD41B5D8E27CD55018C6E)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/w06jlKMVSG-1iJkzVgfjcw/zh-cn_image_0000002843777699.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F95A4657B1AE1AAFF86427DA710D3800932CDF9C9B182BC43506D90DD2C0704E)|
|theme.colors.iconOnFourth|四级图标反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/-haxy4c-QPK2rX6g5x6nLQ/zh-cn_image_0000002843857683.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACDE00CDB63B88716FAEC521A67385287F7E7A51AF262E316837C54C4C297263)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/J9oQZaCHSIespiXt9uQpVw/zh-cn_image_0000002815577940.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2F7A9BDCFD1C54266E8CA8038A04FF80424819DA023DF1C3DCE7E39FF18D1CF)|
|theme.colors.backgroundPrimary|一级背景（实色/不透明色）|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/gLm_ORMJQP2elwHFItCAbw/zh-cn_image_0000002843777701.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2775D2509D5FB6568AF761DD55044C15CAD4353AAE202D1BF6A7010E9E75BC4)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/QhxgyMWjRY6MIG2GotUMZA/zh-cn_image_0000002843777703.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6CC609C6EA7FA524F9EF4CD483E3091C38A7AD98DBCE69424E26E59C381A065)|
|theme.colors.backgroundSecondary|二级背景（实色/不透明色）|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/xMGzU3v4SLinatl4RCMP8A/zh-cn_image_0000002815737914.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7204AD18E8EE583BEB6A43F3C20FD42DDEB97F614B724BA911D933624BDC8F1)|#ff191a1c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/2nPaj8IjRS6ZDNJkPCC3bA/zh-cn_image_0000002815577944.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=23A83AAF7BFFE353D85C98F5D047BB797AC1B2866BF189E9ECD39D45C9A5971D)|
|theme.colors.backgroundTertiary|三级背景（实色/不透明色）|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/-t7Hp0HOT5SVopcjr7l3Gw/zh-cn_image_0000002843857687.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F9F8085F6CBD115C85577257F28FF65C286FE21AC7730620161C46DBA397495)|#ff202224|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/fbTrR125Ri6TdAy9E04aag/zh-cn_image_0000002843777705.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9C294FE0966EA0ABC1354A25DBA6C2DBD0664189C5A3B0C4276314B695FC60D)|
|theme.colors.backgroundFourth|四级背景（实色/不透明色）|#ffd1d1d6|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/66GDzE0XQTKQLPvcBIHQZg/zh-cn_image_0000002815737916.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=D340B53CEFB212298E0A9A8BADFA99BF7157DEFD9B1132B5C9C034B46072E89A)|#ff2e3033|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/UVdU6-LMQEKiDhHXHp4mqA/zh-cn_image_0000002815577946.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=95944F2D242566545907893FA28E22CE3D1EBFD3A099D274C07FF33C318B2BA7)|
|theme.colors.backgroundEmphasize|高亮背景（实色/不透明色）|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/6C0YtDpJSA6-vKQsbh79Nw/zh-cn_image_0000002843777693.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E344C3B86A9479BCCB8FF9E222746F1382DFD258EAF59D29EB03C6A461A5CAA)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/jeJbS3ngS-agIDjdLlif0g/zh-cn_image_0000002815737904.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=09F00F15834FB9EBFEA77C16CFDDF369D7DBF3AEFCA0962B91AD60AC3407B968)|
|theme.colors.compForegroundPrimary|前背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/JY2axReQQfaIiuSdR1yj6g/zh-cn_image_0000002815737912.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBFE0AA42D70691EE120AD9CB0361E329C4E7279CDBA8C0AFB53A73F258921B7)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/MyDMXBfuQm2luxUJaL2nzQ/zh-cn_image_0000002843777703.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=A15575EEA8114C4F2C9A794ACCB6550B267149126C198D24F265099B6B2E255D)|
|theme.colors.compBackgroundPrimary|白色背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/M087djWAQdeqWF3q27Kb7Q/zh-cn_image_0000002843777701.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=737DF95221948092ADD061AB70EB7F85224F7427B9CA5E9C5D146150A505AD6A)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/NSG--yIuTiiu6SEO4M63nw/zh-cn_image_0000002843777701.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=895C221FBD1935239BE8F0DD7D915DDF3081348DC3CA1A5F4A17F4F66A1FBD60)|
|theme.colors.compBackgroundPrimaryTran|白色透明背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/Xhj2u_CSSKa7BpQAUM6ivQ/zh-cn_image_0000002843777701.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F50872B802D68CFB16895DFE3A74643B8B316E7011B9DCA61C20D984C73FD02)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/PHLla-dZTgCW2_brsMkwtA/zh-cn_image_0000002843857683.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=71EDCA7AF3A8135D32AE2AD6B8F18AB1C3F429EB67489645D8DBEEA1748C3112)|
|theme.colors.compBackgroundPrimaryContrary|常亮背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/espmNJrgQxGcbApvVbc6WA/zh-cn_image_0000002843777701.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E7F5EBB04D7E6AD7FC0150427169791934F63AC95167E9D370C536D761331ED)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/br3YHax_RGu6-foCOsE7cg/zh-cn_image_0000002843777703.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9A0AEAE5694F4B0E57C584F0BBE053312A9679B25920372584EFADF888AC24A)|
|theme.colors.compBackgroundGray|灰色背景|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/j0UJrHKMRReaQIgF2MuPbQ/zh-cn_image_0000002815737914.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC4B663DA9F23D62B22692EFEFC3041CAFCAA3C5B3F99976979054CA8E95F091)|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/DqTBXI7QQSKofX-d3Nv9pw/zh-cn_image_0000002843857687.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E26B9668783289CF1EC8FDE09BE60CAA67E74967069663DFCE55796D0D3D4D5)|
|theme.colors.compBackgroundSecondary|二级背景|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/zuyt9vOjS3inoLjNDZ4XSg/zh-cn_image_0000002843857689.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B4367849FF3B6E73B09A31ED8EDD446A5BD8C0FB3493B3EBA2F46C7917E2C41)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/1LXKtYriR4yLwNnHzqgc2Q/zh-cn_image_0000002843777707.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1E0E2316A4237B5DDAEAFB3B751A24DF078B2D3118D708269DC278BB3FC1D1B)|
|theme.colors.compBackgroundTertiary|三级背景|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/1yGzL36AR0CMSqRnpAtUVw/zh-cn_image_0000002815737918.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC485C5A1CA4FC736B662E5BDF4DD8A6E86B8859A30443F7D094835DBC1CBFE1)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/NBftriokSn-AggICNHuRjg/zh-cn_image_0000002815577948.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A68D1503FE309CF5248FBC161B969218BBF337B8AC1B177142EFFDA1A4E2B68)|
|theme.colors.compBackgroundEmphasize|高亮背景|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/uNBdYf31RNCRil3qDvh7dQ/zh-cn_image_0000002843777693.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8481DA978437215CDC2A964C683D49CFE4251DA9E0847FA37E7D975B45B8E37)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/b8zbHimgS7ODVtMax_h1rA/zh-cn_image_0000002815737904.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=3116FEC59120CAE4565273FF28978C0ED646EFDA869DCA648704DF7D14BA1FAE)|
|theme.colors.compBackgroundNeutral|黑色中性高亮背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/YB-_ie_pQJqRyRekriNybA/zh-cn_image_0000002815737912.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8A2CE8437E831C33172170C0849E8F610C9C75E490ACC7BC7277125F0C1E71C)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/8b1domJ0Q3uPttYjTDQyVA/zh-cn_image_0000002843777701.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCE9FEB5382F0576B16E4ABCD18920BA7904880B79D007FA7E5EBDF28442B8D3)|
|theme.colors.compEmphasizeSecondary|20%高亮背景|#330a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/aCJzUqZcSGW2W9xkxkAiWg/zh-cn_image_0000002843857691.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFF472A12C4FB1391CF14E12684035B761F09E24BDE0B30953D2461A0CBB7D06)|#33317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/lknAZxXRR0qk0oOcDsyz0Q/zh-cn_image_0000002843777709.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F91A0C88A16A8512254B139E0B6F9743386AD993AB891235FD6692EB9724CE87)|
|theme.colors.compEmphasizeTertiary|10%高亮背景|#190a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/W3dvvR-jQla41SBJeuiP1Q/zh-cn_image_0000002815737920.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=07ACF0BC3482A980298BDA7D401FF8CA71668665BAB8FC5FC19E255C00BE79AE)|#19317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/CXIqXgDKQVmMqaAYyK5L1Q/zh-cn_image_0000002815577950.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=C39AA3D76560A048D9DEFE1B54D8F526D074FCB8E4D8B14409C71DA680F08D06)|
|theme.colors.compDivider|分割线颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/0uEW9qvKS4KeVDKWJYP8cA/zh-cn_image_0000002815577940.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=26991C1E239A55874047A1ED8EBC815E22A1375014A9CDC99C1969860130DB27)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/QbZMe5DCS-y5p79lCI7b2Q/zh-cn_image_0000002843857683.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA8495CD8B7F8F641BB68237D64B7BA9440A6FEE4D718B9327397DD2C63011E5)|
|theme.colors.compCommonContrary|通用反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/K2P9wqebRaib6PaAxGrwLQ/zh-cn_image_0000002843777701.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=1292F6C6206D486B8431C5B0AF4BFD2FBB651AAEBD65A3693FA74C414CFF06E8)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/UmK_eA0yQLGQDsFrYM0nVw/zh-cn_image_0000002815737912.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A37F4A9F526264A70BFFB2C8C74394F0D6185208F621B42D8328F7ECBCDD7A)|
|theme.colors.compBackgroundFocus|获焦态背景色|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/7bhhI2q2Que7LNKF98-vXw/zh-cn_image_0000002815737914.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E6854E2DC10A6D34287975B1C02AED50611788EE55FFE87526A21DED2F2A284)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/OwKUKi3uTtiolUx6g9q1rQ/zh-cn_image_0000002815737912.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ABFEC85BD857C65103A58B9F68C209B9918F7FCC7B29D63E734C28DC6114FB6)|
|theme.colors.compFocusedPrimary|获焦态一级反色|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/MDTBnZZiS3a_DSbUJqVffw/zh-cn_image_0000002843777697.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E3D7E0E13DDBD1A3A351110B7535721ED6961EADF88D82899F357917782BEF5)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/gvu-cW4DQ2O2xu2edn3VDg/zh-cn_image_0000002815737908.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C064A9CFC4E7CB2540EDC275DAD871FCBC3F97A8341BFE8A88FC0005B55F3C5)|
|theme.colors.compFocusedSecondary|获焦态二级反色|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/M38m3SqtSVil89fpaGf4Vg/zh-cn_image_0000002815577938.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=1231875F602B580017DF64912FCBB48AD6E9008C8CB4AE2C7EC10330CA8F4584)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/BTC1g4QzThGEai0m7xSHJA/zh-cn_image_0000002843857681.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DEB47249BF9C266415283FE14A2910BB24BFB967C583A6178CF546A68F897BF)|
|theme.colors.compFocusedTertiary|获焦态三级反色|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/2xcudZeQQs2lVbZqGEQ_8Q/zh-cn_image_0000002843777699.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=4417077E9E9CB286E5AAB41D72A064D389D3C337ED3828A0EA91904CBC07206F)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/7FHV76GLQQ2h00nqdQAX8g/zh-cn_image_0000002815737910.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E09CC58FA699A21F2C401B4D2A6BAF7550FC4FDDDC87CF9BE3F2BD56DA69D81D)|
|theme.colors.interactiveHover|通用悬停交互式颜色|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/DXhWFCKqRTqLc_1Mne-IxA/zh-cn_image_0000002815737918.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD8F913AA8531F0740EEBD6933FA7E95224982F518FC5AFC83D6E081BD8C7FE4)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/5l5-VMfqRwmtP76lfLKbKQ/zh-cn_image_0000002815577948.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E95BFDDA85EAA112C0BC826DD5E1CF52D0900F904225702D542FE8753C3CF71)|
|theme.colors.interactivePressed|通用按压交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/HjEavK_WQXOlEhGafHuP1w/zh-cn_image_0000002843857689.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=84CA60D9A4AFEF15A00ABA9CDF164CBEF1DBFB07810767909D53B3F30F902B0B)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/FlMenyTOSZeWldi-mVBYMw/zh-cn_image_0000002843777707.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AC0BF913C3495F09C772F65CD8FC94999B416554A184E094378842F2A4DDCA8)|
|theme.colors.interactiveFocus|通用获焦交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/iPt-LREqQOWuQU3GHGygDA/zh-cn_image_0000002843777693.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=756FEDD430C4993BC1AE946C8A8C6C5676FA8372B1CBFF49EE124F7E1621C4E8)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/88kdEMkCRsu0-2QHEg4Trg/zh-cn_image_0000002815737904.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E951C6869721A05BA75901C994C81D902E098981A6140FA9C2DA88391CC226F)|
|theme.colors.interactiveActive|通用激活交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/9BbZlL7zTtyT-6SQ9yXXWA/zh-cn_image_0000002843777693.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=81CBF8E0AC3E902A9BD51E922FEE245C6FA2126B84CBFADA1CDBF7642EBD4690)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/a1h21QUmTVqmwvkb79KBYg/zh-cn_image_0000002815737904.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=879FF82E46F45CEBEFB321E3C93D6DBCB502E8147A9B0F055C5D1F5A0BC21B9F)|
|theme.colors.interactiveSelect|通用选择交互式颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/ceXDpkyuS0iWu7Y9cgsFeQ/zh-cn_image_0000002815577940.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=029AFD66AF350A18BC2E693B80BDD2C140300ED2B57B55AAFB2AC077FC14B118)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/BAOdd3vaQheCicb5eVv3rg/zh-cn_image_0000002843857683.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF7E5B035CC0E62AE332A5167B45CAD05137937FADD8B85CA0F995E7394FD066)|
|theme.colors.interactiveClick|通用点击交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/WVxuAs54R4-l-cj2BL4Fww/zh-cn_image_0000002843857689.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=68F214E8770E4833D4F8648AC073EDE12C60CDDCDB7425BFB269266541CC6781)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/24nyLeL4QnCRGMlGzaY-Ww/zh-cn_image_0000002843777707.png?HW-CC-KV=V1&HW-CC-Date=20261225T101712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2FB624415BF703D5B044F7154CE672FB41E2173FF65575F2A5A1CF9EF503392)|

各个token色值可影响的组件可参考[Colors](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#colors)接口说明。

