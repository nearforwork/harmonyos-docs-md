# 按压阴影

## 场景介绍

从6.0.0(20)版本开始，新增支持[按压阴影](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdseffect#pressshadow)。

通过按压阴影接口可以设置组件的背景色变化效果，一般常用于组件按压交互时的背景色变化场景。

## 开发步骤

1. 导入模块。

   ```typescript
   import { hdsEffect } from '@kit.UIDesignKit';
   ```

2. 创建按压阴影效果。

   ```TypeScript
   @Entry
   @Component
   struct PressShadowExample {
     @State buttonBlendState: hdsEffect.PressShadowType = hdsEffect.PressShadowType.NONE;
     @State buttonGradientState: hdsEffect.PressShadowType = hdsEffect.PressShadowType.NONE;

     build() {
       NavDestination() {
         Column({ space: 50 }) {
           Button('BLEND_WHITE', { buttonStyle: ButtonStyleMode.EMPHASIZED, role: ButtonRole.ERROR, stateEffect: false })
             .visualEffect(new hdsEffect.HdsEffectBuilder()
               .pressShadow(this.buttonBlendState)
               .buildEffect())
             .onTouch((event: TouchEvent) => {
               if (event.type === TouchType.Down) {
                 this.buttonBlendState = hdsEffect.PressShadowType.BLEND_WHITE;
               } else if (event.type === TouchType.Up || event.type === TouchType.Cancel) {
                 this.buttonBlendState = hdsEffect.PressShadowType.NONE;
               }
             })

           Button('GRADIENT', { buttonStyle: ButtonStyleMode.NORMAL, stateEffect: false })
             .visualEffect(new hdsEffect.HdsEffectBuilder()
               .pressShadow(this.buttonGradientState)
               .buildEffect())
             .onTouch((event: TouchEvent) => {
               if (event.type === TouchType.Down) {
                 this.buttonGradientState = hdsEffect.PressShadowType.BLEND_GRADIENT;
               } else if (event.type === TouchType.Up || event.type === TouchType.Cancel) {
                 this.buttonGradientState = hdsEffect.PressShadowType.NONE;
               }
             })
         }
         .height('70%')
         .justifyContent(FlexAlign.Center)
       }
       .width('100%')
       .height('100%')
       .title('Button example')
       .backgroundColor('#040404')
     }
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/gU9eIA5HSTaXbGLUgObqBw/zh-cn_image_0000002826511969.gif?HW-CC-KV=V1&HW-CC-Date=20261130T072734Z&HW-CC-Expire=31536000000&HW-CC-Sign=794B6EA66CA1857397D53928FED4127116461990FED994FB9A55D1A0ABA6B386)

