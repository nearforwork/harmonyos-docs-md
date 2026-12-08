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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/GnaL57dTRpOrXl4z9rjZvA/zh-cn_image_0000002801147048.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E284DF0E3475B5A0F05DC72A7B71C9C2E900814080C269823E4846329C8B016)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/ZJCj4RAFSlGaIDcAH3SBYA/zh-cn_image_0000002829706903.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=B46E44F59E872CA4E88DC46E8FCED97BC3963A0ABBDF9661AF3AF264C3538166)

## 设置应用页面局部深浅色

通过[WithTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-with-theme)可以设置三种颜色模式，跟随系统模式，浅色模式和深色模式。

在WithTheme的作用范围内，组件的样式资源值会根据指定的模式，读取对应的深浅色模式系统和应用资源值。这意味着，在WithTheme作用范围内，组件的配色会根据所指定的深浅模式进行调整。

如下面的示例所示，通过WithTheme({ colorMode: ThemeColorMode.DARK })，可以将作用范围内的组件设置为深色模式。

设置局部深浅色时，需要添加dark.json资源文件，深浅色模式才会生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/6FVTavlYQ7eOIm5y2n0aVw/zh-cn_image_0000002829746847.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=8961820D940BA92EA8475151A547294452BD2561FB11A5BCE6B2D440628B775B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/YFyXS8syT2yujtJoCIyeog/zh-cn_image_0000002801306994.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B3BB35FC741A5BCD07748E3F5C958D5C37C3B6194728C7444E033E1534F7D26)

## 系统缺省token色值

