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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/wcuNBM_fQQOSOvJk7gRzgw/zh-cn_image_0000002834465011.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF436BEDDAB0A27AA05E217614894D4FAC43B679ACFD82A4CA39880F58554B3C)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Yc3NxfaXSNi780cXLQ7TOw/zh-cn_image_0000002806145262.gif?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=688DC884AA670B2850C23F83BAC91D1B8B275F1822EA9E47D45EA4EAB7E50E4C)

## 设置应用页面局部深浅色

通过[WithTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-with-theme)可以设置三种颜色模式，跟随系统模式，浅色模式和深色模式。

在WithTheme的作用范围内，组件的样式资源值会根据指定的模式，读取对应的深浅色模式系统和应用资源值。这意味着，在WithTheme作用范围内，组件的配色会根据所指定的深浅模式进行调整。

如下面的示例所示，通过WithTheme({ colorMode: ThemeColorMode.DARK })，可以将作用范围内的组件设置为深色模式。

设置局部深浅色时，需要添加dark.json资源文件，深浅色模式才会生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/5bjNYtTHT52hFpVE29OT1g/zh-cn_image_0000002834385019.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=2398FA94CAAAE24542B94888980694D10093555F0AC45A55B3277EAD41161695)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/OaORujHlRqGwlL-ExsOFNQ/zh-cn_image_0000002805985326.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=75710C37371142D25FAAFF91001DF2E731833CEC4F6772787465FCF38F6C1A5C)

## 系统缺省token色值

