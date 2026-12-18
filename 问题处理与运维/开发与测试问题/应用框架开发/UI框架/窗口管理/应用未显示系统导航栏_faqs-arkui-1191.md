# 应用未显示系统导航栏

## 问题现象

页面沉浸式全屏显示，不显示底部系统导航栏。

期望效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/VqF2AlErRq2Cu9ZAQVeUHw/zh-cn_image_0000002628752866.png?HW-CC-KV=V1&HW-CC-Date=20261218T030513Z&HW-CC-Expire=31536000000&HW-CC-Sign=A86A37377527C32EC2B424366D8E9672ABC40761F98A4198100104DD2008B5FC "点击放大")

实际效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/AytyJQ3kSAeXyM2GzjDCzQ/zh-cn_image_0000002658952185.png?HW-CC-KV=V1&HW-CC-Date=20261218T030513Z&HW-CC-Expire=31536000000&HW-CC-Sign=24A6BAF445E60D1AD2C292DAC708D9DB0978FAB2FD8485B694C53CA9ABCD1E42 "点击放大")

## 背景知识

* [setSpecificSystemBarEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setspecificsystembarenabled11)：在全屏主窗口下设置主窗口三键导航栏、状态栏、底部导航条的显示和隐藏。
* [setWindowSystemBarEnable](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowsystembarenable9)可设置主窗口状态栏、底部导航（根据用户设置，可表现为导航条或三键导航栏）的可见模式，状态栏和底部导航通过status控制、navigation参数无效果，使用Promise异步回调。

## 问题定位

全局搜索关键字setSpecificSystemBarEnabled和setWindowSystemBarEnable，查看页面是否通过接口设置状态栏导航栏的具体显示/隐藏状态。

* 场景一：使用setSpecificSystemBarEnabled设置导航栏隐藏。

  ```ts
  aboutToAppear(): void {
    let context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
      window.getLastWindow(context).then((lastWindow) => {
        lastWindow.setSpecificSystemBarEnabled('navigationIndicator', false); // 设置导航栏隐藏
      });
  }
  ```

* 场景二：使用setWindowSystemBarEnable设置导航栏隐藏。

  ```ts
  aboutToAppear(): void {
    let context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
      window.getLastWindow(context).then((lastWindow) => {
        lastWindow.setWindowSystemBarEnable([]); // 设置导航栏隐藏
      });
  }
  ```

## 分析结论

场景一：应用在不应该隐藏导航栏的界面，错误的使用setSpecificSystemBarEnabled方法对系统导航栏进行隐藏。

场景二：应用在不应该隐藏导航栏的界面，错误的使用setWindowSystemBarEnable方法对系统导航栏进行隐藏。

## 修改建议

* 场景一：使用setSpecificSystemBarEnabled方法设置导航条显示。

  ```screen
  import { window } from '@kit.ArkUI';
  import { common } from '@kit.AbilityKit';
  import { BusinessError } from '@kit.BasicServicesKit';

  @Entry
  @Component
  struct SituationOne {
    aboutToAppear(): void {
      let context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
      window.getLastWindow(context).then((lastWindow) => {
        lastWindow.setSpecificSystemBarEnabled('navigationIndicator', true);// 设置导航栏显示
      })
        .catch((err: BusinessError) => {
          console.error('Failed to get last window:', err);
        });
    }

    build() {
      Column() {
        Text('Hello World')
          .width('100%')
          .height('100%')
          .fontSize(30)
          .textAlign(TextAlign.Center);
      }
      .width('100%')
      .height('100%')
      .padding({ top: 20 })
      .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM]);
    }
  }
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/bA5cQvAtTMO9jwLj2srNng/zh-cn_image_0000002628592972.png?HW-CC-KV=V1&HW-CC-Date=20261218T030513Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E86FF77678E32976CA5684FC6CC6D2CD1C7224B8307ADF0CE9DC9FB5A22BF61 "点击放大")
* 场景二：使用setSpecificSystemBarEnabled方法设置导航条显示。

  ```ts
  import { window } from '@kit.ArkUI';
  import { common } from '@kit.AbilityKit';
  import { BusinessError } from '@kit.BasicServicesKit';

  @Entry
  @Component
  struct SituationTwo {
    aboutToAppear(): void {
      let context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
      window.getLastWindow(context).then((lastWindow) => {
        lastWindow.setWindowSystemBarEnable(['status', 'navigation']); // 设置导航栏显示
      })
        .catch((err: BusinessError) => {
          console.error('Failed to get last window:', err);
        });
    }

    build() {
      Column() {
        Text('Hello World')
          .width('100%')
          .height('100%')
          .fontSize(30)
          .textAlign(TextAlign.Center);
      }
      .width('100%')
      .height('100%')
      .padding({ top: 20 })
      .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM]);
    }
  }
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/hQoTIFcoT-m8XUxeS7G7cw/zh-cn_image_0000002658832227.png?HW-CC-KV=V1&HW-CC-Date=20261218T030513Z&HW-CC-Expire=31536000000&HW-CC-Sign=B400A6C11544DB1345832C83CDA7A1D61FCF39B840BE2E02E03C665E4BB73A43 "点击放大")

