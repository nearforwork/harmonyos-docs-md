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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/lA_s51xdT3a_gDa9aF5oFA/zh-cn_image_0000002812584948.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=954AE08DDFF657EF48AFC52BB9B73D7CAC116F261B34AF0D03CA4D4E2FC56D3D)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/_1xlN8gmT_u3XFCDipNxDQ/zh-cn_image_0000002812744950.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=942DF1553032584B041F7EB825AC93AC376E13E219EED432C4606E444BCF01BB)

## 设置应用页面局部深浅色

通过[WithTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-with-theme)可以设置三种颜色模式，跟随系统模式，浅色模式和深色模式。

在WithTheme的作用范围内，组件的样式资源值会根据指定的模式，读取对应的深浅色模式系统和应用资源值。这意味着，在WithTheme作用范围内，组件的配色会根据所指定的深浅模式进行调整。

如下面的示例所示，通过WithTheme({ colorMode: ThemeColorMode.DARK })，可以将作用范围内的组件设置为深色模式。

设置局部深浅色时，需要添加dark.json资源文件，深浅色模式才会生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/KRO8cOdeQhOP_0h3mXSSJw/zh-cn_image_0000002840744795.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA7235782737BC1D1D17C7861573398CAFC31D7C99A49C61FB9EC1D7B8DCF100)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/fVmjI5xbRQ6HznBsrEZErw/zh-cn_image_0000002840624803.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=1110E2BC1BE67D27F5420E32A57DA77AEC228196FB0DD6E50A3AA447B583F005)

## 系统缺省token色值

