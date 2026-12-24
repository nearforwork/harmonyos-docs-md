# getTarget接口：获取状态管理框架代理前的原始对象

为了获取状态管理框架代理前的原始对象，开发者可以使用[getTarget接口](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-statemanagement#gettarget)。

在阅读本文档前，建议提前阅读：[@Observed](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-observed-and-objectlink)、[@ObservedV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-observedv2-and-trace)。
> 说明
>
> 从API version 12开始，开发者可以使用UIUtils中的getTarget接口获取状态管理框架代理前的原始对象。

## 概述

状态管理框架会对class、Date、Map、Set、Array类型的原始对象添加代理，用于观测属性变化与API调用。这一层代理会使得变量类型改变，在类型判断、NAPI调用等场景，会由于类型并非原始对象的类型产生预料之外的结果。

* 使用getTarget接口需要导入UIUtils工具。

  ```ts
  import { UIUtils } from '@kit.ArkUI';
  ```

* 状态管理V1中，会给@Observed装饰的类对象以及使用状态变量装饰器如[@State](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-state)装饰的class、Date、Map、Set、Array添加一层代理用于观测一层属性或API调用产生的变化。

* 状态管理V2中，会给使用状态变量装饰器如[@Trace](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-observedv2-and-trace)、[@Local](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-local)装饰的Date、Map、Set、Array添加一层代理用于观测API调用产生的变化。

使用getTarget接口可以获取这些代理对象的原始对象。

## 限制条件

* getTarget仅支持对象类型传参。

  ```ts
  import { UIUtils } from '@kit.ArkUI';
  let resNumber = UIUtils.getTarget(2); // 非对象类型入参，编译时报错
  let resObject = UIUtils.getTarget(2 as Object); // 非对象类型入参，绕过编译拦截，直接返回传入值，错误用法
  ```

  ```TypeScript
  import { UIUtils } from '@kit.ArkUI';
  @Observed
  class Info {
    public name: string = 'Tom';
  }
  let info: Info = new Info();
  let rawInfo: Info = UIUtils.getTarget(info); // 正确用法
  ```

* 更改getTarget获取的原始对象中的内容不会被观察到变化，也不会触发UI刷新。

  ```TypeScript
  import { UIUtils } from '@kit.ArkUI';
  @Observed
  class Info {
    public name: string = 'Tom';
  }
  @Entry
  @Component
  struct GetTargetObject {
    @State info: Info = new Info();

    build() {
      Column() {
        Text(`info.name: ${this.info.name}`)
          .fontSize(20)
          .margin(10)
        Button('Change Proxy Object Properties')
          .width(300)
          .margin(10)
          .onClick(() => {
            this.info.name = 'Alice'; // Text组件能够刷新
          })
        Button('Change Original Object Properties')
          .width(300)
          .margin(10)
          .onClick(() => {
            let rawInfo: Info = UIUtils.getTarget(this.info);
            rawInfo.name = 'Bob'; // Text组件不能刷新
          })
      }
      .width('100%')
    }
  }
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/DsM2bllNS72HWRcu0H6szw/zh-cn_image_0000002840744223.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B119A1BCF272E6DDF284AB8551703A55C42B163F1D37459CDD6B4859F8E50B2)

## 使用场景

### 获取状态管理V1代理前的原始对象

状态管理V1有两种场景会给对象增加代理：

【1】@Observed装饰的类实例。在创建@Observed装饰的类实例时，会给该实例添加代理。该行为发生在new对象的过程中，以下示例中，没有被@Observed装饰的类是不被代理的。

```TypeScript
@Observed
class ObservedClass {
  public name: string = 'Tom';
}
class NonObservedClass {
  public name: string = 'Tom';
}
let observedClass: ObservedClass = new ObservedClass(); // 被代理
let nonObservedClass: NonObservedClass = new NonObservedClass(); // 不被代理
```

【2】状态变量装饰器装饰的复杂类型对象。使用@State、[@Prop](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-prop)等状态变量装饰器装饰class、Map、Set、Date、Array时，会添加代理。若该对象已经是代理对象，则不会重复创建代理。

```TypeScript
@Observed
class ObservedClassOne {
  public name: string = 'Tom';
}
class NonObservedClassOne {
  public name: string = 'Tom';
}
let observedClass: ObservedClassOne = new ObservedClassOne(); // 被代理
let nonObservedClass: NonObservedClassOne = new NonObservedClassOne(); // 不被代理
@Entry
@Component
struct GetTargetNoChange {
  @State observedObject: ObservedClassOne = observedClass; // 已被代理数据不会重复创建代理
  @State nonObservedObject: NonObservedClassOne = nonObservedClass; // 创建代理
  @State numberList: number[] = [1, 2, 3]; // Array类型创建代理
  @State sampleMap: Map<number, string> = new Map([[0, 'a'], [1, 'b'], [3, 'c']]); // Map类型创建代理
  @State sampleSet: Set<number> = new Set([0, 1, 2, 3, 4]); // Set类型创建代理
  @State sampleDate: Date = new Date(); // Date类型创建代理

  build() {
    Column() {
      Text(`this.observedObject === observedClass: ${this.observedObject === observedClass}`) // true
        .fontSize(20)
        .margin(10)
      Text(`this.nonObservedObject === nonObservedClass: ${this.nonObservedObject === nonObservedClass}`) // false
        .fontSize(20)
        .margin(10)
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/HdLKZtdbQ9KSvt-MNv53tw/zh-cn_image_0000002840624229.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=720CA92FA8F56F2CDCBE36F94B2A1B61ABFC581381696F0EE699B8BB7A2BDDA7)

使用UIUtils.getTarget接口可以获取代理前的原始对象。

```TypeScript
import { UIUtils } from '@kit.ArkUI';
@Observed
class ObservedClass {
  public name: string = 'Tom';
}
class NonObservedClass {
  public name: string = 'Tom';
}
let observedClass: ObservedClass = new ObservedClass(); // 被代理
let nonObservedClass: NonObservedClass = new NonObservedClass(); // 不被代理
let globalNumberList: number[] = [1, 2, 3]; // 不被代理
let globalSampleMap: Map<number, string> = new Map([[0, 'a'], [1, 'b'], [3, 'c']]); // 不被代理
let globalSampleSet: Set<number> = new Set([0, 1, 2, 3, 4]); // 不被代理
let globalSampleDate: Date = new Date(); // 不被代理
@Entry
@Component
struct GetTargetAgent {
  @State observedObject: ObservedClass = observedClass; // 已被代理数据不会重复创建代理
  @State nonObservedObject: NonObservedClass = nonObservedClass; // 创建代理
  @State numberList: number[] = globalNumberList; // Array类型创建代理
  @State sampleMap: Map<number, string> = globalSampleMap; // Map类型创建代理
  @State sampleSet: Set<number> = globalSampleSet; // Set类型创建代理
  @State sampleDate: Date = globalSampleDate; // Date类型创建代理

  build() {
    Column() {
      Text(`this.observedObject === observedClass: ${this.observedObject ===
        observedClass}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.nonObservedObject) === nonObservedClass: ${UIUtils.getTarget(this.nonObservedObject) ===
        nonObservedClass}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.numberList) === globalNumberList: ${UIUtils.getTarget(this.numberList) ===
        globalNumberList}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleMap) === globalSampleMap: ${UIUtils.getTarget(this.sampleMap) ===
        globalSampleMap}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleSet) === globalSampleSet: ${UIUtils.getTarget(this.sampleSet) ===
        globalSampleSet}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleDate) === globalSampleDate: ${UIUtils.getTarget(this.sampleDate) ===
        globalSampleDate}`) // true
        .fontSize(20)
        .margin(10)
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/SrGC1hMrRgugGFlHLlCmwA/zh-cn_image_0000002812584378.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=52B38FD46147DBDB6E245FA29DE40A4EE25D549F2173DBA449AA2230C0D659E0)

### 获取状态管理V2代理前的原始对象

状态管理V2会给状态变量装饰器如@Trace、@Local装饰的Map、Set、Date、Array添加一层代理。和V1不同的是，状态管理V2不会对类对象实例进行代理。

```TypeScript
@ObservedV2
class ObservedClassTwo {
  @Trace public name: string = 'Tom';
}
let globalObservedObject: ObservedClassTwo = new ObservedClassTwo(); // 不被代理
let globalNumberList: number[] = [1, 2, 3]; // 不被代理
let globalSampleMap: Map<number, string> = new Map([[0, 'a'], [1, 'b'], [3, 'c']]); // 不被代理
let globalSampleSet: Set<number> = new Set([0, 1, 2, 3, 4]); // 不被代理
let globalSampleDate: Date = new Date(); // 不被代理
@Entry
@ComponentV2
struct GetAgentObject {
  @Local observedObject: ObservedClassTwo = globalObservedObject; // V2中对象不被代理
  @Local numberList: number[] = globalNumberList; // Array类型创建代理
  @Local sampleMap: Map<number, string> = globalSampleMap; // Map类型创建代理
  @Local sampleSet: Set<number> = globalSampleSet; // Set类型创建代理
  @Local sampleDate: Date = globalSampleDate; // Date类型创建代理