|Token|场景类别|Light|说明|Dark|说明|
|:-----------------------------------------|:------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|theme.colors.brand|品牌色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/EssmFCslSL-utynP6SmTYg/zh-cn_image_0000002834465013.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1EF65438DA5D08DFC3AA21407F4001BFFAEC2EA9B2912BD0AE61FA4B8996BF1)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/gP5i7iPgRjuXGR-HT1rUNA/zh-cn_image_0000002806145264.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C15ADAFBB9591E9FDBEEC35FF8F44F5ABFAEE421C3BC8D69293E7858F79FCBE)|
|theme.colors.warning|一级警示色|#ffe84026|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/L2P1l5KXQHy46kMNsLPn6Q/zh-cn_image_0000002834385021.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1539754EE8C9059CE6593068CC8D5C1CDF91553AF9CB1B1793EAA90D75D876A)|#ffd94838|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/py_9PuGWTL6zj303cVmCHw/zh-cn_image_0000002805985328.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=03DBAF5385C8E38E4E4A7FFDE1ADDA56DFB80F6A1E71C932289D38E88E3C6044)|
|theme.colors.alert|二级警示色|#ffed6f21|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/iEgJb3kpQeu60RWlwEHQng/zh-cn_image_0000002834465015.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CDC23069CABF3C3CE219ECE209A0BAB653CE730D7D3940A4E768171730571B6)|#ffdb6b42|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/sf0n5hrmRImGKoYBs4XxSg/zh-cn_image_0000002806145266.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=7470F8B25D77C910785BD83FD1F0D579DB6169EFB37ED95060E43A9F1160F934)|
|theme.colors.confirm|确认色|#ff64bb5c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/WioapZMJRpqt8-skso9VgQ/zh-cn_image_0000002834385023.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=5664D55F5F92172BDFCE4ABC1F9C2C3AC166918E0C34C900C66CD749952CC19C)|#ff5be854|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/Zk_WAuawRMCcEEgemRmDSw/zh-cn_image_0000002805985330.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECB48C09595F37F5C041624F0AB55A8391E729720F07C93A914843A465B74B2B)|
|theme.colors.fontPrimary|一级文本|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/9uHWrY49SmaKvjxqhrcg5g/zh-cn_image_0000002834465017.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD63262A82CFC60DE37AE150F5E407C6D1FA97ED6E6249F573FF345BC49BC796)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/-U2P-eAqQli0bq2nIrOTTw/zh-cn_image_0000002806145268.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DAFE61DB85789BDA73FA1C79DB0C53CF2A24F17B055F4F4095F18262FDF27A8)|
|theme.colors.fontSecondary|二级文本|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/a9vi26aOSn2UbL_l-cvBUg/zh-cn_image_0000002834385025.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E763BB6DE99F23C01296C78550F7264F8D98B3BCB013C3CF5F0BE57A6380444)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/DEzHZCUuSkiWQMxUMNi2Fg/zh-cn_image_0000002805985332.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFD933F0FE0319AD8FF4CBFF45ED6112BFB43C21F45951FF1B2E942AFA6A9A17)|
|theme.colors.fontTertiary|三级文本|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/khYuD-8STpSR6WbU1mFYrA/zh-cn_image_0000002834465019.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=080E8FEFC2CBC12299C80217764822C02F0C4ABED00CB26F4FB0FFAE4B5BD7EA)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/-szyxNn3QMSvgiwYREQBFA/zh-cn_image_0000002806145270.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1CB7BB8546558D996EAE0B849ACBF21ACE6BDC0D52499F51DB7ADC821141D00)|
|theme.colors.fontFourth|四级文本|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/5pWsa346SzG1XdUMS4HHgQ/zh-cn_image_0000002834385027.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0E297042D50CCACB6D326FF04F01C4E2788F52C26BEBC4538808E5F659B0954)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/duZpYyD4R1eXV7zJdb4VlA/zh-cn_image_0000002805985334.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE4D1FE860B5621EBBE6E6D08FB39DC20329F16A4CE26D263D420B4BB75AFCA0)|
|theme.colors.fontEmphasize|高亮文本|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/YYx2kWumSjq1-r2vlTnVXQ/zh-cn_image_0000002834465013.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD3F63C794DFEE0AFEA0FA7092A0FD5FD225D16395E69DD960F5E1FAA1B7E546)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/MI35CfkBQCKCe5uU3-8ohA/zh-cn_image_0000002806145264.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=F36F65C526F81403F15F1136E87E28DCF17BA23BD1D68C9E6632C9A4E1A670C1)|
|theme.colors.fontOnPrimary|一级文本反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/R0KvcbcoQCie4-ltMkf1hA/zh-cn_image_0000002834465021.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DB5C4DE0DB548F4685670440478B4739803D87D05CA467E5656A4503EB46309)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/VkTRCNb8RsyF2yqMWmpgqQ/zh-cn_image_0000002806145272.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2100E4924A016C94EA3ED95250B7EA42E251F4348FAE00337217A4193646A84)|
|theme.colors.fontOnSecondary|二级文本反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/gcOdzbHTRbGQCZesisrLnw/zh-cn_image_0000002805985332.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE4947737296886448ECA0A22FD750C90BB3FDA3E70E9488C5A0CF7C764CA1E7)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/pzaulfZQSmS_MDXqfinBrg/zh-cn_image_0000002834385025.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=88A0E8010F5E08AD426858B71726F0DCC69A6E5CC8FD379AD48B87EA3D205BEF)|
|theme.colors.fontOnTertiary|三级文本反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/7oJfUQd3QTqy3YdyHHn1sA/zh-cn_image_0000002806145270.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6623E4DA570BBCEC4F6C9916896696D6C885D9843740A043188618A78B560BC)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/8i983CEkSTyFICmJ6dktlQ/zh-cn_image_0000002834465019.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1E768AA7EA04756D87B0B10A20BD536068152CE665B1C546D11A64E2A07204C)|
|theme.colors.fontOnFourth|四级文本反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/UXvSTN43Qmug1BBUIB_QSg/zh-cn_image_0000002805985334.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1C3FA5BF03ECBF515330939F5061F861DF7801642DBC778129D320642FBD5E9)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/2Yq8qtWiRR6cuDR76Y_r-g/zh-cn_image_0000002834385027.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=83C0F30133071044745D83B024ED6916642F75CAF2F00F3318E21A61137877AE)|
|theme.colors.iconPrimary|一级图标|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/pxxmCigSRZaqKuhyrCg98g/zh-cn_image_0000002834465017.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=D19DA647A7ADA66DC69479AD5C21900AA5323FA24B115E96C84E98A7E2F858E2)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/zO6kODyARduepLUN9wZBew/zh-cn_image_0000002806145268.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A0400BB1D71BAA3E7A992890ED9255BA9D0C05B642E96225FFB8343892822ED)|
|theme.colors.iconSecondary|二级图标|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/hCV2FN7_R5icTZPpkqRrZA/zh-cn_image_0000002834385025.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=D204F988474C4830936312FA74749C26DF611A6EE409985931DC3614A212B191)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/S86K_JObTeKf9fZFnx7glg/zh-cn_image_0000002805985332.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC911A7137928071A1265512334A1AF748EF19111E3C7A1A817694567658FFB7)|
|theme.colors.iconTertiary|三级图标|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/CPJj9gY-TU-9xBLBWvvYEw/zh-cn_image_0000002834465019.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=F640FBBB31DD2FE29A45E554FCC5F733F1C1382A24095FA0C3FA5E9C0CF1832B)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/1WN7EIa5ScO0BmD1i6_Sbw/zh-cn_image_0000002806145270.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=A56CD920C929D0238A5EDEA51C67F88AE570E36970746628504148AC5EDF348A)|
|theme.colors.iconFourth|四级图标|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/2J_PkKboRVaJAxKFpOi_Bg/zh-cn_image_0000002834385027.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=4012F44D77091E76DCA9F0FB5D4A1022C64D13F3474D1C6FD18E60D86CF978AF)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/ZK_15lbyTYSFVVzTHE2Yzw/zh-cn_image_0000002805985334.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB932E127D2A65E8CB81BFD290BCC10588E50C70362914FB692DEECCF489113A)|
|theme.colors.iconEmphasize|高亮图标|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/ljYktefBSgKbvJBHs8SgBA/zh-cn_image_0000002834465013.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9087CDE939F1ECCE09096BD34BC02DF5461A2129B36C63D7576CBD4D7F04018)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/hY41pYxVTX2yeKkG47HDMw/zh-cn_image_0000002806145264.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=730B9F4F5750E870C1639E1BCA43B6DF484900101A8DF41FB484C9065D80736B)|
|theme.colors.iconSubEmphasize|高亮辅助图标|#660a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/_Tyfw2vmRMe3ujuiPyV-Fw/zh-cn_image_0000002834385029.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC0D15A322586863B337D5EEA805C8D47B2351C37948F97AD399E6BF9458CF22)|#66317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/0Si2W-JjQv2JybmLpnfuNQ/zh-cn_image_0000002805985336.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5EC2343A068E1AE19637D5B633FC0BDF72DBFC2B480332D7F07A74C92018471)|
|theme.colors.iconOnPrimary|一级图标反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/otNCwKNaSt-LZUKs3jLgsA/zh-cn_image_0000002834465021.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD065189725A66861F5C316DBDB05EA91CDE959DEB85D62AEE8C773F226EA9B8)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/gnPWM8ozQmOZ5BQv0pipSA/zh-cn_image_0000002806145272.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=1638DCA786BF27A591C4D74CF8A1CCD0A605144386A6260BF13E121019539B56)|
|theme.colors.iconOnSecondary|二级图标反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/Lhdgp7ppT96UJZJ_TDjqrw/zh-cn_image_0000002805985332.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=E60D26240717316FDFF5B37B8B53B813165D6E5CCA36469F11FFFF1DDE011DF6)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/1XvRpQthSIOuBI3sN7l_tw/zh-cn_image_0000002834385025.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDD1F3FAE0D575FD9857AFD8EFAAC16EC13A40F839259A2E47409C138C05E48B)|
|theme.colors.iconOnTertiary|三级图标反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/G78cld0BQ7apO42bOvwtfg/zh-cn_image_0000002806145270.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=173CC1E78C2F07ACCAB21EB217F12E6DC36D795EB7EEF7ABC1D851378B18B318)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/KPkYPIsoTm2bXx-29pmUcQ/zh-cn_image_0000002834465019.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=3885CD4A447AAA2C4F56B043205850C1E5FBEC5FFB0A5ECF41E85333276E4C1E)|
|theme.colors.iconOnFourth|四级图标反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/maFs84L4TM6yLuAou50NHQ/zh-cn_image_0000002805985334.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=C556EA4CD8B4271E75B2F97C362BD946135AED32D7973E86C9F633ACA16A6662)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/ozusd71bSESoj9ElEBXfgQ/zh-cn_image_0000002834385027.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECE88EA85CAA6C91AFB03B6C9A7A20E1468C7EB369004F98A6B3ABB6FD8A4145)|
|theme.colors.backgroundPrimary|一级背景（实色/不透明色）|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/gXrD7KjZSDWLjI8yr_oeBw/zh-cn_image_0000002834465021.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=1213D674B1F79612AD922B2A371B43E436FAE3D76A5EC9811A3D45CF9932D3F0)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/p3xUuCO8QAW18vHrYE1kWw/zh-cn_image_0000002834465023.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=983668327E911762451218155E7F21244B9E5A71120E52F57B0CFFE9D212FC6E)|
|theme.colors.backgroundSecondary|二级背景（实色/不透明色）|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/pTrfKkbdR4e-DPDVi1fIWg/zh-cn_image_0000002806145274.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=98E0F31A1C5719BA1B720BA8DB88A0AD06A1DAABF0CD5DC495347FB99BAE0542)|#ff191a1c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/KjGx4wpyROimsKkweyWdWQ/zh-cn_image_0000002834385031.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=4734452C6C08B32D33D8455595671650224DD3AD6660F8402DD8520AAC1A5A55)|
|theme.colors.backgroundTertiary|三级背景（实色/不透明色）|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/oevDfUyWShGVuL2SwpK-kQ/zh-cn_image_0000002805985338.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=28FA914F01462D091BF0589026F602F37469C9AA8BCE169516230F6532866EDC)|#ff202224|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/ewIYW0tKSKOxHzWb9oQfdQ/zh-cn_image_0000002834465025.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=961D964F29E64852C4A93C6EA0E337141AE6CD98B258932C11619B451BC8CF5B)|
|theme.colors.backgroundFourth|四级背景（实色/不透明色）|#ffd1d1d6|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/gNufxK9jRiKtsK5dEXunCQ/zh-cn_image_0000002806145276.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=B834C5CF37194F7476A317FA195DC909255DABE22CE35D2EB28B3E51605578FE)|#ff2e3033|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/hA3SQWfbRGCT314MkDVW9A/zh-cn_image_0000002834385033.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFA264715CDE6132809527166967B17C3FF186207534DE6EEF0E218E615768C7)|
|theme.colors.backgroundEmphasize|高亮背景（实色/不透明色）|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/uRIHZg72SOiflLw5SyLDGw/zh-cn_image_0000002834465013.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6C23AE6D06C43AF3571103FB5145437A5BFE9F01954F438AF339F4CBB42151F)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/tk-30JIdTqKc7ob4XMTlig/zh-cn_image_0000002806145264.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1A4AD2E89042E32289146E63D030D7143AF08FF22AB5EFCC5C7C346B1531A36)|
|theme.colors.compForegroundPrimary|前背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/75qDPdH6R5eozegH5L8phQ/zh-cn_image_0000002806145272.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21EA09A28B4EF89512E7E56AF3E3CBE05421EFECEBA2200FDC96B47099103FD)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/kCNk718KSGusCH9Oa7MbWQ/zh-cn_image_0000002834465023.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0EB7DF81CC932B212012B149E84FE933FC4340CE3A020D3F7C6B2D08649791A)|
|theme.colors.compBackgroundPrimary|白色背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/EQWXmFRbT9qQ7LRi-VVRtw/zh-cn_image_0000002834465021.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DEBDCD8F3C0074C8168B26409FB934234DC7DFB6E18F768C71EE0810255755B)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/sA7KoCMxQyePVx7gx60vOg/zh-cn_image_0000002834465021.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=62177A132EE445F02BDE9387399DBB0953E1E841FD724D8486C7E5B9F37EC6A5)|
|theme.colors.compBackgroundPrimaryTran|白色透明背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/EmkkP6hrQv-EtqPy8pQDZA/zh-cn_image_0000002834465021.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=28404A087E468D595EAE420490517ED7A1F7102E58F9C9442F69C88834954751)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/VLC3C2tLSeSVLiFKDTg2xg/zh-cn_image_0000002805985334.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=360EA54DCB030D7848A047740085C9A9C8234ED3EE2A899FC44212491E6833A1)|
|theme.colors.compBackgroundPrimaryContrary|常亮背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/oRe9ElhjRfSZr9QsWiBz_A/zh-cn_image_0000002834465021.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E8E8261CAF3F9D29E19D46749874AF844DD3D65C5A79B0CF21F35174DEC18DF)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/lPon80U0SHKaEymwxPFq1Q/zh-cn_image_0000002834465023.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AF9EC3AB44AEC9DF6D8398E6DE0749D2F7790AEAE9EFC0238BBE759426D2147)|
|theme.colors.compBackgroundGray|灰色背景|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/WQSbuWfBRPGgVsQPZ9ARUQ/zh-cn_image_0000002806145274.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B7EDABA1BFA35CF540CD862C41A9D38AD5A9A44F0A216B06F902F464A4A96F9)|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/ynAjEkkzTySmTmkS8poNMg/zh-cn_image_0000002805985338.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=29320BBE5EB3A3CC583E8FCC0E8F0379DDF65A1D7C44F113337528D896548F25)|
|theme.colors.compBackgroundSecondary|二级背景|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/0gui8bx5TCmHHzQpbus4Mg/zh-cn_image_0000002805985340.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1A761CAB97D92ABFFBC7F9EE222223C799E9824C6A201E2BFCDD19FC28F669D)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/6GtrVpgwQiWqQbEhO1Mgzg/zh-cn_image_0000002834465027.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=0923E2FEC0556039C87340527E8DB34BDA806DD74BAD99C8F89581E13EE9A420)|
|theme.colors.compBackgroundTertiary|三级背景|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/BFWbQ8A-S56NVxm2sbngow/zh-cn_image_0000002806145278.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=E89DCECA4C179F4048CEE89BE5603560F89C8C4F85D7D036613A39D598204909)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/5LV2pixDR_-XVnHEYImrHg/zh-cn_image_0000002834385035.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0C069C622A649F7427E60498825C933B3722DDE09917803BEDE23770123CC14)|
|theme.colors.compBackgroundEmphasize|高亮背景|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/2O6-dhJXQUiOI609P6_E7w/zh-cn_image_0000002834465013.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C65F4AD25CF737D5DC68314E2781383F1AF5C7CC8D3583D27FFF1371DCA124D)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/8-GZscK5T_WV-OnyQWUuhQ/zh-cn_image_0000002806145264.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DFAC2252CFCF99722B2A470FA72A130F863A71B4096046F0D6FB423058746D2)|
|theme.colors.compBackgroundNeutral|黑色中性高亮背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/vp9IaQ6-RLmqypcSV5v22A/zh-cn_image_0000002806145272.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=96C286EB50B88C019D7A47655C5BA14DC5B190C47D5DFBCEAEDEDDFF32BC85F4)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/xpubdrQySOuH_e1gaj4i5A/zh-cn_image_0000002834465021.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=23BB0C1D3CE0B8286906163128853C6FBCC38377FA868979F885525E57B03FF7)|
|theme.colors.compEmphasizeSecondary|20%高亮背景|#330a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/Kw81OngZRS6o8vqqmI1x9g/zh-cn_image_0000002805985342.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F5BD512C0759E531ED32CF11444366615C550488BC3BBAC9999E0609078A8CB)|#33317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/wUuS-1HhSe2b1w2lkrJrwQ/zh-cn_image_0000002834465029.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=E56EF46EFDB56B59A366D20BAA43FCB2A77780A22D61E2E78AB1C520D804845A)|
|theme.colors.compEmphasizeTertiary|10%高亮背景|#190a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/cQv9Zf6kS_qyIIxSxn1CTQ/zh-cn_image_0000002806145280.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E01384D626EEF15303EC47C05BC8076B92F2DE0DB1EDE28D6EA777A564763AB)|#19317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/JQIfUUp7Sl2NZ__-VOKbqg/zh-cn_image_0000002834385037.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A2F2694DB6144DF5427991D7F6E5EA5A7EBAC8166E925B381245569D958D572)|
|theme.colors.compDivider|分割线颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/IIHcp3XpTwCeojRdtWUAzA/zh-cn_image_0000002834385027.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=654CE6ABC8813558702FA329712BE4025AD08186200FC9095A3EC1C5CD05B16F)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/XuioBwOlQwa_y7-6lTP2uA/zh-cn_image_0000002805985334.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CD05378A890B3DB093CD4DE6715C141835BA9ADC7C3D9A0CE5E8D9C8F6C8389)|
|theme.colors.compCommonContrary|通用反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/c3YJgch_RG2EE3uTS5ImEw/zh-cn_image_0000002834465021.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF1D1E2C114FCEAC3E198637DD1348AFF3DC7CF2F2A4A77420DC3B6E3739C461)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/xLKoe7jnSdyJQHuofk4obw/zh-cn_image_0000002806145272.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=3599314A441369BE1953BB98D6D8F2C491554A26AD0DE66604953765B8A3621C)|
|theme.colors.compBackgroundFocus|获焦态背景色|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/9cnNMH8jQqixPcDg7PM1mw/zh-cn_image_0000002806145274.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=98AA408177D48CAF042A3C15FA2F25A8672DA1E36B5F44A34BEE66DC724C811E)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/REG1LBHbR4Sjc15gAB6R3Q/zh-cn_image_0000002806145272.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=24DAD75E0D21ED75810B25529BECC657792B2253D04203E7F8062A04B2EB0680)|
|theme.colors.compFocusedPrimary|获焦态一级反色|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/a21pjEPmRJ-tinMAmRiYMQ/zh-cn_image_0000002834465017.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B5752329727BC317B8F2862DD02B246E943FBA91992E56AAA5AC62FD892068E)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/lE-Gg5_aT8iv8tt5k2A-xA/zh-cn_image_0000002806145268.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=B11FF3639D7673C575AF8F20D87CFD43751016E52CFA74AA64B5EC86F3D437B6)|
|theme.colors.compFocusedSecondary|获焦态二级反色|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/yfWBjL3PQZuRmbhwqz5XQQ/zh-cn_image_0000002834385025.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=B01BBFEE6698F96F9B002FF6D7662E9450E87AFF18B9D7F2B0F66B037B6805B7)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/uqSs18a1TL6o94msl2-R3A/zh-cn_image_0000002805985332.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=1777D411A47DEA182524ECD1EC39B3EACA6C61F1A55DAAEF57C19E1BC414B490)|
|theme.colors.compFocusedTertiary|获焦态三级反色|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/lwP_TZ43QPuX7T8fbPT_mQ/zh-cn_image_0000002834465019.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=986BEBE8011477A5C827ED05D99A37BE3A1FB05A10E4821972C0CE8748AE8C3E)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/kVmFi_BXR6-bUtkfa-hTow/zh-cn_image_0000002806145270.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3F0BED64EEE5BBDD62A74043DF11CBBFA4601FDA7241857975B4FCB8238F425)|
|theme.colors.interactiveHover|通用悬停交互式颜色|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/ucfGbj6UQMWYDzqTCrkjbw/zh-cn_image_0000002806145278.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=B05EAA9B0D0FB292B564169CF0D6E0BDADB230EF443AD7A24380BC2A18BF15E8)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/7JYux_zjRbOdYqryKn_Uwg/zh-cn_image_0000002834385035.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=36ABBD47F9AA96AFA45E6D78F0F834FAAA637012A2E1FC7308AF5A7252793BDC)|
|theme.colors.interactivePressed|通用按压交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/sle7aL_jSp69lwzPZ1UM9A/zh-cn_image_0000002805985340.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=42D4BF667A7EF4F7530E1F8F4602B1589EE2A2506960FDB06F3F80B746BA395B)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/tHeglfUdSs-_kaq7cth5sA/zh-cn_image_0000002834465027.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=918999093D32BA04324707DAA10CDB659EB1468FA97E2BB118C2CBB1819136E4)|
|theme.colors.interactiveFocus|通用获焦交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/lVKVr91qQoyT8Wr4xEnNMg/zh-cn_image_0000002834465013.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=56B8A48AD5274421A7E94A17B5D99DC33DFEF46C8E593B2868700BAF0B2D7EA1)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/xS83XHOfTNCqYrBfeREtyQ/zh-cn_image_0000002806145264.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AE667973774E03686A9E86C0AEEE02E650997C96B2F149BEB67E25E71212750)|
|theme.colors.interactiveActive|通用激活交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/h0dWJ7rnRymYsTbK48vXrQ/zh-cn_image_0000002834465013.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E48D25958FE85117C7782D7A88A5BFC9BA5811B7C24209F8F6D53CD7771D4DE)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/n2T1Hzs0QSuVth6MqkVuMg/zh-cn_image_0000002806145264.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=E516035EA89E6D2E51E351085C8330D00CFE013DA222641D8D2117D3A6BD90B8)|
|theme.colors.interactiveSelect|通用选择交互式颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/vIrQyRjDQ5yaxav34iDZPg/zh-cn_image_0000002834385027.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=4705E683AC678832D17B8C59857947B49A9ABD843F5BD2B766B7C204EC3FAF43)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/ywbyanMoRDCtjx6cNM5_TQ/zh-cn_image_0000002805985334.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A78F96D5195C4BE9F6F1E13E045BAE67551455DB8959D9BBB3B72435F285D20)|
|theme.colors.interactiveClick|通用点击交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/kcu-oKcMR3yoPGgZuiIzDA/zh-cn_image_0000002805985340.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B792BC86BA64E57DEC7FD6177BB5C2C2F35E79FFDE37245731EC7C3A75EEBB1)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/JfaUj3kZTqWzUWmz8CAu2Q/zh-cn_image_0000002834465027.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=435E357C742D449EF15D791E5B8F2D1AD17CAA3C96ED6C2DF3768E787C987902)|

各个token色值可影响的组件可参考[Colors](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#colors)接口说明。