|Token|场景类别|Light|说明|Dark|说明|
|:-----------------------------------------|:------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|theme.colors.brand|品牌色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/wWM8j3ILQjqH9FX8Mo4QXQ/zh-cn_image_0000002812584950.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BBE5FEC9DB9BD348418EA923A780E0D4BD7D669B5A944911932424498226F6C)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/0A_2g1xDTMiIZS964bPWaQ/zh-cn_image_0000002812744952.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=02816F547A323634FAE984C488C411132CA4BCF58EB033074725FA7C75D50108)|
|theme.colors.warning|一级警示色|#ffe84026|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/g8mg1OBUT8qKapQpoXo3kA/zh-cn_image_0000002840744797.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB579C3856EF55A995078D9309CC427D70FF9DADC0A0EB344D626692EA718964)|#ffd94838|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/ZSooMRquQB-33j0aPglIwA/zh-cn_image_0000002840624805.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AE24F49C55792B05E5173B929AB8333103DACC68034BE4C78C6529E2DC3F47C)|
|theme.colors.alert|二级警示色|#ffed6f21|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/9FAVjFrWQ-6QvvaP1XFDtA/zh-cn_image_0000002812584952.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=3938305589AAB522A11FB7D5D12E0343E0CC42E6FB89632F1BF0AC019C3BE891)|#ffdb6b42|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/CHMxPtAPS-C9z0rGMqgyWQ/zh-cn_image_0000002812744954.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F81B3A3BE41C754276806C8DB618FA0522242E84B5E8F507E6B39697185BAA8C)|
|theme.colors.confirm|确认色|#ff64bb5c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/XjV6ecr4Qou8l1JNw38sbg/zh-cn_image_0000002840744799.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=60A2657E85F0A8DE5AABBDE5E267C5940DC64EE6A078B9B3DCCB273B3E6D569B)|#ff5be854|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/_42le9vASqm4Zv_oBDoskg/zh-cn_image_0000002840624807.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD8CECCAAEFE8729BF21468B3420853A796334B301CED2A72AD4A56EF972DDF1)|
|theme.colors.fontPrimary|一级文本|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/3rLOXWLiTqeuc1UTcBJ7Aw/zh-cn_image_0000002812584954.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F13B6778906637C93E62E851C8400C486705A920580421D8E91D1644E95D48A7)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/6biuwbWeTOq1P1uPc62NAg/zh-cn_image_0000002812744956.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4CA677EFA671737F90BE70BA780128828BB4559E654D555BD9832724F3195BD)|
|theme.colors.fontSecondary|二级文本|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/hBtByCSSSTGmvpZ7P55gDQ/zh-cn_image_0000002840744801.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B6AEE1BA91A5EAC92964885BCFAE5DDC1C800BBDA74FE560F3C211A197480B7)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/9D8EHRvvQJWzxH1V2Dr6Yg/zh-cn_image_0000002840624809.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC388993C11C02B5C95FBF9800413CC76A7D4B2BF5691C8F655BB2B5A5D14516)|
|theme.colors.fontTertiary|三级文本|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/ye4PV6vRSlG3z2OgyVOmow/zh-cn_image_0000002812584956.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E0848D132481D22DBFF5E3DC0BB4F87FE34CDEFEB3E0FE7C6F29D6F97217E8F)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/kJelHMjRT3ey49u1F1eLCg/zh-cn_image_0000002812744958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F86F5FFEBCCCA0C662965EC932A476E24CA083D26A8ADBF3AC3FCDB720655666)|
|theme.colors.fontFourth|四级文本|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/gABwh2odTlmvDmN5S241ug/zh-cn_image_0000002840744803.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8135DF111100966C1108F3108203E5ADD67EFB7262E6945250A7302773BB936F)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/FunYCWbiSM-_hmJNaGExUg/zh-cn_image_0000002840624811.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A09F503E7FE598042FABDA9A7DEC6F04B16F8ECBCD7052134B28880D9026921)|
|theme.colors.fontEmphasize|高亮文本|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/p8cd5p8iSnau437tdtQCmA/zh-cn_image_0000002812584950.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEB4B74C2199737FEBB80DA4FDE422B9799D9AF6E7D6750426395602BB2877BE)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/HeHwiUOTS3SOoKiuuJ6ZEg/zh-cn_image_0000002812744952.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=A42C06E02A62060C1854D5C900EB33032B32FA09DC684173631AD67672684DF8)|
|theme.colors.fontOnPrimary|一级文本反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/mnC7HlbQTp2Ppb5NWM6tMA/zh-cn_image_0000002812584958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFA2D97D9E3C3135A9182288EDF8AEAE260117169AA18D3D42E26D248675E86E)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/KJwbDguJTWWIZxagubchhw/zh-cn_image_0000002812744960.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DDC284ADD731C472B21DC673BE48BC91AA1EE2984BF487E68F20EDD27895CD3)|
|theme.colors.fontOnSecondary|二级文本反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/gjXJUd48RZy3BTKvvQjf8w/zh-cn_image_0000002840624809.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FABA4D60EA8152CF34D6515B53AE1E3D280C1BCCC419DEC0CFC75A6E73497BAE)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/0RaM8lLrTlmEkzw9FOhuTw/zh-cn_image_0000002840744801.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=866D22D6B4CDEBFD55995D145F8650B7FF354FBCA7C7FAB8FBAC582894CE86D6)|
|theme.colors.fontOnTertiary|三级文本反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/VEjFRfMlTZ2JBDixrA4r6Q/zh-cn_image_0000002812744958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=87EA9D1FEDBE7FA0BC4D4843A59E13769AFA0CB911F63961CF7E2CEC1ED8E9AF)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/etAERp81RkC7oSLcxg2aFQ/zh-cn_image_0000002812584956.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CCF4E895F6D20ED3F1EA42933562ABADAEF100B36A9E1622E307FB10FECFFC7)|
|theme.colors.fontOnFourth|四级文本反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/3H54NVtvTvGK92KneIxOaA/zh-cn_image_0000002840624811.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AD5FAE3D02970908E07D0950BE4728F8E4A2F9949316D759672BAB641572225)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/XDsib3yfQUaqe6R9mgwJFA/zh-cn_image_0000002840744803.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1B0D757CFB7ABC94CB720315B0998BB0031DEE8B1B63A58E10092C568E2C50D)|
|theme.colors.iconPrimary|一级图标|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/x9U1kOp8QpeSLfATj9697Q/zh-cn_image_0000002812584954.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD6E4B5C6E7C996DB8FFA1CA23DB4F40238DA58416DAB6742F1B4AFC9CA247BB)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/4bJzDoBAS1u_kQFZ8KHy3g/zh-cn_image_0000002812744956.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9CABB0FE8CFC2D48F137B09DB8F06E5870A7F648ACBBFEF5222F909868B4F28)|
|theme.colors.iconSecondary|二级图标|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/aSxCu9GdRU--bC4gzIQGfA/zh-cn_image_0000002840744801.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8FBA8AEBFEB591648E8AA70CE8CA55E87AD5002773D2D20B7423370D62914AD)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/JuPDUtOzQNuhLpJaRcgxtQ/zh-cn_image_0000002840624809.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CE0B083A0B98B836E7695C497DC49F132D7D4509A15E291CA79CA84D818D04A)|
|theme.colors.iconTertiary|三级图标|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/o0EFUNU8TbWhM3Jb_o8YrA/zh-cn_image_0000002812584956.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=892D9E6B3D7F98BE8E95EEF5256CDAB30D0219CF0454F4F01F58816BB5E9B489)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/7JkjQQ5FTeCiTL4NdYMJqQ/zh-cn_image_0000002812744958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FC81A3AB07F155362F1E787ED91EFA3A2829F6E68908C0ABD1A0434DC7658A0)|
|theme.colors.iconFourth|四级图标|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/FAVQ9ocUQlqOLFj_hBgC4w/zh-cn_image_0000002840744803.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C39CD92801ED3121C856ACAFF468657EAA86B3A9FB2E3AF30A8971CD3826AE7)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/LvBW6yqdQjql-L2jw4MfjA/zh-cn_image_0000002840624811.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=E366ECDA83C6B0E3467EC4366E9123D54A4C583D6DA700893AAB9415D4BDE0F2)|
|theme.colors.iconEmphasize|高亮图标|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/jrDN3lMKSoO2LjUBgR6MUA/zh-cn_image_0000002812584950.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5327A6D60B7423212AC888E56C607ECFD6CFA9A7631612E6EE56DBD866BC4FEF)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/Zpbr8XftT_-8jqjR6QDTBg/zh-cn_image_0000002812744952.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=B45DDABCB65525493012D2E9D71C96C1448AB5B6D9984F346EE699908172D2B3)|
|theme.colors.iconSubEmphasize|高亮辅助图标|#660a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/-fOFqB6zRhSrTcckhN4qVg/zh-cn_image_0000002840744805.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=67383FABE6D5DA7E94DF6C42F6F9CC133B1E3BA3E23E30AAE13428D659C7365C)|#66317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/Asoft13SR9KnkByVeDzrrw/zh-cn_image_0000002840624813.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=B88C1622B089BD5A906095BED681CA5CE290CBD858951D77A4E23E3E7BD7F63C)|
|theme.colors.iconOnPrimary|一级图标反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/nKvwTuGxRMW11TSaT6_0LQ/zh-cn_image_0000002812584958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=98962F248D6527722CB8D58552B95160E6710A3C78BD7242DA1BD39F1E4EDA70)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/-L1SJnATRte-olP37w-kBg/zh-cn_image_0000002812744960.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CE2711BE718A84AD578B866DE4ACB5CAAA017FF3EF10C7447FF89942330EF95)|
|theme.colors.iconOnSecondary|二级图标反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/-gcPWJ8iRnOxPdzfpYUaSg/zh-cn_image_0000002840624809.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABEF326F63440843B0D3FE0808EDB2AF876281E6E86D993F1580C0DCF86C2252)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/O7NUEpZFSji-KTOICCAaKg/zh-cn_image_0000002840744801.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ACC0A37D86AD916B90C08954E4FFB49160230B49BDCC3E7295A5BC492157794)|
|theme.colors.iconOnTertiary|三级图标反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/5-636j6FTDG7ohnb1cLpBA/zh-cn_image_0000002812744958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=614C0C6C47403A0BA87EB9DAF916057889FF260099C03C9AB0B4C9CB8786AA70)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/Z1LA01WDSoq3BvpWsT9x5g/zh-cn_image_0000002812584956.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF09EC878282AB7586E4BBB301C892858B3769A91BBEA5DAACB9DC03336814CB)|
|theme.colors.iconOnFourth|四级图标反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/17AZ7DzNRV2T7nmeEHeYVw/zh-cn_image_0000002840624811.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=99241628131B297206210AC49922F9B712FD5EED057D2BD1AAC795480C42932B)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/Eu0LqQPpQJKOEmwQbN0rZA/zh-cn_image_0000002840744803.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=751103714301F7F8805260C3BBE22E9F70257B1BC168921CDC8742E31800FDBA)|
|theme.colors.backgroundPrimary|一级背景（实色/不透明色）|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/0m7YiY1TR6yIlcu42kaO8w/zh-cn_image_0000002812584958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=49A3A4B04F32D3A60B1AED1770B585F6FC002A9C1C43F45AB498CD14DAEDE2F7)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/5JFDWTB0RmKT2oG2qGxo2Q/zh-cn_image_0000002812584960.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FD9CFA7D430AB09CB60A55A4D026090DB423D4835C33684581780FD359C37BC)|
|theme.colors.backgroundSecondary|二级背景（实色/不透明色）|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/E7h6i8EmQZaFP97AOogiHg/zh-cn_image_0000002812744962.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB6854D24641649BF7A154546D8DA31C8A2D62CE983581316222EE3E8EC71B60)|#ff191a1c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/aEY9j1vZTMyqKRsTeroI4A/zh-cn_image_0000002840744807.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=6547D7D289F0B16EDED72F84609DF9C1560D33E591CFD179A589F701A9E40EE2)|
|theme.colors.backgroundTertiary|三级背景（实色/不透明色）|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/FIH4yXy6Qz-iFOhWC0dGPA/zh-cn_image_0000002840624815.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFAE895368C5AAC43DE4B3CECD35C80C4020E2BC9497EC815B9DF9E91BF034D2)|#ff202224|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/Xz-t_SnyQfWnQI0SH4tmGg/zh-cn_image_0000002812584962.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=74385CABB016205B5C11805C22F7D587C212A268D45F1EEED2559EF703ABF50E)|
|theme.colors.backgroundFourth|四级背景（实色/不透明色）|#ffd1d1d6|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/YeUehm29SkGcJVDd3qOZSQ/zh-cn_image_0000002812744964.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=331E66AEB59B6AF72F58AF281791AD2C78B06821BBA0A37C6D3DAD9629A89831)|#ff2e3033|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/lcow_s4jQFuUPzNpfKlQZg/zh-cn_image_0000002840744809.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=49E1914EAC5FA5FCB5292783BAF93073D54699B880F87CEF4D0A9D19EFC03AA3)|
|theme.colors.backgroundEmphasize|高亮背景（实色/不透明色）|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/XuAUvUZ_RCSengBvsXFRSw/zh-cn_image_0000002812584950.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D3923A10829E30563C6153BB1084220FAD2ECED490726B1D70269F811A57CF5)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/d96xqibPQm21co2VpaMxqg/zh-cn_image_0000002812744952.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=90422266A9A1BDAE7B895B813C7EDD0FD4DE4F1F1C45693878F3498EDB5863B3)|
|theme.colors.compForegroundPrimary|前背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/CBvQzqqkQA2ecMM9mP6gVQ/zh-cn_image_0000002812744960.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE8BFEE948521B128B8E3EDD9E17713C275FFDFE88F345332D4E736FCD003910)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/UutrZ0BVQuWzx2DP06iUyA/zh-cn_image_0000002812584960.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=879893FD86B9D40BF31F8CF212BAB8BE697E3C6772451AB3C2A5C992B10AC90C)|
|theme.colors.compBackgroundPrimary|白色背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/PQPY79eOTxyXU9eHJumPdw/zh-cn_image_0000002812584958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=445890C5B0EE6DBCB0CC391350F797E5CBB8976576EE4C719F9E79A865D8CBD4)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/UEPo0adkQoKLaNp2clvgqg/zh-cn_image_0000002812584958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=651D6006DFA997B3A90F1A10F975A9BBB1B87C320D69A917B906CF4AAD6E5D59)|
|theme.colors.compBackgroundPrimaryTran|白色透明背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/o8dJ2m__Q3uYn73nxtMqpw/zh-cn_image_0000002812584958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=33800EE6E298E687BF81CC7A654D9B527DFA89176D31409CCC27D79CF0398020)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/UYN4yv2RT_S3jI-oOstvgA/zh-cn_image_0000002840624811.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=471481E767CC6368BB8855C3AA9B57181AEF34F2BE946E5F3BFE2982755F759A)|
|theme.colors.compBackgroundPrimaryContrary|常亮背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/2zV4hHG0TqyfynFPSdlUsQ/zh-cn_image_0000002812584958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F12FCE1850D4A72837ACF18822043F86EE64A23529EC813C282D699940EA2979)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/6vmv3iy0SRikAoRvTXXbhA/zh-cn_image_0000002812584960.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D93F40E3C9ADDF9579E3BFC92B5E1D3E307EEC4AD9F2EDF7E158DFD39DB8B8F)|
|theme.colors.compBackgroundGray|灰色背景|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/fkuzqfkDTlKYk8ThYnZLOQ/zh-cn_image_0000002812744962.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD445D157436B68D48166BF25151E6A1512F60554F2D9E08D2890C9DEB1B718B)|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/EPo8cs36SyWVS6PMJtWvJg/zh-cn_image_0000002840624815.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC4792929386C2BBE8485B8BD31FC2A5EDEDDD4CC74D6375E355165617FF3E83)|
|theme.colors.compBackgroundSecondary|二级背景|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/PKFQuzUbQH2UPQD9nA_zxg/zh-cn_image_0000002840624817.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=912257BDE8AF959BC4E3725DC121D112BE284F91BE26C16B4BE0512B92C2BE97)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/XHzpHhYPQa6pb5QTiJhETA/zh-cn_image_0000002812584964.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AE1FF96B4402396849B8A605FF31EA8C5B26B933B2D981026128E5801750475)|
|theme.colors.compBackgroundTertiary|三级背景|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/G7Y8-ScAQtKBYZCQAxgQ3g/zh-cn_image_0000002812744966.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3EDEBCE0E28B1BC93E0C7EA24AC17E6A84DA2B73E23BDD2DE48A0681742D948)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/A-7myMEDQXW8CPHqlOH-sQ/zh-cn_image_0000002840744811.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=94AB06CBE0FBDB1B843932789EFFC6CD5D13A7242810EE67342A77ABD5E85CE9)|
|theme.colors.compBackgroundEmphasize|高亮背景|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/uDa6TzJ0RjakfuvNWrYT5w/zh-cn_image_0000002812584950.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DCBC848D71BBE745F656E5D682939FA5DD54EB37CA9E2C2BCD18270BB5045C4)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/dKmBc99jQWqIkYuK_pb_5A/zh-cn_image_0000002812744952.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=70489F119731AEF1F8A3D9260E55287BFACB3533DFD85F091FBC68658C31F2F5)|
|theme.colors.compBackgroundNeutral|黑色中性高亮背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/UIfNYdeTSk6ZXaHH3SZHqA/zh-cn_image_0000002812744960.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=C53EDCA61563858D7AF85014FAAE4C33C0B8969E1CCEA2EEBFC24AF499CED964)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/9MPhOeX-SV2YZYIsAGYyPA/zh-cn_image_0000002812584958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0282E74CF60EF838723308328C5B790A3FA308454B0CDF0DEE46CB25DA16850)|
|theme.colors.compEmphasizeSecondary|20%高亮背景|#330a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/oCmw881YRdC29FZpvhm1XQ/zh-cn_image_0000002840624819.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F4B3C50FADA3E59E27EF22F5271B83EE566F6078D7D64A6FD13C56E3A3F93CF)|#33317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/5bqqL7JUSsW9vuuuD-Csgw/zh-cn_image_0000002812584966.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=391813B3C5331EFEC18CCF84278151331685368899BA9A84824E6274C5855439)|
|theme.colors.compEmphasizeTertiary|10%高亮背景|#190a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/sEVyEc1MTP22bZxfY5ZCtg/zh-cn_image_0000002812744968.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=2367551B6730563DC9E8DC8890AF64F905FCD6820F93F36FBED0DC8BFA368ECB)|#19317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/8R1BPOYvSk6AeMSNnJgygQ/zh-cn_image_0000002840744813.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=46AB5E4CF191DA9B961C14B2172DB60A009A314722C753D3874EDFC624A272C6)|
|theme.colors.compDivider|分割线颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/7jKbuaWGQxC3wnh3PrKP0g/zh-cn_image_0000002840744803.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=73D85615912FA914901146ACBA5D959009A1AD108E60BCF76F603FEE39C53CD7)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/oXylyI1YRjef17YHBMrFYA/zh-cn_image_0000002840624811.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=18C252F5834A013B4C58BD7810D7BA1C00658CF69D1A5A707856092829B65303)|
|theme.colors.compCommonContrary|通用反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Aj6okAJKQMSgd8ijr1loQg/zh-cn_image_0000002812584958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CA50A8C06F1B9AEE177C6FC64945E602E584351813F01B76D66E0393CEF9609)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/qdoAPZG7SpuMEX1ynO46ow/zh-cn_image_0000002812744960.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=C76F3E9B651EC934E0EADB35FCA5F211FACD002006027CC79248F8E33E4ABF71)|
|theme.colors.compBackgroundFocus|获焦态背景色|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/i87XIBTISR6gtWPcmZzjrQ/zh-cn_image_0000002812744962.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADF52D1B1F8E80441A4AB69F8F6EC800FA4BBD1410CF51914DE543CA74861F1D)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/Zc4qZ9I8RVKaKPXl19mbeA/zh-cn_image_0000002812744960.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAD06FCFEDEF3DAF04885AF507252457E1403A8DAC2AAE443E90A4EA4F700477)|
|theme.colors.compFocusedPrimary|获焦态一级反色|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/mdMy6w0STVauwBqaeQPJhQ/zh-cn_image_0000002812584954.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8A483CE991E7A919EEBB402F7920BD91B55E99B1525632B0BB3E62E90B34E49)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/MmRk-8MYS42E9p0moCDOXA/zh-cn_image_0000002812744956.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=513CB3A228DC79CA6FE49BBE239AD406DC292242B421278AD1C078625B8ED7DE)|
|theme.colors.compFocusedSecondary|获焦态二级反色|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/koxN_MxnS6WiBHvpEw0Ivg/zh-cn_image_0000002840744801.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=45D44C2245F16D82167AF5E3180F7CCB43AF978D209AE59B7D17C27A223908A6)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/UutV8sWATw6xViba4yg6Fg/zh-cn_image_0000002840624809.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AC77F776E3817059B88BE14CFE127E8416DEE1AEE9BA33B949D143359489FED)|
|theme.colors.compFocusedTertiary|获焦态三级反色|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/-14Ak1K6QGm-zfxuime_Wg/zh-cn_image_0000002812584956.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=091BA8E197813BD8F833D5BCBB931D36826567FB70A58684D72FB7DF87E3E274)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/MISgazYeRAy19-OIrwCqRQ/zh-cn_image_0000002812744958.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B67E570B965174690EFBAE0C4CB3F13C167DB70FFAEBAE4745A71A8F69A1C4E)|
|theme.colors.interactiveHover|通用悬停交互式颜色|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/aZekVWLpSc23bcMg-FkWyA/zh-cn_image_0000002812744966.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=267F69F30A2B0438C2588B222EB1049D0E1ABB2B44ABCB2CB8D55A667DB914F2)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/JAUmfaCDQLqwqCyv_IHahQ/zh-cn_image_0000002840744811.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD17EA23AC86F47E3C91043465FC35C22697B988E7BCA8420EAFE6CD70FE8697)|
|theme.colors.interactivePressed|通用按压交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/UZrMip1WRO2jYkg8H66hAA/zh-cn_image_0000002840624817.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=998A4CDDDF2053BC4AFE91186742778403F0829B8AD5C471CA5485FD2EE3339B)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/LAfuqyVkQAa5hzZ9sGT8aA/zh-cn_image_0000002812584964.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E4E9963C0A052A6A63C26E72236B9D9B0960C29EE366D185F9E0E25C46D09EC)|
|theme.colors.interactiveFocus|通用获焦交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/pKf49iEDTDa4R8qZTTILhw/zh-cn_image_0000002812584950.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABA6EF87E8238E92A9E37BA9C26E31BF558DDEB850EE039CB06C5AAD7C2FB43A)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/ZFTHW7TCQn2FLudVLkRS0w/zh-cn_image_0000002812744952.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1B83AB88525939BC28374731F10F51D204F65AC03AD9E9635B1A83414E6CFE8)|
|theme.colors.interactiveActive|通用激活交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/Q55t9UgVQk2PyR6p-jH8pw/zh-cn_image_0000002812584950.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7134587D614DCB1E71C4713425EADE4914F8F84D51651463DCD8D983EDEF185F)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/yXlrU4SuSzqrKnsvN6jwfA/zh-cn_image_0000002812744952.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F43FA0ADEC65EF30861EFC499387C7F6749B373433F2D2FBC8C19AB29E5C282C)|
|theme.colors.interactiveSelect|通用选择交互式颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/6FIrLPB8SZ66TkHOIJZucA/zh-cn_image_0000002840744803.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF31FF2C549BE402FA282C691B68430678E9D23744DD40337F456516FA6AA686)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/S0C7-HvHQhG2TdBdndlcSQ/zh-cn_image_0000002840624811.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1435614F83D835B93A6355443A3CD6D37599B20E4AE02D1F7FEEE2DD4FDAD9B)|
|theme.colors.interactiveClick|通用点击交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/soNGeafxQVe7rAnIl5N4xQ/zh-cn_image_0000002840624817.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F9834B711D1794D6A1E0DF5032B5FE3C32754E1D3C235058616A824DFBA2ECE)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/_tx7iNZjTnifZHZo4iJmkg/zh-cn_image_0000002812584964.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=69F203B64BC1E017DC3D3DBEBF8BEB5470A268C25510AC4D2C10AF020ADFD6C3)|

各个token色值可影响的组件可参考[Colors](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#colors)接口说明。

