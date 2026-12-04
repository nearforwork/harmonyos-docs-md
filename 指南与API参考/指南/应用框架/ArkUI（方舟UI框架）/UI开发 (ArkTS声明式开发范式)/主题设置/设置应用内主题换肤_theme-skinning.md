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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/AR3rFZY2SseGFcNnSyZ41Q/zh-cn_image_0000002797991644.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=E29918AAFC3B7BC7F19EB09003D4AE668F91803DF10946A8A03D121FAD5239D9)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/_h4Kx_wNQwekGwZBlKkNLA/zh-cn_image_0000002826631513.gif?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1E930CCB96317ED41AAAA08D936BABBACF993D20EC22C8D25F9022AD748F47D)

## 设置应用页面局部深浅色

通过[WithTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-with-theme)可以设置三种颜色模式，跟随系统模式，浅色模式和深色模式。

在WithTheme的作用范围内，组件的样式资源值会根据指定的模式，读取对应的深浅色模式系统和应用资源值。这意味着，在WithTheme作用范围内，组件的配色会根据所指定的深浅模式进行调整。

如下面的示例所示，通过WithTheme({ colorMode: ThemeColorMode.DARK })，可以将作用范围内的组件设置为深色模式。

设置局部深浅色时，需要添加dark.json资源文件，深浅色模式才会生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/Jt_ZEF3IR6uIPGKOrBGbDA/zh-cn_image_0000002826511573.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CF21DAD0CCA89F4825A8D720575555890E44AA80F7B607DB21F0E13598A2638)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/xBsRiAIvTHaFp9ig9f08Ug/zh-cn_image_0000002798151574.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=69BD21551B9A4B46F79008486054043285052CDB6C5C080DC8E15571E155F161)

## 系统缺省token色值

