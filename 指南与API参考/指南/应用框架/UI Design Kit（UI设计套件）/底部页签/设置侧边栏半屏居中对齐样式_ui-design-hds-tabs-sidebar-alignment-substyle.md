# 设置侧边栏半屏居中对齐样式

## 场景介绍

从6.0.0(20)版本开始，新增支持设置侧边栏半屏居中对齐样式。

[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)容器组件侧边栏支持半屏居中对齐布局。横向Tabs时，若没有主动设置TabBar高度，则TabBar默认高度为48vp，纵向TabBar默认宽度为96vp，barHeight设成固定值后，TabBar无法扩展底部安全区。当safeAreaPadding不设置bottom或者bottom设置为0时，可以实现扩展安全区。

* 半屏居中对齐布局

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/IzzSV2T5RZeP03e93t2vtQ/zh-cn_image_0000002810364184.png?HW-CC-KV=V1&HW-CC-Date=20261218T083433Z&HW-CC-Expire=31536000000&HW-CC-Sign=55A5B79820FB7F0ABE1B1A85417325FF0346623FD62F4FFA726D15B72DBE9713)
* 默认横向和纵向布局

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/dyN3g558RSWlnW0exH1etQ/zh-cn_image_0000002838524081.png?HW-CC-KV=V1&HW-CC-Date=20261218T083433Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F1766E756187632C88E65DDAB306710260525D827126574C622C1F1FAC72561)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/JXZ_KY3lQ2-oKFut_ajM_w/zh-cn_image_0000002810524180.png?HW-CC-KV=V1&HW-CC-Date=20261218T083433Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FA801B38E6BCA1F3310E6F063798335A12EAB3F18A0732F247B0BD21DBE927F)

## 约束条件

1. 依赖页签位于侧边栏，vertical设置为true。

2. 页签使用BottomTabBarStyle样式。

## 开发步骤

1. 导入相关模块。

   ```typescript
   // 从6.0.2(22)版本开始，无需手动导入HdsTabsAttribute。具体请参考HdsTabs的导入模块说明。
   import { HdsTabs, ExtendBarMode, HdsTabsAttribute, HdsBarMode } from '@kit.UIDesignKit';
   ```

2. 创建Hds一级容器组件，设置HdsTabs组件的barMode样式为ExtendBarMode.HALF_SCREEN_FIXED，所有页签总高度之和为HdsTabs组件高度的四分之一，且处在二分之一屏的居中位置。

   ```TypeScript
    @Entry
    @Component
    struct Index {
      @State isVertical: boolean = false;
      @State barMode: HdsBarMode = ExtendBarMode.HALF_SCREEN_FIXED

      build() {
        Column() {
          Column() {
            Row() {
              Button('verticalChange')
                .onClick(() => {
                  this.isVertical = !this.isVertical;
                })
            }
            Row() {
              Button('HALF_SCREEN_FIXED')
                .onClick(() => {
                  this.barMode = ExtendBarMode.HALF_SCREEN_FIXED
                })
              Button('Fixed')
                .onClick(() => {
                  this.barMode = BarMode.Fixed
                })
              Button('Scrollable')
                .onClick(() => {
                  this.barMode = BarMode.Scrollable
                })
            }
          }
          .margin({ top: 20 })
          .width('100%')
          .height('20%')
          HdsTabs({ barPosition: BarPosition.End }) {
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Yellow)
            }
            .tabBar(new BottomTabBarStyle($r('sys.media.ohos_app_icon'), 'Yellow'))
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Blue)
            }
            .tabBar(new BottomTabBarStyle($r('sys.media.ohos_app_icon'), 'Blue'))
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Pink)
            }
            .tabBar(new BottomTabBarStyle($r('sys.media.ohos_app_icon'), 'Pink'))
          }
          .vertical(this.isVertical)
          .barMode(this.barMode)
          .width('100%')
          .height('80%')
        }
        .width('100%')
        .height('100%')
      }
    }
   ```

