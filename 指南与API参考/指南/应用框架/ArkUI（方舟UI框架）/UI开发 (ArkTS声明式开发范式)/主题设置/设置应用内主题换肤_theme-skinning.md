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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/9WUs8KMRSya_AOA_lXvBNg/zh-cn_image_0000002838523701.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=84138C40C1DB843F1EE4DD3EAE1F7600934D26C8045A6F129413098C293D797E)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/hVLsw7VwSmSXLQGtyUxHOQ/zh-cn_image_0000002810523800.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=187EA45FE388DA6F83A64AD1A4949C824E457B0A28A4E615F0C7B8B18EF9D5C4)

## 设置应用页面局部深浅色

通过[WithTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-with-theme)可以设置三种颜色模式，跟随系统模式，浅色模式和深色模式。

在WithTheme的作用范围内，组件的样式资源值会根据指定的模式，读取对应的深浅色模式系统和应用资源值。这意味着，在WithTheme作用范围内，组件的配色会根据所指定的深浅模式进行调整。

如下面的示例所示，通过WithTheme({ colorMode: ThemeColorMode.DARK })，可以将作用范围内的组件设置为深色模式。

设置局部深浅色时，需要添加dark.json资源文件，深浅色模式才会生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/9kQ-oBAFRkC6ruC3a2W9BQ/zh-cn_image_0000002838483733.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFE17470A4770BE877FE04CD2CFB420552997636E8505DFF659E97FA54C36D6B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/KoRlURoZRY6FSNCoVrLspQ/zh-cn_image_0000002810363806.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD177CE117D69F044E921928ED35834A91E6C6EDB1A45CCCDE1DD6055EC71C02)

## 系统缺省token色值