|Token|场景类别|Light|说明|Dark|说明|
|:-----------------------------------------|:------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|theme.colors.brand|品牌色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/iPOjBn7aSwqQ6zSqcy_M0w/zh-cn_image_0000002797991646.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CAFB97D72C97BDE626B6D098180B37BEF161EA4CF9748543D267A7CBF9AF796)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/KPYeH1roQHCvr5FsDncSsA/zh-cn_image_0000002826631515.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=9660E9D49702FCF6E93F5C9F2AA4852B03EE8371000068BB08A8722396392C2D)|
|theme.colors.warning|一级警示色|#ffe84026|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/-pik-1eETyehRxz_UanlfA/zh-cn_image_0000002826511575.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D342FA0475F6611A65DF0F80E63CEF79814CDC881AAA51921F0405D05F591CC)|#ffd94838|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/hSP-iSSJQPKX50JExhlKwA/zh-cn_image_0000002798151576.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=615B8C9C74140C6BF9718875F67017B64E38AEA1A2FFA601228F4911DCE0A7A1)|
|theme.colors.alert|二级警示色|#ffed6f21|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/5EOc23m1SxC2NgfhCrTxjg/zh-cn_image_0000002797991648.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=8630FC6F295D17C096D276BC09DC2C3335B1A1A0CB9A0B88E87A6C0B5850F6C8)|#ffdb6b42|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/hQxZ5YGzRMmEdg9UNRxUuA/zh-cn_image_0000002826631517.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=44E5016F8F242E97F81EEBE59E29174ADAAF1D0827A57C1DF3C43F9960FB491B)|
|theme.colors.confirm|确认色|#ff64bb5c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/rcBznbD2QjizlGCDlBTQHw/zh-cn_image_0000002826511577.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=577E1B197AD5B78A0469D6ED1B6FBC941A558BA2C163284B71FB5216DE736F86)|#ff5be854|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/L_s3fXJXRcOZmeKvA8wa_g/zh-cn_image_0000002798151578.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BB59124920D443CD326B8E8640E423D85E08CF959BED546ABE4AFBD54DBFAF9)|
|theme.colors.fontPrimary|一级文本|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/WzSuWpvhQCWTXdDBPDzCLQ/zh-cn_image_0000002797991650.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE8A4163BDCD3108EA019D201A52E08A95408096FB7B55960D6CE26AADEB6E23)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/v317zG0iTcWMw8Yvv58yaw/zh-cn_image_0000002826631519.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3D4CE9B975E0A83FDC1CA5FC9286DBF30076F7B27EE95173213FD0B78F0F3AA)|
|theme.colors.fontSecondary|二级文本|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/erTqEWPXTXKLVII46VxoaQ/zh-cn_image_0000002826511579.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F98C8A5EF96E3E8BF8A3A680EF7C3EBEAE6115C431F36322B5649BBC75A8022)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/Evsmn1fmT7-OG0A_RAj7JQ/zh-cn_image_0000002798151580.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F35130C79E8B051EF491D6DFCAB90662F9A64F318C366522C8F5CBA6890D525)|
|theme.colors.fontTertiary|三级文本|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/yHhCMFjyTYay8pI2p-ZxHg/zh-cn_image_0000002797991652.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA0FF3EC3EB08D4EF8AA54F35FA3D5D0672F65B8365A911D5165F54A36CD9D57)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/zPS_XY8MQoag7ejdBwK3-g/zh-cn_image_0000002826631521.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C11EECD34D0B458D770C8F2B513FB1A3F0C3F3BB93AC12D48A2BA417989848E)|
|theme.colors.fontFourth|四级文本|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/q3J6I3HoQ-Kt4lLMryI33g/zh-cn_image_0000002826511583.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAA1187D5348324B566FB28D63B70E028315C9AD138BE2EB186A471DFA2E68B4)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/sB8K4IGJS7KBkCv3tWHqUw/zh-cn_image_0000002798151582.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=B04F0BD3B76B155586907F3D3534DB2FAE1B86FFEB6ACD99709E4FF1FC723047)|
|theme.colors.fontEmphasize|高亮文本|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/qmE-bJXoQkefpGuHwwMdjg/zh-cn_image_0000002797991646.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C3EC013B782AB9B4215403C1CCDF1038D9AFCF93CBFD47E20818A7938758CBB)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/aLDnEbWgToihQZeI1EbF6Q/zh-cn_image_0000002826631515.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A4549B66AB76507209F716002A1FECC1417866A3C87A5F9A1BC1EC5D5D025E8)|
|theme.colors.fontOnPrimary|一级文本反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/1ZQI_meCRMWr2Fu9N9UWWw/zh-cn_image_0000002797991654.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD94959C866E3F895509C18DA7557600AB590F4E8B9AE632A1B7BF0EB74ED4BE)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/oypVEmM9RB6_0e3MlifvKA/zh-cn_image_0000002826631523.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E7C737FC2FA8DF81DA64169A5D24ADEB71F37674262F1479EB6ED462A8597DF)|
|theme.colors.fontOnSecondary|二级文本反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/DzOwHua1TT2QVr7IQG-zQg/zh-cn_image_0000002798151580.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=49AA29C88DA9BDA628A59682D3E2312BB6E690E820D2E17032A42F431EA24DF4)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/tl-g75IkSGmpRcsyW7CroQ/zh-cn_image_0000002826511579.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=417FC814CF4F9DA9A80F1B28027F035F92F686ADB56F3B30C64E2DB632CBE9E4)|
|theme.colors.fontOnTertiary|三级文本反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/ZbmxNPOdT5SRZAFRbE5HOg/zh-cn_image_0000002826631521.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9111C1A69BFD07C6ECAFF9D5472F4ACF594287AECE1A8E70253DA6D58D50C9D)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/oBMJBW0BSTOsBDecalyROw/zh-cn_image_0000002797991652.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=18C339056043144A83628F14B8F2D518FB6174145686FF08152329AA23426A82)|
|theme.colors.fontOnFourth|四级文本反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/7dxPbrQWRxW1X5X5x3Ex-A/zh-cn_image_0000002798151582.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B81CDDDFE31163C460EE214100FC850EA1E92A6A6449426452F201069A8D3A7)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/m-Jyj8DRRZiq6UuL5RIhoA/zh-cn_image_0000002826511583.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=46D2BEAFAF1B5B7AA7A49F86C6F1031435D3018936BADF535B5B233DB4576382)|
|theme.colors.iconPrimary|一级图标|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/MaPPiUKMSteyVehHIIM59A/zh-cn_image_0000002797991650.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC97F257FF6589AAF2A40EA7F00693B19ADA023EC6E5B4D68F13040C4FA9BD75)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/vf35QE-QSSOADZQhSJb0cg/zh-cn_image_0000002826631519.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=D33AE256A7EC42453BCC81E114185A1243E92D0567606933734FA9D92762D922)|
|theme.colors.iconSecondary|二级图标|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/euzL8f7PTMSDWXZbplm3PA/zh-cn_image_0000002826511579.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD55C5E3EEBF5103AFBF646C21420BB0F365661B643E0CBD4A241470BFE8132C)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/KOU5KHLYRDS7WOhl2buQKQ/zh-cn_image_0000002798151580.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B06F15641F705BB228D6CFC1E7BD66314C16F009178E252516AAD9B2F598F7D)|
|theme.colors.iconTertiary|三级图标|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/dnmKcVFOSgGdN81vTXkiXA/zh-cn_image_0000002797991652.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=469C08BACF2099911775F310DDF23AC7026D04528D6BE332AEBCAB80E9C97FF5)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/n4oqfDsyQjen0sd3TqcA0g/zh-cn_image_0000002826631521.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6E65215D4AD80089AB6F21C87CC48BF5AF6D1E7D205CF114C0FC04F1F5C6994)|
|theme.colors.iconFourth|四级图标|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/BUG7w23fS72bhRBEZaEFcw/zh-cn_image_0000002826511583.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD1F61D8E5AD1666CAF7C5EF3060E7DBB93D5A22941AFAED7822DB62CE6973F8)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/Y9pNc1-7SAm1O-X4Qdzfnw/zh-cn_image_0000002798151582.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=9847F592C8E68F3D955E7429BC1A1A06F26A465384EF16DC8DCA564D99E90E34)|
|theme.colors.iconEmphasize|高亮图标|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/dqayFjPzTmeb9DRQV9r4YA/zh-cn_image_0000002797991646.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=A19829AC0A925CACF8C5AD81912B6AF2A415C816EDB9D794D9895932A209C975)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/UiSTOVqDRE26vuYI-CZEjw/zh-cn_image_0000002826631515.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7F53049A782C4ED728D43697224D3D4599388F0A23364435D0643D84AA981FE)|
|theme.colors.iconSubEmphasize|高亮辅助图标|#660a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/RK6QQ5DCSUSlh1vvd9ScNQ/zh-cn_image_0000002826511585.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6296DD62705AE574F24F1AFD2E52EB2F58ACD24E1012E8FC1D9CCDA7850CF82)|#66317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/D3IcX8dWT7Gkw4QlMVe1dQ/zh-cn_image_0000002798151584.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E444E07642BE7C50F996D0BCBBF9515E6796375C2F497CDE6D4D56734948CE0)|
|theme.colors.iconOnPrimary|一级图标反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/HtZJonSURFWfRWPsfFHIPw/zh-cn_image_0000002797991654.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=E61B5519748D22BE1B8E3E2DFFB3480D5034E26F012201CC2DB9A9C4236417E5)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/jfyLgEU7SIGMIiYVaMjt2Q/zh-cn_image_0000002826631523.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C66A2438E0EE67D6FAD8E267CA374E9D4015195966563467BF2141AFCFE815D)|
|theme.colors.iconOnSecondary|二级图标反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/_tB2HOJpS76Enw8WQqkhog/zh-cn_image_0000002798151580.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=550B3B569B0F2BD64F578E5BD50A45C44FEE1C6E342A04B407D252D852FC12C0)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/i8JoW65JShqhcTxZtVhg9Q/zh-cn_image_0000002826511579.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E6C1B0894D05468B29F4CF8CCB3501B9AC2CD7340589399200B1313B005A871)|
|theme.colors.iconOnTertiary|三级图标反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/nuv_FZVoRaKSZpjq2QJO8Q/zh-cn_image_0000002826631521.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E0308F4AA165535198FD295FED1387B8D45925A10BFAFDD918EE981352848F7)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/CsTacypbQCuPtQ-MPIPCFA/zh-cn_image_0000002797991652.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AC56CD6437C542CDB97AD0FFF8BE2487629DC62AC27DCBD311429757350A7CA)|
|theme.colors.iconOnFourth|四级图标反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/gwoXHjESQjCAmCfbOeO8iw/zh-cn_image_0000002798151582.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D0D34BCED3366788582DEB20B228352E763F9ECABCC5463F21F8806B6B78B58)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/3L-MOFKzR_2DEjFUC9PVxQ/zh-cn_image_0000002826511583.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2AF9B5C9D85206C296A343430E4BF4044A5693FF38958ABA38532FA6F8FB9EC)|
|theme.colors.backgroundPrimary|一级背景（实色/不透明色）|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/Nn1SPdTiQ5Wc4AHQ2aeddA/zh-cn_image_0000002797991654.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=39D3FE96A2D7A959C6FB4419095D34C04F8F09C5823E763C685EF09D8F419ADD)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/AWR7W20GTSSp4oDmHS8K6A/zh-cn_image_0000002797991656.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE4C99C20B73D9384461E7A561D7C7FF60A8D4242F92EE5A203DEE7C6E37A511)|
|theme.colors.backgroundSecondary|二级背景（实色/不透明色）|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/h3X_meZQTtWxtpZ30OKS9w/zh-cn_image_0000002826631525.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=4203BBA25AE7CB699ACFCC1C728C515146D8B3530F59FC496B09AAB6903C247A)|#ff191a1c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/MLrKMy1eQT-A8svnb62nXw/zh-cn_image_0000002826511587.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=788DD3A00E3F0729F2A6552FC8687A80410B79E1D07DA9431BB85B42E8D17A24)|
|theme.colors.backgroundTertiary|三级背景（实色/不透明色）|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/6cnsIc67S9K7anhUruuDyA/zh-cn_image_0000002798151586.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3093FCDFADA03ADC9893A216577221C2B3DE9C6468CC9C887F4E8A55E5CBCAC)|#ff202224|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/ESnzqJRxS5iUS3wHJE8GlQ/zh-cn_image_0000002797991658.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=E63B559EE9F8C1EB0512ACCD54EBF646925A17813E7D2DAB27BD31E775508892)|
|theme.colors.backgroundFourth|四级背景（实色/不透明色）|#ffd1d1d6|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/lh7c6VSpTPm97YqNwNHDuQ/zh-cn_image_0000002826631527.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D2A29B2BE3F78CA65910742B9F841BE823A82B39A43B19D4DD8B24612BEA48F)|#ff2e3033|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/opmb4pN7RASNsxqqTogDdA/zh-cn_image_0000002826511589.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5218FCBDD50061C825C3CEC1F6BD8BFE1DB8C01E57AA7101BC99271688A4ACA)|
|theme.colors.backgroundEmphasize|高亮背景（实色/不透明色）|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/sVjcbLhJQBaW2hLizvuGqA/zh-cn_image_0000002797991646.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EA3BB3EED251478AE2E77F0D45002932695967052C8288B936AC18AA8745DA4)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/x9z13LqgTZairVYNNbv8jQ/zh-cn_image_0000002826631515.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC6D9D4653956C119F18B2418E7929A67ECDC0D90D9B32E04594EAE2B0B924E2)|
|theme.colors.compForegroundPrimary|前背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/I3bQ-ikFQHqYXnCOoBE_zg/zh-cn_image_0000002826631523.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3EB5D71E027C0DDBF5981E8E3F6F6D8930AC3A06779319881E45C87CBD52212)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/Mo8d4mueQRagRVkudc9_IA/zh-cn_image_0000002797991656.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C3B4AB55184119060CB91C2A48E6411F507D31291C34E6EEE6E48C8421E3C47)|
|theme.colors.compBackgroundPrimary|白色背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/o7hREmJ6TyiL7pc1iCUpSw/zh-cn_image_0000002797991654.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC30D4B68045CCFA72CBCD73A6FE6FFE4CA696FF7E5170976D84240EE27D9216)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/W8V6ST7HRQaO4UxJj5UhSQ/zh-cn_image_0000002797991654.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=933FD066209D1C215DCB6CE1406BD6ACD11D833383C732D88B41A54BC60CC4C5)|
|theme.colors.compBackgroundPrimaryTran|白色透明背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/Nk7BWiZeQYyY-ufhnnI1rw/zh-cn_image_0000002797991654.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FF15EEB638371B17D65596B4068CFB345367676C1271E4148D83A09E80A7634)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/Q6HKa8LKSgeZO5CoKjRHfQ/zh-cn_image_0000002798151582.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=63B2D0B9004B0027AF6E3DD96AD600C3A418F1815B1C68EB34E1A240F5688728)|
|theme.colors.compBackgroundPrimaryContrary|常亮背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/JTB36DKlRqW0IUTcmsSytg/zh-cn_image_0000002797991654.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=31D180844FE593D30D4346B1BF01AABF31490860F009FCF168DDFCC99757346E)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/gOBbrnvgQnWwsBOM1SLpyw/zh-cn_image_0000002797991656.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A12EBD6FBF6C275CFD2F47D4A5D0A76120B491E0D4239113723872DAD66A3AA)|
|theme.colors.compBackgroundGray|灰色背景|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/PfjMYrLRT6ecUGWHHXTIlA/zh-cn_image_0000002826631525.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=5780D2965FD2EF1BAE5A57A88DAB526B1E35A09058B96EDBC0A880551ADA0448)|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/xK8DEOFNQ3ymjt-hbPK7ew/zh-cn_image_0000002798151586.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=74FFDBA7D0C7388767357D00848DC9671EE54017B98BDFEA9FA23BD230BE9E92)|
|theme.colors.compBackgroundSecondary|二级背景|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/9CJiIyldRpui_M3SARJaLA/zh-cn_image_0000002798151588.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=97DB1355AE4384A6F74D04AEE02D9868AC39ED44EB02141A9F9E0CD90702E451)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/Ut4VsrtpQhanZHcsF4pauw/zh-cn_image_0000002797991660.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=00050DCEE156B091649DDD526962A6588627834438F8DBED25DCC28D32136F86)|
|theme.colors.compBackgroundTertiary|三级背景|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/ln9D7EMJThmQkfoG4yFLNg/zh-cn_image_0000002826631529.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7DE528A73898A89FEDD95AE5DDA904EE01C25D61BD1B161C6FDD1081CC776DE)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/iuZctOKCS3ib1U9vUCuHEw/zh-cn_image_0000002826511591.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=41EA17D7E2FEC62B8F7D4E77FB01C31557C96DB59A91043637AC7C37938E9CC9)|
|theme.colors.compBackgroundEmphasize|高亮背景|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/KTTJVqrKR3yK3dOCPQRyBw/zh-cn_image_0000002797991646.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BA44EF6B7FF874DD3EF0D5C5FB3EE929B9852EFEEBA26055DA4A699EA359912)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/HCPUO241SgGnVwjY_ABOJg/zh-cn_image_0000002826631515.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BCDC0BCBDC628B2EEE5718B278A98AB6F1A1BAFDD731580306CEC6D68804E49)|
|theme.colors.compBackgroundNeutral|黑色中性高亮背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/HVcHfHz2RZiHuBbLuKFC3w/zh-cn_image_0000002826631523.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B3435009C4333F0A826380C0083C139AF7EA9507039BC24C87CED2B9D000947)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/POssUcPcT1GEbljhkeg4IA/zh-cn_image_0000002797991654.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=AED748AC581951B4FFA9C7322311F7E4F6CCFA5B66658BD3AC8B8A23E416526F)|
|theme.colors.compEmphasizeSecondary|20%高亮背景|#330a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/ulGIjz7ORx2lin5ObeDVWw/zh-cn_image_0000002798151590.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=F91BCC475AFE2FDD0C22963DBD21AB6438E82E62F8E1703549F3AF3B942D8663)|#33317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/79hvVNirRCewMkKgh3_GSQ/zh-cn_image_0000002797991662.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=2798025C131A8FA8C20D81758F293F6266C7E478E88BDEC835B360B1BB0C48E2)|
|theme.colors.compEmphasizeTertiary|10%高亮背景|#190a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/rC0t6SBGQAW_SrleA0pJiQ/zh-cn_image_0000002826631531.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A61A347B12D6040B63367292BDD6A27AB0DF144DD810A6FE406871374597CD1)|#19317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/6tEKiBALQJWEMNayQO2Zig/zh-cn_image_0000002826511593.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDBD5B91116C6DCCE4DF7165A876BE89996167F625926FD8C2B00BE41AD83523)|
|theme.colors.compDivider|分割线颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/--TKqSSgRKWCyJJcNMbiiw/zh-cn_image_0000002826511583.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBE829A8346013259A4047F703B0AB9BBA8150C14065B77A1B15D0BF46628E30)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/dS1ijW_kRNGOsewShkJ3fQ/zh-cn_image_0000002798151582.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=07A41DBE20BCAA28BF3D41A061F5B0482F6358F1A076763C2183F25DB0C63B43)|
|theme.colors.compCommonContrary|通用反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/_GwYra6pSbuPvicVj3Pa8g/zh-cn_image_0000002797991654.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=420F050DC11055BD840500E3E9123BEBF471C854D8DF4B58274683F12E45C050)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/X7A13rZBQm-XneAR0kxFhw/zh-cn_image_0000002826631523.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=F43174FB185E3C25C0B8DF9CE3CF66EE4B86B7C98076674AB186E17DCF3E4574)|
|theme.colors.compBackgroundFocus|获焦态背景色|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/muxfKmM-QgKjEjG6FSfM2Q/zh-cn_image_0000002826631525.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A08F271AEEED3A0D3AC27F60120F40FDD4910C5DBF0F187DE8FCAD39087BF7B)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/rSr7zgW-T3-ePBTal-u0aA/zh-cn_image_0000002826631523.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EB97010E323937C4F36DBCA709B06CE1CA87A01747AC3D8F7D69E99E318D562)|
|theme.colors.compFocusedPrimary|获焦态一级反色|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/Zt4-sNO7ToOYIhiuLkBibA/zh-cn_image_0000002797991650.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB7FE2236A95816FE3C3AB294121DF476BAADEA7AAD1EEEBFC3AE20976DF68DB)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/hJUiNDs2TRyqmtDVu9oHBQ/zh-cn_image_0000002826631519.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=277A7580A87807D2CBFF371051C241D09D0E9CCB5D9E2B1652BF930A6AEBBF38)|
|theme.colors.compFocusedSecondary|获焦态二级反色|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/pUZFVtE7S-y7q8zXRybCEw/zh-cn_image_0000002826511579.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=D25382E8424BBFC67726641F68E03E880828ACB4A2D1F733C39A1C06A84B2D0B)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/2WwTq4LRRHSv9AIbkWUD5A/zh-cn_image_0000002798151580.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=23DA228ECFD2A30DBF36ABE457D6EC3263A41CF33CD6C8EA99C68A2C4160EA35)|
|theme.colors.compFocusedTertiary|获焦态三级反色|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/pcCw2zySTquSYGnHSKLflQ/zh-cn_image_0000002797991652.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=01610E38AB96DBC4FDB2B6247B1F184CE429622A8F7CD1CBF75DE397C6247183)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/9SztQ8HEQduuRg2ZBLwf8g/zh-cn_image_0000002826631521.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=581F670E38D3F4751DF38A4768FA3DC79BBAC7DEDBB514420A3E617CC5590463)|
|theme.colors.interactiveHover|通用悬停交互式颜色|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/Y8XErJfRSwyNDvnRsH7yPw/zh-cn_image_0000002826631529.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=85006B2D822F2C4252074CAC3A33C3953CC75904E915A3F5E75E191B70B98279)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/G3j3AOx_R_GHy_ITC_d8KQ/zh-cn_image_0000002826511591.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=566810D48985A68A12695DD4ECC2097B842F667816329380FBB3B212141CA9DD)|
|theme.colors.interactivePressed|通用按压交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/ctyDaAFYTEe0gnV-ILIqlw/zh-cn_image_0000002798151588.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D7D13D8364D3D4CA0E6682F8F655DF9E3453DC477CC8F2A2370BCFB123F7F8F)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/APAk09aGTsWKRdPu1x2weA/zh-cn_image_0000002797991660.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABB32A74B6E3CE682F38A870A4430238096C4BA6AD6CF0F8CDBAA7CF7C26FA04)|
|theme.colors.interactiveFocus|通用获焦交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/7PUzPwCRSpKxu25CIaSrDw/zh-cn_image_0000002797991646.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBA31D68B4FB668CA99F6DC6C707D538254E27C5085FAD6D6DA000769480E382)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/mH7bhSv6Rpa0-uFcqhiOOw/zh-cn_image_0000002826631515.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=A398FD39CB0A6F430F1FEBCF44FE40ED8976EF3C7833B63D5A836083909961FC)|
|theme.colors.interactiveActive|通用激活交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/pHQOL1wyRLezmMtExd-SIQ/zh-cn_image_0000002797991646.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=12F92CEA720848750798B65E72205DCC2507875222A382E7E02BBB9A87E76C64)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/turvFcl6REuOcuSDXTRwfg/zh-cn_image_0000002826631515.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EE66F7915FFF949DC6A68AD8F0E1EAA854FDFC0F2F59CF7AD3F715C1F21F25D)|
|theme.colors.interactiveSelect|通用选择交互式颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/4YwauBP7TbGzUcXGMYFq8w/zh-cn_image_0000002826511583.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=D93F4616C374D169E8784A37C92657F9CCE5808FE13DDAFFE6305E55FE9BB891)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/_9CKYkIASVWjmxZxcZrDhQ/zh-cn_image_0000002798151582.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=F28DA163344786807D56CD755A105A8F70DDC3AB803659C4D3083C687130E556)|
|theme.colors.interactiveClick|通用点击交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/VLmDG_ywTJeh64AXKhKTmg/zh-cn_image_0000002798151588.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4E31E68CFE1312684123BE90D5E7758C23BB637E54F1DEDD01D8019FFD6BA84)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/N2L7dwL_RQiL3_UnnNj32g/zh-cn_image_0000002797991660.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=626AC3BFAD356FCAAA49EB5028C961D32F1C74FC1665E4993DE7360E5167FC6E)|

各个token色值可影响的组件可参考[Colors](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#colors)接口说明。

