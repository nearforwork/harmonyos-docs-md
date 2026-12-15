# 设置侧边栏半屏居中对齐样式

## 场景介绍

从6.0.0(20)版本开始，新增支持设置侧边栏半屏居中对齐样式。

[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)容器组件侧边栏支持半屏居中对齐布局。横向Tabs时，若没有主动设置TabBar高度，则TabBar默认高度为48vp，纵向TabBar默认宽度为96vp，barHeight设成固定值后，TabBar无法扩展底部安全区。当safeAreaPadding不设置bottom或者bottom设置为0时，可以实现扩展安全区。

* 半屏居中对齐布局

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/cuVmq58QSFyHtzQBpYcvbA/zh-cn_image_0000002834385397.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E55A2864660391E3C7552E864BC5C44B88E6E72176C476371C8061D75DA12D9)
* 默认横向和纵向布局

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/V3_Kouu3RGerAkX5HGI1Qw/zh-cn_image_0000002805985708.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=846B3B2F6EE9074C886E68174FC7762AB6584206733FAAA4A92FE007E9AF77AD)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/OG_OMrpqTVuK2tJgDx4Y0w/zh-cn_image_0000002834465391.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=C803D1D8C8F0522775495F31E7302A70A6B94EEB0C1C7B392E30AC3689D86307)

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

