# 应用加载自定义Symbol

## 场景介绍

从5.1.1 (19)版本开始，新增支持资源注册。

适用于需要快速定制应用内Symbol图标，不想强依赖于系统版本中预制的系统Symbol图标资源。注册流程详见[symbolRegister (symbol注册)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-symbolregister)。

## 约束条件

资源注册支持Phone、Tablet、PC/2in1设备。

## 开发步骤

1. 将Symbol图标资源（TTF文件，设计规范参见[图标设计文档](https://developer.huawei.com/consumer/cn/doc/design-guides/system-icons-0000001929854962#section26702397263)）与动效参数资源（JSON文件）放入entry/src/main/resources/rawfile目录下，可在此目录下新建子目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/RRzp64pdSPaJHMleMSe8aA/zh-cn_image_0000002834385403.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=62BF3437804F52DD1ABAD20C16CBEBAEDA207C0930BBB769A19B4CA5B412BE63)
2. 多语言场景，在entry/src/main/resources目录中对应语言目录下的string.json文件中配置对应的Symbol图标Unicode值。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/3DYDBiqZSxq6dC7gzx3RHQ/zh-cn_image_0000002805985714.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=B61C8C1E93F3416313D145E28B3FB5275F3FFF45B6AEE6803B5971B56DB7E6E9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/rlZai9uqTNO89bZrJfaxsA/zh-cn_image_0000002834465397.png?HW-CC-KV=V1&HW-CC-Date=20261215T061726Z&HW-CC-Expire=31536000000&HW-CC-Sign=68BF4BF63773BB78A97D4477602B0484A9A6351753E97B00752FB7FCC99F6B4A)