|Token|场景类别|Light|说明|Dark|说明|
|:-----------------------------------------|:------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|theme.colors.brand|品牌色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/Hoh6T8tgRDOqHCJFkCaVWg/zh-cn_image_0000002838523703.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C05811C2858D9D2532E430FC3E32E6DFB222810CC1EB4CE8DF1C8CC7B7CD44C5)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/Kbu5x4umSKukYu7dvcrKFw/zh-cn_image_0000002810523802.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4AEFBEAF77BE952D056F3B8D505D41E427F18F6E1087BD7201FD7C8B2DC0C47)|
|theme.colors.warning|一级警示色|#ffe84026|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/u6NcWvOQSD-P06No7x7dgQ/zh-cn_image_0000002838483735.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=D52BCAC18E3DCEB0389A6B28BB3C05A23A45E85DD2788E7B893927EAB49F8DB4)|#ffd94838|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/Hn07UcP5SXGz4C17UoDUYA/zh-cn_image_0000002810363808.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BC4D2783FDF4170D106BA6AA3BFCDF360DD71B1A27ADDC97A4570C58D10B0DD)|
|theme.colors.alert|二级警示色|#ffed6f21|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/KGqGJji8SDelw1OEFWI5kA/zh-cn_image_0000002838523705.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=46A6FC3D918380F2801F14567E901914DBDEEF455C948E062F98F8FA352CCC6B)|#ffdb6b42|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/yi-9vTCHTkyVlZOUc1UcXA/zh-cn_image_0000002810523804.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=08D8EC2C5010714452A7F93146C7241C4597008B61F8CE5991F1542C9870AA8A)|
|theme.colors.confirm|确认色|#ff64bb5c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/4-Dn-dx_SfW45WbCnRZxNA/zh-cn_image_0000002838483737.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=438A677142D2B8DA1A04F8A6AA0D473E47EAAC7077F97B282E55D33B21A9D196)|#ff5be854|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/j3977jYdTzug4c2OKurcNw/zh-cn_image_0000002810363810.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F34AD321A9976C2EBF1443D2E8672B0C35BBFAFEC0CF564B9689B108395F707)|
|theme.colors.fontPrimary|一级文本|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/NeCxkGDjRCavf53XDzYFPg/zh-cn_image_0000002838523707.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=35569C229B253BC5EDF956132017F68B29CD7BA12D30E6FF24782D908C23F803)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/uvyF3L8YR1SE6X54sseKBg/zh-cn_image_0000002810523806.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1ACE205695C92097E3DFBD9095114A3415DD4BEA7A48C6836C98618674C5E07)|
|theme.colors.fontSecondary|二级文本|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/0iRxyH1mTMWsOFs-OvHEsw/zh-cn_image_0000002838483739.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=513DB65D71DA1BFF8E11D8503670A4A0414164CF02F5DE6D46405F5AF40F79DA)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/4c0E2YHiS2qmyR6a4ZJPuA/zh-cn_image_0000002810363812.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7BEC0555CDE5E1F8B71B2325EFEE0ABAE6414B8FD6643398AE3BC1EAC5932CC)|
|theme.colors.fontTertiary|三级文本|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/OHwN-1q7TUiFPOBqFSiFVw/zh-cn_image_0000002838523709.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=053B84CCF73846ECDA3B4DADE6A176B358CC224B1DA7CE384F84BEC575A9F252)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/5O0AC9FnSXG8-V9Uf1dIRQ/zh-cn_image_0000002810523808.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=F34EE2B77609D6A6F87F074FA3688ADF25C585D63D49D14E252D43C925B56882)|
|theme.colors.fontFourth|四级文本|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/gydRhnJxRcmTEruEhZnmig/zh-cn_image_0000002838483741.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=E56876563B9B4A7F0D93ADE80A2D854C8BADBE11DB7D4AB660DD229B85A3E5D8)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/m6c-t6jGSVWnD5ozVPsNyg/zh-cn_image_0000002810363814.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A55A17D191B767B841A5D01EDA1B7E85E03C48AF69B9B65AB582C84601DED38F)|
|theme.colors.fontEmphasize|高亮文本|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/vCyyCZVuQBmMVTo9Ecc4oQ/zh-cn_image_0000002838523703.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B15B331B36BE2D9D4720230BE846B0069108ECB891D42997A73B872C4E20F70)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/iRVUMQ4mQwC7V0XOMROLCA/zh-cn_image_0000002810523802.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=46E16CAEE09801D61A8044BD9DE03BFD5236D0F167F440C5DCE5A088092325F1)|
|theme.colors.fontOnPrimary|一级文本反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/4CxEMy7MTQ2inCH6t1SG0A/zh-cn_image_0000002838523711.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=64060CAA31BD15F64EEA5A052E2FB50F5868BAD15A41E3CA6242CFEE44DE3B58)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/e3AQ0jojT8qP-1yCTi_chw/zh-cn_image_0000002810523810.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A4908FF3B25A46DD4C25EACB43914BBB463B0089A74F0EC8AA9743DC6EF088E)|
|theme.colors.fontOnSecondary|二级文本反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/wQ2uDtqjSr2CiMe3xf_Esw/zh-cn_image_0000002810363812.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=36C5A04A405A3A3E6A795BA030B52A314B4C8E649BB4EC223240B9823CFA3687)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/okw8DTcQQP6duIc2m0y5og/zh-cn_image_0000002838483739.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=E63CAA395F71165ADC8C92E1A2B60037B1C085B26471727E6B6469A627AD1D01)|
|theme.colors.fontOnTertiary|三级文本反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/fFVaoCadTiWFkeJ89TN5Ng/zh-cn_image_0000002810523808.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF1798A2235E1AD6D9C164F84EC74C0522C7425EF9E52FCF5E786472B9E2A984)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/3fkCD8MsRRWhSZbn5-5ZvQ/zh-cn_image_0000002838523709.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=790D3515C1E025820E2B3A0542451715F3747CE1854DAD9D899CC7391A522EE1)|
|theme.colors.fontOnFourth|四级文本反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/Uzfdk0rfSKqGrqI-NsnrRA/zh-cn_image_0000002810363814.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD737E31EDBBEEE22282B2E1B55C5212040776A813FF9D0377451F0F2AD090B5)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/IvWhxaU7SoWMj3pkUvch7g/zh-cn_image_0000002838483741.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=3197750F048BC7648C85650B26189D408611732E05FC381E6350091D46E7D34F)|
|theme.colors.iconPrimary|一级图标|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/hjmopHGJQDWRhnXovmvRiQ/zh-cn_image_0000002838523707.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=59C889383979F8AE5D3D485BC574FC3AEDA816FAFB6507791DD5E972EEA49735)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/jnb3atxuQTCv_NdsqO7HJQ/zh-cn_image_0000002810523806.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C608C40074A41F1339D7FE471A6284E90545B258CD48544AC8B12F43A414C03C)|
|theme.colors.iconSecondary|二级图标|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/CcEN7_5LQkGb7y6mhGZmrQ/zh-cn_image_0000002838483739.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=4795A39D233DA842DDB764A62C6114D70BBACF1487E72D83729E3FA6792D2F1E)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/aQAQq1xlQWGVrjSa3f_BeQ/zh-cn_image_0000002810363812.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=5995FD89653FB6478B3DAAEA171FA9B52C3D885D5474760AA093D3D6051D0360)|
|theme.colors.iconTertiary|三级图标|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/Z1bwGYvaTLGDjCVfnEiduw/zh-cn_image_0000002838523709.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F18C2E5C6D118B925A30448BFEB6B00657BBB580A02ADACD9C4FB2927BBCA15)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/fK_aC2ZOTN2wpoXMmLNGnw/zh-cn_image_0000002810523808.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=18A2AE441E936B16BFF92DFFB2C2CBD58458BAA7E358B7B5C694006C053E5348)|
|theme.colors.iconFourth|四级图标|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/YSq3vNC0QQuDG1B6JsexAA/zh-cn_image_0000002838483741.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A642B462487EC7E46F3785DEB073E647B43B0528C2D04473E4E3E39B7C28228D)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/dvlCNk12Rha0Z3u0nrrCpg/zh-cn_image_0000002810363814.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=771999281E46FEA0E40D9F3F770B8BBFFDF3F660AAD1DAA0796B0A74388D7276)|
|theme.colors.iconEmphasize|高亮图标|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/0tcY7c57TteQ9L4RBmXv3w/zh-cn_image_0000002838523703.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFF796D28A9D120ABBB1C01AA4080FA2C4985D6EE0B23C68F3EC5A8E2F72740C)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/pH_BtzLmSgS_X6SF1M8z2w/zh-cn_image_0000002810523802.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=E767D737DF1B8000013F5F21D1D6253E5C88C43E35F3E51AFF274A43D0F934CA)|
|theme.colors.iconSubEmphasize|高亮辅助图标|#660a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/hbmu5Em2SJS5xO7dqg411Q/zh-cn_image_0000002838483743.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=650656C35510B6F2F4801A6B79844E7FCCEA943988865B5D98C4ED72F3B420E7)|#66317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/Bs23cWsPTkeEdDKdbv2Vrg/zh-cn_image_0000002810363816.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=60A4C1CB6DE5FF3ADD4E399BF4F9FFB61D5F06BB77055F0578656774C824EB74)|
|theme.colors.iconOnPrimary|一级图标反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/LoUdGoi2S8anRoWJCDZvVw/zh-cn_image_0000002838523711.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=31E721203012C8A817126819105B28EDECA0A4FFA277B8695442B25BCF77C8CC)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/4vckqAgMQCCaUaMNzfzHRA/zh-cn_image_0000002810523810.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D9226C1DFA44B0E0F03A66C59F1E551D4A8FFD19FB3B325174C0BC30DD40C9F)|
|theme.colors.iconOnSecondary|二级图标反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/jL4FsnVzTMe_wseir-fyig/zh-cn_image_0000002810363812.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDB05177D602473511E9A0C28991F3D3F7A06718540EFB288293362F997ED6DF)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/HRAWrFvhRF2R9FN3bFSxdg/zh-cn_image_0000002838483739.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3EC0B23EF1D9877AF001D1BF975D9AB6B431424E84A7B2FBA47A55C5BD1E042)|
|theme.colors.iconOnTertiary|三级图标反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/lD5Z-yv4SkO4lbnVl1t-3A/zh-cn_image_0000002810523808.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE0BF3B0271EB52C5F3E93B134A33627512FE32508DA1A2B0722A45C5219A4A6)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/pLnf9MB6T2ezstOMagVWjQ/zh-cn_image_0000002838523709.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2B8EB43A8C3A3A953B941EF947431EBDE99B7ECF8681FA028614254973E33A5)|
|theme.colors.iconOnFourth|四级图标反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/k-rUQ5F5R_C95ngnGKambA/zh-cn_image_0000002810363814.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA538A9571CC767CC5F4872B11DFD6B1A04C0CDBB9E1D4DE8710D8098512FE58)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/_SJ50dmxTs2eQkgc7ieX4g/zh-cn_image_0000002838483741.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C3C3548F0725CA14D453F901E22B9C34D24200AE6EF369109A9724095C6DBF3)|
|theme.colors.backgroundPrimary|一级背景（实色/不透明色）|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/u5uJzIukR1W1X-qTwQVVoQ/zh-cn_image_0000002838523711.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AC74877FD6B7C75B64962F2023B3EC5395704E83D95C0F4D29024FC4F9DFBD6)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/YBQA5jhxQ6yPZ2gzy1dBqA/zh-cn_image_0000002838523713.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BAA7126A9D0B9107A5381F76FB65578203DE6D8B3458C3B70765CA2B10EA7C4)|
|theme.colors.backgroundSecondary|二级背景（实色/不透明色）|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/ubcD9EtpTL6l9lhV2iFfHw/zh-cn_image_0000002810523812.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=661DE48B330BB2B98DC1AB8E5A09946A73BB6C74DC226451A112072A5C9774C8)|#ff191a1c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/oAHq8RKjQvauGx_aJbUztA/zh-cn_image_0000002838483745.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2AB84C8707E3E6C8A25AC4D01D2A77CA863558A6FB3C8B57F1B02133A77E32C)|
|theme.colors.backgroundTertiary|三级背景（实色/不透明色）|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/V6pFIb-oRmSHscmi_FewLg/zh-cn_image_0000002810363818.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=01B4F4708DC03614794629F5643A3C9D0C22029B8D0BAF6E1A9F1C8CBB814C8E)|#ff202224|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/7GAF8jokTqCxxvKQiThCXg/zh-cn_image_0000002838523715.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5EB63293FB21671C9A5B25FA9E838E8408520AC21D0A9D55EC227B4BE7120D3)|
|theme.colors.backgroundFourth|四级背景（实色/不透明色）|#ffd1d1d6|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/9fHmz3tsSgOrdLKCYTvsKQ/zh-cn_image_0000002810523814.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=76D967FD7DD14A8AF21D8ADC51C7B0FA76010DEF87D908FA5776B6D8977DB6A5)|#ff2e3033|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/xAkryodZQZ2n5yozUwbiMg/zh-cn_image_0000002838483747.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FED259BB0D637DA042E7567D759D575EA1CF4C91FF4D5F60B759BE49A4023B6)|
|theme.colors.backgroundEmphasize|高亮背景（实色/不透明色）|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/SXeTnn8TRfWDWk7ehuTdKw/zh-cn_image_0000002838523703.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BD725D19AAB76F0012B505BF52059A320C2215F2448D99CA6CC4D9BC9381A02)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/XP8EINsQQ0S4UmmAcSR0iw/zh-cn_image_0000002810523802.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=06029792132A0353053F74F8C96E5AEB4CAD89516207F879C835E1D000CDD802)|
|theme.colors.compForegroundPrimary|前背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/Ssr35yZXTQGNy_7D6YIl4A/zh-cn_image_0000002810523810.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FCB99E9AA04C534C2B08C8229228188259479BF8EB79A9CA1BA3C7FC2982413)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/2RnFACZ5Q8WROcdj2hfqng/zh-cn_image_0000002838523713.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=151952F1032F7BAFA47DCD6CE9DB1786B55F7C154E360334DB5B095D054426FF)|
|theme.colors.compBackgroundPrimary|白色背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/LyhorslMQimhAYgdnQkrtg/zh-cn_image_0000002838523711.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=71BE7D858286CE7C4817D8D95AACCCEDD577444F07DAF8C16FF9A7B528D3C22F)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/4RA7C1l8SE62u9IahTyWag/zh-cn_image_0000002838523711.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=7394D45B2A9336EFCE2383F541966C3DECE2533559CB59E4EA53026BD4A50CCB)|
|theme.colors.compBackgroundPrimaryTran|白色透明背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/8SbjoJ4kSOWN1GyCINsoGA/zh-cn_image_0000002838523711.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=24F3F2C16404EBF572C4139442E063C4FFC0EDC2D8A7F466ADFC67A478FDFCB0)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/grJpgFhjQVeEfdYZhKBNPw/zh-cn_image_0000002810363814.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFEE29A2FB973BDF9E5EB8363568EAD58ED9B33EF4332B18C60C6B0E0953B468)|
|theme.colors.compBackgroundPrimaryContrary|常亮背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/Oa_Pxh-DSeeQDkSxHmfMIQ/zh-cn_image_0000002838523711.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A6FA6410500D755A213EB5B39C52AF7B289A64C36C6E43974214CC4708584C4)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/TAj-gbf_Tsi0NJEdy9-44w/zh-cn_image_0000002838523713.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C59369D10D29A10E7A2AC1707989919372066BA827CB6EAACD9A60B1FB849679)|
|theme.colors.compBackgroundGray|灰色背景|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/t7B-xfrGRjOcnmz4U1tppg/zh-cn_image_0000002810523812.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F4D814C2C7BE4FEB3B327B2EB5DF82E284C00BDB527AEED38A6A200F08D617F)|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/iAG0sApuRoKDCClnQBdBmQ/zh-cn_image_0000002810363818.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A447665B9B3E5F6F84943CF4B35272FE978EB8211DE4E740E5BA29871445446)|
|theme.colors.compBackgroundSecondary|二级背景|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/fvu6_BIeQyeGr_EXgdAjTQ/zh-cn_image_0000002810363820.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CCB375CABAF2B0066C985C0F17F159F5A313EC945EE83EA00D14B6E3CCFEFFA)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/HuxrJVO9QvaZCu2ZilhbvA/zh-cn_image_0000002838523717.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7D7C258D90DFBE45D16CC1FA19C357CA0C88178978705F07522D73D93DA148F)|
|theme.colors.compBackgroundTertiary|三级背景|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/72A1240KQxmVzwC5uu1jmQ/zh-cn_image_0000002810523816.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=30A33BA0BCC649C8ACE8462475EC9A0325D69E6C75C821ACA70C049643271979)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/FMN0RR8oQ-SxO6dgRYJJKQ/zh-cn_image_0000002838483749.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=611E07A4B794EDBDB1EEFAF225BAF5831D19055E826A03E6C3184E209C60D945)|
|theme.colors.compBackgroundEmphasize|高亮背景|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/iVPCZUM8RMKwTy2HOlwVqQ/zh-cn_image_0000002838523703.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C9D3FC1BD1D3CA5CC36716645FE9836D74B9F06D43CDF6ED7E469ED8BB0FE20)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/FEtIvC6KQ3mIT7a9zrFtrw/zh-cn_image_0000002810523802.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C992B3538DE7513EBAA9E267666DCF136BBE8D79126EF242FF21804AA15F1A13)|
|theme.colors.compBackgroundNeutral|黑色中性高亮背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/adQr2Q1wS_yVWdTwXXBeDg/zh-cn_image_0000002810523810.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0DE1CCBCB5EB0209E551BD30AFF59AAFE04E288AD355E31202E6BE0838AA4E8)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/jfLTE18oQVSNlIwLL-EwSQ/zh-cn_image_0000002838523711.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=54973E1C628C9B29FF4B2799D339265C6480BBD08BC7A2E8E295D4DF9DB291AA)|
|theme.colors.compEmphasizeSecondary|20%高亮背景|#330a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/ajxYrdFhQgymDhntlXnx7w/zh-cn_image_0000002810363822.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=9851EF1A22E89E1C7B16BEC60551C196FEA7E6A5FBA1B6DE741DD1D39159171B)|#33317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Eq5tJQMuTWyGiGflnOneSA/zh-cn_image_0000002838523719.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AE14BB79761A283D743DC6173C981F75B88BCD85BF2710EC494D97FFF130E6F)|
|theme.colors.compEmphasizeTertiary|10%高亮背景|#190a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ErCZSMi1SAyU2nKCKw8IPg/zh-cn_image_0000002810523818.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA439D33CE87E22F3082E12CA2BBB63DB0A2C3E89D7ECA6BB048F11B0856EB4A)|#19317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/JXPvMBacSiGtZ4E-hfQW7Q/zh-cn_image_0000002838483751.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=41EB46265E46270B2E4BA93979F788C68A4856B528BDDAD630978BA2CFED6176)|
|theme.colors.compDivider|分割线颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/-UrZ4aA6QQOb7sLV27El9A/zh-cn_image_0000002838483741.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC47DF9B60E17049A289797C1355B9B0907EE8D1BCA18B8E3AAE340B98878E85)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/7vFlYwmORuuCqtYhn7JC8g/zh-cn_image_0000002810363814.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACBCBA8489C162175EED2194C1459112B6867A7BCF2D519C06ABEEECDA0728AE)|
|theme.colors.compCommonContrary|通用反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/ToOGV9pvSHel53PnyLDnVw/zh-cn_image_0000002838523711.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=40293BE2A13070D3AE98B99F2EE79FAB15055F31951CA53E9178377ED740321B)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/SFPh6UfdQGy7eArIa1Y91Q/zh-cn_image_0000002810523810.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B9DB84E40918C0AB2AB3E100470F8600E1D4C5F711260181D13A5C8D6C78EEB)|
|theme.colors.compBackgroundFocus|获焦态背景色|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/xbZgGsaaRZSrt450tJVPsw/zh-cn_image_0000002810523812.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCEF37A7C39ED2851B175C100E0A51B6A806FED5B3E0F3C61F59D3DD0EA794F8)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/3s-iurPNSiKO0UdVgLq8FQ/zh-cn_image_0000002810523810.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=47A58A8FA52A14744633C9DB0B36DF7D805B48833C6BE52DC1825AA82F8D4BBF)|
|theme.colors.compFocusedPrimary|获焦态一级反色|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/jCfoMxZUQEyzmlY4zutLyg/zh-cn_image_0000002838523707.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=633FE8168005672EB97F6B971578FE8CE2A895C861A554E3E43C6A14F1DABA99)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/ERtPNQewRb2O9zNnR9SmNg/zh-cn_image_0000002810523806.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2F1FDAFA73CAE20E2430D4553A484393BAAE0304CCCAEF8336DEA8D964E66AD)|
|theme.colors.compFocusedSecondary|获焦态二级反色|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/w1Eo48iHSnGbL5rZXjqP0Q/zh-cn_image_0000002838483739.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=C475412168D69E712CC885A86C5E5F95738D69297503A3535FCEED06E1585632)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/Ayl8OO9ASvCujMCxa1fjng/zh-cn_image_0000002810363812.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD2AD3599F21D6AB1D28317C1B990794E96AFA8F318F8D9A9ED65CA6102350A8)|
|theme.colors.compFocusedTertiary|获焦态三级反色|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/XXKyM3tkSiOafJJwBjaBYw/zh-cn_image_0000002838523709.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAD441F39585EE9203A241278F14A4BD111E23DCDE760F4638628419421C87CE)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/gwY1iTSCT9um-uNaetSDTg/zh-cn_image_0000002810523808.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDE55BA163273157C12304B644B6CCC5BB4ECD5011DF183D4C699D3C57127F00)|
|theme.colors.interactiveHover|通用悬停交互式颜色|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/rpbeFeO5Swa-i2H5GhfnCw/zh-cn_image_0000002810523816.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=4941A6FA7EC3DE66BAF48C43119D2E747F40A0F754365FB10D8D5D9B5EAE2625)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/wTH-Q_rBSPSlORrtKaVx_Q/zh-cn_image_0000002838483749.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7BF49813BA84EE24BCFDB2F6E3EB4B8B18F42478F441A5078CBFFCC6650525C)|
|theme.colors.interactivePressed|通用按压交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/I5xfVUFxQWq8I-QHSn0L1w/zh-cn_image_0000002810363820.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB39DE1AA2360C75C1030C4F9F50428B0F362484B3F58F8A55D9018FFD8495F0)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/ck6q3vGYTuae1Y1vadKZgw/zh-cn_image_0000002838523717.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=17F886BF26DC1746596B23CE5C07FE0BAC57364895C3759A107C9211EAD6CDB6)|
|theme.colors.interactiveFocus|通用获焦交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/rf-guoSuTd6beuu_CrSAeQ/zh-cn_image_0000002838523703.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF6F45B70995AB289A512337D8BF796DE3E2373D951B4E683AF79A25AF24D33A)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/czQ3Gx8RTw6HMaXh1Mu6mw/zh-cn_image_0000002810523802.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0B93C0DF4706F6535A12C6DEEDD3BD8F2B530803D57DBFF80CECA0A171D1E7F)|
|theme.colors.interactiveActive|通用激活交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/M2Q9sZSNRCmhWPwppzqWHg/zh-cn_image_0000002838523703.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBBF37A5DB4FE18CC8662AFD736ABD0ECE7E5EF101FF924DAD4D3A12C97D662F)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Tln4_W3BRyKmbY4ZOO-VXw/zh-cn_image_0000002810523802.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F9B05D8317D30E9FD176C99EB0E1D24D6638955821A54B7217B9312F17DCB64)|
|theme.colors.interactiveSelect|通用选择交互式颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/jUQQFPbjRKagwnuFJNfPHA/zh-cn_image_0000002838483741.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF5FF92781706D40DB799BC2EA01702A50F01B24288FFF82506C7213FF631F34)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Hu6tYm02RcelJ5oz8_mFEQ/zh-cn_image_0000002810363814.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A81987CE05EEBE61E3394FFBBD9A034BF09D936B8366531DF8A66842B45AEF8)|
|theme.colors.interactiveClick|通用点击交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/hJRv1faCSTGk5DJ85V2sUw/zh-cn_image_0000002810363820.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A71FD357DA90FCD9966FEB01CE06980B967FC2E09710D5C8B115F109D9CD45FC)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/KX5gNrGmTlaUGpyJGuXUGw/zh-cn_image_0000002838523717.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=E81110B9FF2781B75322B34C2285D9CDEAD4D94B20124AA520B7E1781757737A)|

各个token色值可影响的组件可参考[Colors](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#colors)接口说明。

