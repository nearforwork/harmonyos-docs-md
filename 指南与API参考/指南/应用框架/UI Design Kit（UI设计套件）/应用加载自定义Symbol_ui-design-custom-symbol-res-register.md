# 应用加载自定义Symbol

## 场景介绍

从5.1.1 (19)版本开始，新增支持资源注册。

适用于需要快速定制应用内Symbol图标，不想强依赖于系统版本中预制的系统Symbol图标资源。注册流程详见[symbolRegister (symbol注册)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-symbolregister)。

## 约束条件

资源注册支持Phone、Tablet、PC/2in1设备。

## 开发步骤

1. 将Symbol图标资源（TTF文件，设计规范参见[图标设计文档](https://developer.huawei.com/consumer/cn/doc/design-guides/system-icons-0000001929854962#section26702397263)）与动效参数资源（JSON文件）放入entry/src/main/resources/rawfile目录下，可在此目录下新建子目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/zPMmSqTLS5u1eqXwtT789A/zh-cn_image_0000002843858059.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC6D7815643A456FF618409A61888649F806BAF6247CABF5FAC7107B03FB4FEA)
2. 多语言场景，在entry/src/main/resources目录中对应语言目录下的string.json文件中配置对应的Symbol图标Unicode值。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/mNhi0pVdTJ-AMtZDfKPNeA/zh-cn_image_0000002843778079.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF26703F76DFDDEBF13BCFC5375BC07332F95ABBF9FA277FA3BA5248D329EA50)

   ```json
   {
     "string": [
       {
         "name": "symbol_custom_phone_fill_1",
         "value": "0x100016"
       }
     ]
   }
   ```

3. 导入相关模块。

   ```TypeScript
   import { symbolRegister } from '@kit.UIDesignKit'
   import { BusinessError } from '@kit.BasicServicesKit'
   ```

4. 在通过SymbolGlyph/SymbolSpan组件展示自定义Symbol图标前，需要注册加载图标资源与动效参数资源。在需要展示自定义Symbol图标的页面通过SymbolGlyph/SymbolSpan组件展示该图标。

   ```TypeScript
   @Entry
   @Component
   struct Index {
     aboutToAppear(): void {
       try {
         let result = symbolRegister.registerSymbol($rawfile("symbol/symbol_register.ttf"), $rawfile("symbol/symbol_register.json"));
       } catch (error) {
         let err = error as BusinessError;
         console.error("errCode: " + err.code)
         console.error("error: " + err.message);
       }
     }
     build() {
       Column(){
         SymbolGlyph($r('app.string.symbol_custom_phone_fill_1'))
       }
       .width('100%')
       .height('100%')
     }
   }
   ```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/YFPh2j5oSDuKJi8-K97pRQ/zh-cn_image_0000002815738288.png?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=34820D0974A49312B7CE13AB2D3756694ADAF8F2DC2C5E070B81CDA9023BAAEF)