  build() {
    Column() {
      Text(`this.observedObject === globalObservedObject ${this.observedObject === globalObservedObject}`) // true
        .fontSize(20)
        .margin(10)
      Text(`this.numberList === globalNumberList ${this.numberList === globalNumberList}`) // false
        .fontSize(20)
        .margin(10)
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/SaCIQSmuRWONzha0U3pnbQ/zh-cn_image_0000002812744380.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=D68D3246AF225CB8DB6C4B5C9829810A7E6E06AEF38EBAA77EF1682E1A9F5C82)

使用UIUtils.getTarget接口可以获取代理前的原始对象。

```TypeScript
import { UIUtils } from '@kit.ArkUI';
@ObservedV2
class ObservedClassThree {
  @Trace public name: string = 'Tom';
}
let globalObservedObject: ObservedClassThree = new ObservedClassThree(); // 不被代理
let globalNumberList: number[] = [1, 2, 3]; // 不被代理
let globalSampleMap: Map<number, string> = new Map([[0, 'a'], [1, 'b'], [3, 'c']]); // 不被代理
let globalSampleSet: Set<number> = new Set([0, 1, 2, 3, 4]); // 不被代理
let globalSampleDate: Date = new Date(); // 不被代理
@Entry
@ComponentV2
struct GetBeforeAgent {
  @Local observedObject: ObservedClassThree = globalObservedObject; // V2中对象不被代理
  @Local numberList: number[] = globalNumberList; // Array类型创建代理
  @Local sampleMap: Map<number, string> = globalSampleMap; // Map类型创建代理
  @Local sampleSet: Set<number> = globalSampleSet; // Set类型创建代理
  @Local sampleDate: Date = globalSampleDate; // Date类型创建代理

  build() {
    Column() {
      Text(`this.observedObject === globalObservedObject ${this.observedObject ===
        globalObservedObject}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.numberList) === globalNumberList: ${UIUtils.getTarget(this.numberList) ===
        globalNumberList}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleMap) === globalSampleMap: ${UIUtils.getTarget(this.sampleMap) ===
        globalSampleMap}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleSet) === globalSampleSet: ${UIUtils.getTarget(this.sampleSet) ===
        globalSampleSet}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleDate) === globalSampleDate: ${UIUtils.getTarget(this.sampleDate) ===
        globalSampleDate}`) // true
        .fontSize(20)
        .margin(10)
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/eFDUHdCCRimRPTe6YGbcCg/zh-cn_image_0000002840744225.png?HW-CC-KV=V1&HW-CC-Date=20261221T083111Z&HW-CC-Expire=31536000000&HW-CC-Sign=34B9E7DBD9C1A46A2A4BE4B0C5D1E066D55EBA8A80382A1D552D11606943CE60)

状态管理V2装饰器会为装饰的变量生成getter和setter方法，同时为原有变量名添加"__ob_"的前缀。出于性能考虑，getTarget接口不会对V2装饰器生成的前缀进行处理，因此向getTarget接口传入@ObservedV2装饰的类对象实例时，返回的对象依旧为对象本身，且被@Trace装饰的属性名仍有"__ob_"前缀。

该前缀会导致某些NAPI接口无法按预期处理对象的属性，以下面的对象为例，目前已知影响的NAPI接口如下：

```TypeScript
@ObservedV2
class Info {
  @Trace public name: string = 'Tom';
  @Trace public age: number = 24;
}
let info: Info = new Info(); // NAPI接口传入info实例
```

|影响接口名|影响结果|
|:---------------------------------------------------------------------------------------------------------------------------------------|:---------------------------|
|[napi_get_property_names](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-property#napi_get_property_names)|返回值为"__ob_name"，"__ob_age"。|
|[napi_set_property](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-property#napi_set_property)|使用"name"，"__ob_name"均能赋值成功。|
|[napi_get_property](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-property#napi_get_property)|使用"name"，"__ob_name"均能获取到值。|
|[napi_has_property](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-property#napi_has_property)|使用"name"，"__ob_name"均返回true。|
|[napi_delete_property](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-property#napi_delete_property)|删除属性时需要加上"__ob_"前缀才能删除成功。|
|[napi_has_own_property](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-property#napi_has_own_property)|使用"name"，"__ob_name"均返回true。|
|[napi_set_named_property](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-property#napi_set_named_property)|使用"name"，"__ob_name"均能赋值成功。|
|[napi_get_named_property](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-property#napi_get_named_property)|使用"name"，"__ob_name"均能获取到值。|
|[napi_has_named_property](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-about-property#napi_has_named_property)|使用"name"，"__ob_name"均返回true。|

