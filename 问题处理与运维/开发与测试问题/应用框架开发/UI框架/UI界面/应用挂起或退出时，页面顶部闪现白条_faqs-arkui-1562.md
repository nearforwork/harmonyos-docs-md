# 应用挂起或退出时，页面顶部闪现白条

## 问题现象

应用挂起或退出时，应用页面的上方出现白色区域。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/EkuEFNtCQBK-FHDLqdcE3w/zh-cn_image_0000002628769750.png?HW-CC-KV=V1&HW-CC-Date=20261214T021106Z&HW-CC-Expire=31536000000&HW-CC-Sign=1199CE439978D5726393007A216367335C12B7EE0F6C3FD4943B30E6F2B2D873 "点击放大")

## 背景知识

* [setWindowLayoutFullScreen](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowlayoutfullscreen9)：设置主窗口或子窗口的布局是否为沉浸式布局，使用Promise异步回调。系统窗口调用不生效。
* [expandSafeArea](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-expand-safe-area#expandsafearea)：控制组件扩展其安全区域。

## 问题定位

* 排查代码中是否调用setWindowLayoutFullScreen(true)，如果没有设置沉浸式布局，只调用[setWindowSystemBarProperties](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowsystembarproperties9)方法设置窗口内状态栏来实现沉浸式效果，会导致应用在挂起或退出时，上方闪现白条。

  ```ts
  import { window } from '@kit.ArkUI';

  @Entry
  @Component
  struct ErrorPage {

    aboutToAppear(): void {
      window.getLastWindow(this.getUIContext().getHostContext(), (err, windowClass) => {
        windowClass.setWindowLayoutFullScreen(false);
        windowClass.setWindowSystemBarProperties({
          statusBarColor: '#4d000000',  // 状态栏颜色
          statusBarContentColor: '#000'
        });
      });
    }
    build() {
      Column()
        .width('100%')
        .height('100%')
        .backgroundColor('#4d000000')
        .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.BOTTOM])
    }
  }
  ```

* 查看页面组件是否配置expandSafeArea属性，没有设置会导致应用挂起或退出时，上方闪现白条。如果有配置expandSafeArea，需要参照[expandSafeArea](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-expand-safe-area#expandsafearea)文档中的说明部分排查是否生效。

## 分析结论

* 仅通过setWindowSystemBarProperties方法实现沉浸式效果，未使用setWindowLayoutFullScreen方法，导致应用挂起或退出时，顶部闪现白条。
* 组件的expandSafeArea属性未设置或不生效，导致应用挂起或退出时，顶部闪现白条。

## 修改建议

* 在进入页面或启动应用时调用[setWindowLayoutFullScreen](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowlayoutfullscreen9)方法，传入参数值true，启用沉浸式布局。

  代码如下：

  ```ts
  import { window } from '@kit.ArkUI';

  @Entry
  @Component
  struct FullScreenTest {

    aboutToAppear(): void {
      window.getLastWindow(this.getUIContext().getHostContext(), (err, windowClass) => {
        windowClass.setWindowLayoutFullScreen(true);
      });
    }
    build() {
      Column()
        .width('100%')
        .height('100%')
        .backgroundColor('#f1f3f5')
    }
  }
  ```

  效果如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/7SwW08WmTAyOlp5BMFeiUA/zh-cn_image_0000002658969071.png?HW-CC-KV=V1&HW-CC-Date=20261214T021106Z&HW-CC-Expire=31536000000&HW-CC-Sign=528CE93165BD5B7CE189D6A8DF9A64FFA5A6615CAE258B0FFA1197AA51E88E3C "点击放大")
* 页面中的组件配置[expandSafeArea](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-expand-safe-area#expandsafearea)属性，确保expandSafeArea属性生效，扩展组件的安全区域到状态栏。

  代码如下：

  ```ts
  @Entry
  @Component
  struct SafeAreaTest {

    build() {
      Column()
        .height('100%')
        .width('100%')
        .backgroundColor('#f1f3f5')
        .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
    }
  }
  ```

  效果如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/NXTKKXycRCqDN73_VFHrQg/zh-cn_image_0000002658849117.png?HW-CC-KV=V1&HW-CC-Date=20261214T021106Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E82BF9F18B97F46A6D440BF8B5D74C5720605CD9DF479E261E6BD0AFFF5BDC0 "点击放大")

