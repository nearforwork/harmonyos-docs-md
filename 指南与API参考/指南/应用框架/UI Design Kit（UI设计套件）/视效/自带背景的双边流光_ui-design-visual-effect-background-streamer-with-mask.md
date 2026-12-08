# 自带背景的双边流光

## 场景介绍

从6.0.0(20)版本开始，新增支持[自带背景的双边流光](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hds-visual-component#hdsscenetype)。

通过通用视效组件HdsVisualComponent提供的自带背景的双边流光效果场景接口，支持设置两条边缘流光的起始、终止位置、边缘颜色效果以及与流光相叠加的背景板颜色，用于胶囊组件、屏幕边缘发光等。

## 开发步骤

1. 导入模块。

   ```typescript
   // 从6.0.2(22)版本开始，无需手动导入HdsVisualComponentAttribute。具体请参考HdsVisualComponent的导入模块说明。
   import {
     HdsVisualComponent,
     HdsVisualComponentAttribute,
     HdsSceneController,
     HdsSceneType
   } from '@kit.UIDesignKit';
   ```

2. 使用HdsVisualComponent组件，指定场景类型为DUAL_EDGE_FLOW_LIGHT_WITH_BACKGROUND_MASK，并且设置场景参数。

   ```typescript
   @Entry
   @Component
   struct EdgeFlowLightVisualComponent {
     @State sceneController: HdsSceneController = new HdsSceneController()
       .setSceneParams({
         backgroundMaskColors: [Color.Green, Color.Red],
         firstEdgeFlowLight: {
           startPos: 0,
           endPos: 0.5,
           color: Color.Red
         },
         secondEdgeFlowLight: {
           startPos: 0,
           endPos: -0.5,
           color: Color.Green
         }
       })

     build() {
       Stack() {
         HdsVisualComponent()
           .scene(HdsSceneType.DUAL_EDGE_FLOW_LIGHT_WITH_BACKGROUND_MASK, this.sceneController, () => {
             console.info('Succeeded in finishing');
           })
           .width('100%')
           .height('50%')
       }
     }
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/3S6yvcJ0RiuN3O-8yReM6Q/zh-cn_image_0000002829707295.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3A6FB2EF5931733CFDDB99302D6DA7A120518D88C0E56D8BD6A7A1EE35E4FCD)