|Token|场景类别|Light|说明|Dark|说明|
|:-----------------------------------------|:------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|theme.colors.brand|品牌色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/D0hpvLyWQXCAH8-bTXHZFw/zh-cn_image_0000002801147050.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=165E5F5F35616B62CB03C38976E611ADFFC80CF66FBC8613E6E923F41DDBE7C1)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/WJarH_6wTU6NSI3jf2gt-w/zh-cn_image_0000002829706905.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE0FE89AF9AA70B7F13F04CE5C288F8F74411440E841F5CE87704172937F0CDE)|
|theme.colors.warning|一级警示色|#ffe84026|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/zK15eMMHR3KJmefvueQ4Mw/zh-cn_image_0000002829746849.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=95717DA130456896F9B4DE814F18C1CA91ACC6B70300BF2BEC1A03E82CF314BB)|#ffd94838|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/DH2JSP0LR9uSiKu6svg2ug/zh-cn_image_0000002801306996.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CFC7FD8641E2CFDCC732ADDD2F1863424D64AAE3AF3D8E0A78AEBEF9A5909F0)|
|theme.colors.alert|二级警示色|#ffed6f21|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/xDqFH9OyTfuZFMw7cH_J4g/zh-cn_image_0000002801147052.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEDFC58E143548366356DF1404BD6C658A853EDB6A50769BF095C24BB49F991A)|#ffdb6b42|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/_Ai2SrQfTbiHme1IgnWjyw/zh-cn_image_0000002829706907.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2C548AFF51D35AF7BC2744077FD8406869779D2C1C14CC41C3BB0ADA86903A7)|
|theme.colors.confirm|确认色|#ff64bb5c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/xJcDow_ZS9-IN0Yx3R_dPg/zh-cn_image_0000002829746851.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=042AF3983490B725F895A8937076AA96404E5D0AE6BDA6AE7C19B44DA814E28E)|#ff5be854|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/6epJsPYyQTyFKiiPuqBdAg/zh-cn_image_0000002801306998.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7A3E1C1C491EF34A11DA456840CA5829B2EEC5BEE7CE899FAFFE65404783F75)|
|theme.colors.fontPrimary|一级文本|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/3pIJv0WJSp6QuZ8YblNhRg/zh-cn_image_0000002801147054.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=64AB4E48C66A4B38101BAB9AA6F90734715BB7E71DB0555E9FC064801E867B04)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/yU_xopjQRGCb9Sd2KcCUIw/zh-cn_image_0000002829706909.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A577976034EE87CC490B61E4513441DA7EEE41E0F23279C1FD5A8016CD43378)|
|theme.colors.fontSecondary|二级文本|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/mv6Lv1fdR9WoKgfZC2M7Og/zh-cn_image_0000002829746853.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=26446401BD15274980BD5BFE7E1B8AB5AD3D509F287CC11798794C9E93D03573)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/tW0yxySCQoWgOzlZiQ3EvA/zh-cn_image_0000002801307000.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BE3575E249ED65CF8B06117BBF2724E833BB7F7ADF625D5DAD4F128710C020D)|
|theme.colors.fontTertiary|三级文本|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/p0uuVnLhSP28AaDn0GNrAQ/zh-cn_image_0000002801147056.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=71D38F63E91933CED4C4F287FB213D5EAE577F0467EC6E8052A1DEDDE3AD223D)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/-kHN6CX0SbGa1Axl2AtCAQ/zh-cn_image_0000002829706911.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C1665621944D8AAFE15D740A90890742027B7104E8734EFF3AB4CC28E0453AB)|
|theme.colors.fontFourth|四级文本|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/neOJCx7URtaKX4Iz5nly8w/zh-cn_image_0000002829746855.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4878EF4B8A55668F3FB00F2EF33A0F983FD74F0E1D9D19BEFDCD76BCCEF693B)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/kSXvqoUoSZerNrzPcIG9Wg/zh-cn_image_0000002801307002.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=2994A91085B25077779895EE37AD649E355A6BBB91095986A11EFBB156735D42)|
|theme.colors.fontEmphasize|高亮文本|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/1RdIBmcsQoy3I669vSbUjA/zh-cn_image_0000002801147050.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F9B9E1818EDC31A8FDA6FC85422F0DB2911D8F08F986AB0D1694767E35BAEB7)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/kbOHV8NHSlqqmgjItt3pSg/zh-cn_image_0000002829706905.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=356D67ECFB68E98DE0389C2FAFDC3CC7773A4C092DAC841F699C4F0E3C27DC97)|
|theme.colors.fontOnPrimary|一级文本反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/x_SBCIpfQQSibnvceGp7og/zh-cn_image_0000002801147058.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=485597A712D9F319042260AA9EA41E1241411F262C45FDCAB5AC97844A74207C)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/WQGqJ0pCQQ-E6gViYAdMNw/zh-cn_image_0000002829706913.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=83C5A8F0BD1E4D052C1DFF4921057A9B59A6A83CBB58D657AC30541CF2984E2B)|
|theme.colors.fontOnSecondary|二级文本反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/58v8G5-HRkOiit7TTSL3OA/zh-cn_image_0000002801307000.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD98D654ADC8F631BE764F8FBD8C96BA580DB0DDCB4274FDAC6FEEA752B7B43D)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/G6GUeYrgQuiXNy9IJN48Qw/zh-cn_image_0000002829746853.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8A8BE03D0EA992C9B9124550108EB4B3F20DAF97E4D25FDDC6D8245FD4BFA56)|
|theme.colors.fontOnTertiary|三级文本反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/FlcgnIlATJ-dd6agnhveFQ/zh-cn_image_0000002829706911.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=11E3F64816D64B3D762CEAE3E2B85C885E9B6C45668A779E17D08F1DE04419ED)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/W5HuP1D8QW2mJrdl9T2eiQ/zh-cn_image_0000002801147056.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=25E988E5A3C23FBD7A4F78C8B6A040B7147F1F8DAB444F66FF325CBB1DA364E7)|
|theme.colors.fontOnFourth|四级文本反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/dOxUObhaROGBPmcLr6dPyg/zh-cn_image_0000002801307002.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=92979D900F8DE6085302BC717677F8A22C917AC651975293758681B97882ACD4)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/fb287ZEsS8GIhazogIJl1w/zh-cn_image_0000002829746855.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=1988803FA46ACA9FA1F8BE01505AA2547C4061B6C4C7BC8B78A98C5B9B3E6F54)|
|theme.colors.iconPrimary|一级图标|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/YguBdQr7QI2HS2pRGUcU_A/zh-cn_image_0000002801147054.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=B04CDCDEDBB4FAB15200FB4D9F66861957CC01684B3984829B4D9BD84942C2E2)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/sBGmoN0eQkegMbUwC3oI5Q/zh-cn_image_0000002829706909.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=862A0927BFE3F69C2DC2DBD8B7F6454F0AAED92F3A3EE5FF0820897BF47293D1)|
|theme.colors.iconSecondary|二级图标|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Y57JY8xwTD6jClXFY0PbeQ/zh-cn_image_0000002829746853.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=52ECED6466900CF88C783F46D1ED372E2C8E6B382F368547A996A4CB55C32447)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/JcJ-DkhrTKKaxOemls9HwQ/zh-cn_image_0000002801307000.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EA8B18629DC718A77D3416969F25B5376AE59F98B9C775CBCD95866A2F5192D)|
|theme.colors.iconTertiary|三级图标|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/v2Sq0QX-R5iKlcNGBlBgfg/zh-cn_image_0000002801147056.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE81EAFAFF9D797B91D319F92A2882A54EE5B8C9FBDCFC159A0474831DBEA8F8)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/H9YAxqhuSISIp-3vJCfeDA/zh-cn_image_0000002829706911.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=900B5ED57BB52641B8BDC4E61385B9A6983CDB140153F7F775B1E283BC238BE8)|
|theme.colors.iconFourth|四级图标|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/1AhH3_HpTRyWNw9rkG8C_g/zh-cn_image_0000002829746855.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=78478E02AE3F6BEFD938CCB3E091A06829582B1690148F5A4E9D4C1AA91238B8)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/_SuCM_JkSYGM-4xC7mHQ7w/zh-cn_image_0000002801307002.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=87A73C05BF6208B20836CC7C92B8EEB4CF53D1EC9A4DBEE8ECFF336720FFE934)|
|theme.colors.iconEmphasize|高亮图标|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/l1pIQmM4TOOgiam0NVEWIA/zh-cn_image_0000002801147050.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=99F43182884822F4B8173C2594906D62F019AD88D12D58FDD0E74388D0689DE2)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/y2QjAVQbTuq7RKP_qsW9Hw/zh-cn_image_0000002829706905.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=A663FAEFCA497ADD0E5F9F74F44550832AA6ADE35559C55DD328559A94B0EA98)|
|theme.colors.iconSubEmphasize|高亮辅助图标|#660a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/u2IJeg0kQD6LS2YamWwINg/zh-cn_image_0000002829746857.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=A06968E9CE1BCB8A51F6212F48A46470F52F11D2EB87AA2B9B60F84A095DAE27)|#66317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/DqZBLCJGRKmNK52KwPIYGw/zh-cn_image_0000002801307004.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=741E6F3F1F4B0622AF777FFD591C2033671C1D772269F1E2EF4893B3284D02C0)|
|theme.colors.iconOnPrimary|一级图标反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/g-sUv1ugTgGPD6gA5__e5w/zh-cn_image_0000002801147058.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AAABA29B4F62FB6C173C07BFE6BC3D864AEE45F03EEB20EC83364A6BAF80313)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/aIWQ39w5QkizfZFE4uRSCQ/zh-cn_image_0000002829706913.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA6CD93A9438A94877F8B88621262A78F92C429D77C36F5DF5E640C5C6BE209E)|
|theme.colors.iconOnSecondary|二级图标反色|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/ssnIMgVqS6qMP4vxi0GuDg/zh-cn_image_0000002801307000.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4F23F862111CB93BE4F072FEB8F4FCB0565DD32A20838E97D91ACD521DFB017)|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/aSdEUb0KRPywJZkLkYa04Q/zh-cn_image_0000002829746853.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=90E303688556843E970F903EF604D52CA7D4CD3E1389FAD39EF57483B89ECA49)|
|theme.colors.iconOnTertiary|三级图标反色|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/AcFB7AUiQXuj7KnG-zoAcg/zh-cn_image_0000002829706911.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=35E37EBC963E5A1C79510D5B860E35328B26E979C263F438151484DF84B082A5)|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/YLTUPn06Tt2MvCFACV4kog/zh-cn_image_0000002801147056.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=82AF947607E9B4220F163C1E16B94940DD3B88A1E9E57867EBB27CA1E0747B46)|
|theme.colors.iconOnFourth|四级图标反色|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/c3ylkVOYR_e2p8WCVHlaXQ/zh-cn_image_0000002801307002.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=4028D5A28FE02667526A8AF39487B0B1BDC8623B95CFA9965A5383F5848C502B)|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/TQCyga7XSaCXwrzV_YGDQA/zh-cn_image_0000002829746855.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=7107E10D71D60FED100E3C13C9FAD0D7F1D4D7720BF1BF56C22BB443A28B5D5A)|
|theme.colors.backgroundPrimary|一级背景（实色/不透明色）|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/AnS3dFaxS3CawPUWhDsWdQ/zh-cn_image_0000002801147058.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE600C876E1B2CF4B128CA127A10D0B7BE2DA049D5EBC3775D407AE057F64FD8)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/LJTv5FazRHyJlXM2xnYCUw/zh-cn_image_0000002801147060.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA7AE9C2B326EE9EEF0716E74D38A761F62CC6472038DF6CEF0EBA40F2767F53)|
|theme.colors.backgroundSecondary|二级背景（实色/不透明色）|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/KQvWx8DjQ6iehzmSdcJLbA/zh-cn_image_0000002829706915.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=B734D22398C56A9C42B0FEE21856230F183F3B9D4CF152B423EA6025F5B18BFE)|#ff191a1c|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/r3AnAQPcToap7cPEtcHNcQ/zh-cn_image_0000002829746859.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=547A34099BA912059627CDE09143B53CF91FF87836C1A5E14C2A57A91C5C4810)|
|theme.colors.backgroundTertiary|三级背景（实色/不透明色）|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/jt8zc8J1SQeRf_zTjHTe2g/zh-cn_image_0000002801307006.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=5844C632F5D710E444244B71BAFE80333E8D71EEBF04E4988441A91A9D994963)|#ff202224|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/_5kwKBE8TcqWbNoclsN03w/zh-cn_image_0000002801147062.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=5169F8950DB36F87F3605788F64092B186911418E86CBF34F21B3A9040498A3C)|
|theme.colors.backgroundFourth|四级背景（实色/不透明色）|#ffd1d1d6|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/4Xtjl7ZTShCnZP5gvPqvOg/zh-cn_image_0000002829706919.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=308B0FBE65AAAA4536798412974E3454222CF3F5DF3C71C89EF9752A15900083)|#ff2e3033|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/9EBj-EJjSvOnvAbVmw8eVw/zh-cn_image_0000002829746861.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=B769F06F53A9A214D7D72561429ECDE5E259DD7B42F0233F2A9465FE7C28184E)|
|theme.colors.backgroundEmphasize|高亮背景（实色/不透明色）|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/xcsoRyOxSvynf02zlK45kg/zh-cn_image_0000002801147050.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=26E06F2FE4E4B6F9A81AA34BB4FAD3028CECC8FD4789CD4773BE6F8578B3D0E8)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/pe3rZP1JSuShDealv5YFRg/zh-cn_image_0000002829706905.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=0610D407FF629E64C713F86B35812004B21E1C28A96CF4CE248E7E9F3E41AFD6)|
|theme.colors.compForegroundPrimary|前背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/yI2RIO7NSQakW-b0wKp42A/zh-cn_image_0000002829706913.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=C90DF6C16AE25A565EEBE96066B5B2399C2336C3270BD68B4DB8DF71F6FA7AAB)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/2GWw6wlXSzOj_HXUuGXzGA/zh-cn_image_0000002801147060.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=42FEC933BF4ACFB20C1B383C9AA2F444A171EBE277E8E921515C3709A652C6C5)|
|theme.colors.compBackgroundPrimary|白色背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/Pne6MWpDRqqRfMtXTngu1A/zh-cn_image_0000002801147058.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECD72EEB671A6880A3D330CC1FB6E9205713A61205E72BEE2CD9C35375050F20)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/YoJl_RoySUKdIzP6oH7hdQ/zh-cn_image_0000002801147058.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE42BE4289654170A78CAE3D3E3E89C582F6379D73910C7B1AA85872AFA3D293)|
|theme.colors.compBackgroundPrimaryTran|白色透明背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/bRW9qZX9Skq0RRVFHsO0kg/zh-cn_image_0000002801147058.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A8453411932CA22064CE8A1FCD9535F35E779FDC966CD56A4C5325752A2DD41)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/VH0rNHSsTSiRHvqloFMNeg/zh-cn_image_0000002801307002.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=42FE363042F0131BE626B554CC53A27058473F0F15973FECA82958EBCC9593B7)|
|theme.colors.compBackgroundPrimaryContrary|常亮背景|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/mnXq9Hj7QJe9fry_Hi5pOg/zh-cn_image_0000002801147058.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADC581FED4BB15F526A938D49899E28A9D2D1CC41C8A150DC776C00CD421D166)|#ffe5e5e5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/1LOP150rQaS3TEA6qyUAuw/zh-cn_image_0000002801147060.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=760AE6AEB0B673E4EECB05D8E37823FF097DD9AEBEF1ACE6A7AB2C4A642CE868)|
|theme.colors.compBackgroundGray|灰色背景|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/uQpInSNESpi5LX4Sz0P23A/zh-cn_image_0000002829706915.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D1F713E520DB97E99FAE5A52E7024CBE3043DF66262B1F26785B95BA38B01FE)|#ffe5e5ea|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/BoZ1gt0IR0mzfG2FE0pifg/zh-cn_image_0000002801307006.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4271ECACE12848CE245F4C93C5B9829FD90E563EAC2820C8FAFD09E1E70E1C5)|
|theme.colors.compBackgroundSecondary|二级背景|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/u_NdkpcNQxyhzw3qO10jcQ/zh-cn_image_0000002801307008.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=A00348E04F6DB75F74285228D9DBC6E6A51254E1487BDCA25AAFFB92F0231019)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/AW211JLDTOal7X9AppxwpA/zh-cn_image_0000002801147064.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=303CCC9E655F4D6B6C2C9170907C137A273F517E7957740744402902741D7FCF)|
|theme.colors.compBackgroundTertiary|三级背景|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/yWP6Qsi1RXCq0FIW7PI5uQ/zh-cn_image_0000002829706921.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A8C53BD24AC690B9458A59D0808D5C12DF48B8E45C30C440E5D276678A8CAF7)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/s1_XdejdTg6C8QL-lmsIZg/zh-cn_image_0000002829746863.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DD96B9D9B9BFDA1E755665975894EAB8FBC2F5EEBB0C2C502CE93DADC463E31)|
|theme.colors.compBackgroundEmphasize|高亮背景|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/Kgeh-nJfTZey7FI6fYXlcA/zh-cn_image_0000002801147050.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B470EA1A8AD23B109D013BD50043D20DFADACF5F56065697906037C969CF86D)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/66t-JOuBSMieP9NN8u6cHQ/zh-cn_image_0000002829706905.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=80EBED8DBE28429A9C1389CDF827C6A900EB1CD012DA08938680912A96D4D851)|
|theme.colors.compBackgroundNeutral|黑色中性高亮背景|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/R88St9_PTHa4RPFACDMVlw/zh-cn_image_0000002829706913.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=991CB2EFA46814664C0126C5E26B8E63FB4A7301481FA8E5112B631FB6A8C408)|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/tfSGe9n-REi0hwiNlgQz8w/zh-cn_image_0000002801147058.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=9348B42CBE0E16B5A6CFE79D04D33985DE1A0AB6C0D3B5F7B321BEECAD99C61A)|
|theme.colors.compEmphasizeSecondary|20%高亮背景|#330a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/KVauzUojQCyYuY4UAIdqfA/zh-cn_image_0000002801307010.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A4BF736A126CF31948945A971859D88A1F687D057B753D927FCBAC737345D01)|#33317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/AwwdBERdQgK5Or9vxnYYOQ/zh-cn_image_0000002801147066.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=737E544C032A01405B6ED8A992D70432B45688E5BB764A84D3A40D884534AF80)|
|theme.colors.compEmphasizeTertiary|10%高亮背景|#190a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/hCqTL04ISNO49d4XlKUmHg/zh-cn_image_0000002829706923.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=F219BB9FA3C1D6E4E7F7CAC9F6894449D1334CFD02D14039A4591D75624B13D2)|#19317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/ZdHm000YQU-VjkeUMl5QWA/zh-cn_image_0000002829746865.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F2D066DC3DC5C3D22CC82B52FD5CD43BBA531F7BAA942B39AC33F041DE332A5)|
|theme.colors.compDivider|分割线颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/v2vXBTScSBSu2UqzaEKSRQ/zh-cn_image_0000002829746855.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1491E0EF5ECD90886A43B20A76AA2DB6AA2ED018EF9557C203F3C6258097FF8)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/i-oVoNVgT2acuyLgoaoJng/zh-cn_image_0000002801307002.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=9895AE657D0D14D9BF261A7208B8A9421DB1628AD154FD43EEFBCBC879E063DF)|
|theme.colors.compCommonContrary|通用反色|#ffffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Cu3zbulMR7-DUhqKdw9Cxg/zh-cn_image_0000002801147058.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBFB1038D7FE5B5F2E76D5EACE00770B2B8492E25BF93BF77052A3A909B40BB4)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/xFlxVXJHQx6XMAmQ2n1J6Q/zh-cn_image_0000002829706913.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A2BC3AC537665056C8CD9EA66AD149A3F2D54E434F902E650D2196C46DE993D)|
|theme.colors.compBackgroundFocus|获焦态背景色|#fff1f3f5|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/2i2WjNk8Sh6DBaj7T-zJaw/zh-cn_image_0000002829706915.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=F20C013101FBB9FDF5723F6655AF7ABF5611BAE2538187831E4B6F823FE8E855)|#ff000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/pKLZxJRtQW2oaFmkIrla7w/zh-cn_image_0000002829706913.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=49F841633A5CBA99AEF0A47F631CC060EC3E0FB6DC4623F09A17D9898F6FD977)|
|theme.colors.compFocusedPrimary|获焦态一级反色|#e5000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/CwtL1SgnRoGX0nFiC6U0jA/zh-cn_image_0000002801147054.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=C433CE90E8549A868E3417877841503ADCEE1F48AF7974EB7761EA838E9FD007)|#e5ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/FaUVH2YDQPKQhgABACXByA/zh-cn_image_0000002829706909.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C88CAE5F361D4F89BA08ABD69546D67C607DB31CE248585DC080829B23AE212)|
|theme.colors.compFocusedSecondary|获焦态二级反色|#99000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/639hP02WTdyFY4S69A6Esg/zh-cn_image_0000002829746853.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A47BC46315D1BFF3FD5FA3747CA2E0D3F18DCFC728424F05D2D69D59DD6D3B)|#99ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/NYt5rt-eSgmUj59Hu8ujHw/zh-cn_image_0000002801307000.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=407E92C5DAB46FDD03BAD7C93896E467FD192819F4BFF39367BFC30597ACE7C0)|
|theme.colors.compFocusedTertiary|获焦态三级反色|#66000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/j1gJ84LFQD2O5N5rnF42cA/zh-cn_image_0000002801147056.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFB12A66E60768419AD3892AEAE3983239A7D5571A40088A5C5323525A6A7EF7)|#66ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/IxBJEb7UQv6-g7zuuBPb6g/zh-cn_image_0000002829706911.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=01074230501DDEDE3FAE91D62E1A7EAD01E8409FC94CE8F9FB336BC12EBD2C54)|
|theme.colors.interactiveHover|通用悬停交互式颜色|#0c000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/QJfDT8TnSImFgY-XRKgJtQ/zh-cn_image_0000002829706921.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=D009DF0CE341FB7F590DE6C2C68681A00427177AD45610BD391928F37C39DCEB)|#0cffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/rx6jzjwfQL-GHlOvlerchw/zh-cn_image_0000002829746863.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBA3A954760C467FEA002DF8283E8D4B80CED40C2EE34D96FFD76DC25DA14F2F)|
|theme.colors.interactivePressed|通用按压交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/_ONtxFwDSre6l-qg-UwlnQ/zh-cn_image_0000002801307008.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=E43E2B77113EBC5CDB5964E5DB858D30F5FA090B13B178909EDF55B80E5F63E6)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/qlxSLefERbyxJryLYR0EVg/zh-cn_image_0000002801147064.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECAC3A8B9ADB2679B16F0D537B2AC0BD640C18B3D25FCA09AF5E8AE1557D4419)|
|theme.colors.interactiveFocus|通用获焦交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/AvgAePklRmO6vUQWagusBw/zh-cn_image_0000002801147050.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EEA11D6E23D56B8E7D84DC13114A0A0DC5672F51CC095D5F3C64E3E56D799E2)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/I-HgM9i1R0Kv1Fv7pZfdLw/zh-cn_image_0000002829706905.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=28D8901EF81381C4FA67600CCBD4F1104C684A79C7430E027E42DEEF30C93028)|
|theme.colors.interactiveActive|通用激活交互式颜色|#ff0a59f7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/mPjXGBJxQj6-chDbN2Lx_w/zh-cn_image_0000002801147050.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7307A1FB7E147F75986AB118925CFCC060B5055CF48926B33367980CEBEB4ED)|#ff317af7|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/lNkc2hMmQ0Kxa3pXCmtmYw/zh-cn_image_0000002829706905.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=9057DD149331C45D6258951DB59484BB1D955AB9491B8544ED734D2DDA9CB1E6)|
|theme.colors.interactiveSelect|通用选择交互式颜色|#33000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/_ET8bD9ETg2zdJvttd68Aw/zh-cn_image_0000002829746855.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=D930DF85868C2A1A251C6B780E88C40C994FD7C317698845705F3DF42D04BD65)|#33ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/6eUkF36CTjyIF2bhIprMLQ/zh-cn_image_0000002801307002.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3AF01C2D6A714336AF0028629358F269DE99C23E1FAF52B266DC99CDA2FE517)|
|theme.colors.interactiveClick|通用点击交互式颜色|#19000000|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/svXmfdUYSyKfFDQduBv99w/zh-cn_image_0000002801307008.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9D98D2BEF563AE092C3029C46DCFAD0617A5522B3AB8FABB76BB77A1DF919C5)|#19ffffff|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/z7iaPeXcQeWTJvehUjAg3w/zh-cn_image_0000002801147064.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B04BA2F9399238843C4DBD02854C2242EAEEE95E0C2CC0FAA5485A08BD8110E)|

各个token色值可影响的组件可参考[Colors](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#colors)接口说明。

