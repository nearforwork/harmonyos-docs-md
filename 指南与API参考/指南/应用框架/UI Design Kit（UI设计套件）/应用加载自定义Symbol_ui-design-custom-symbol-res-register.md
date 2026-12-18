# 应用加载自定义Symbol

## 场景介绍

从5.1.1 (19)版本开始，新增支持资源注册。

适用于需要快速定制应用内Symbol图标，不想强依赖于系统版本中预制的系统Symbol图标资源。注册流程详见[symbolRegister (symbol注册)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-symbolregister)。

## 约束条件

资源注册支持Phone、Tablet、PC/2in1设备。

## 开发步骤

1. 将Symbol图标资源（TTF文件，设计规范参见[图标设计文档](https://developer.huawei.com/consumer/cn/doc/design-guides/system-icons-0000001929854962#section26702397263)）与动效参数资源（JSON文件）放入entry/src/main/resources/rawfile目录下，可在此目录下新建子目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/JXhu19sxRm-Gsvi6AHKbcw/zh-cn_image_0000002810364190.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3EC98D0D49C5A6AD69749BE6145971BA1E8A8ADF6D80979114D4098F7A7B498)
2. 多语言场景，在entry/src/main/resources目录中对应语言目录下的string.json文件中配置对应的Symbol图标Unicode值。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/W0xka0SpSVWPTtoYuLLo_A/zh-cn_image_0000002838524087.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=670F9D9925DE0CBBBF26EA05D797A76FE3FA262DCB6961C5D06853A1B77D98C3)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/Xq2siWDvR02TOJxmNN2bkw/zh-cn_image_0000002810524186.png?HW-CC-KV=V1&HW-CC-Date=20261218T083431Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB403D1E9F0585E627DAF2E92455FEFB722B06EBBB2F29B486B2C48F75A5B45B)

