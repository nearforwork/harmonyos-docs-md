# @ohos.arkui.uiMaterial (系统材质)

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

本模块提供系统材质的接口定义。不同的系统材质对应不同的UI效果，包括背景色[backgroundColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-background#backgroundcolor)、边框颜色[borderColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-border#bordercolor)、边框宽度[borderWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-border#borderwidth)、阴影[shadow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#shadow)、材质层滤镜[materialFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-filter-effect#materialfilter23)效果。当前提供的系统材质为沉浸式材质类型[ImmersiveMaterial](#immersivematerial)，其设备兼容性和算力分档表现，请参考[ImmersiveMaterial](#immersivematerial)的描述。

开发指导请参考[沉浸光感](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-immersive-light-sense-overview)指南文档。

**起始版本：** 26.0.0

## 导入模块

> phone | 2in1 | tablet | tv | car | wearable

```ts
import { uiMaterial } from '@kit.ArkUI';
```

## ImmersiveMaterial

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

沉浸式材质类，继承自[Material](#material)。

组件上设置ImmersiveMaterial时，

* 指定弹窗类组件（[AlertDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-alert-dialog-box)、[ActionSheet](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-action-sheet)、[CustomDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-custom-dialog-box)、[CalendarPickerDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-calendarpicker-dialog)、[DatePickerDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-datepicker-dialog)、[TimePickerDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-timepicker-dialog)、[TextPickerDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-textpicker-dialog)、[SelectionMenu](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-selectionmenu)、[AlphabetIndexer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-alphabet-indexer)弹窗、[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)设置[copyOption](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#copyoption9)后长按或双击触发的文本菜单）的沉浸光感效果可在全页面生效。
* 指定弹窗类接口（[PromptAction](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-promptaction)、[ArkUI_NativeDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-arkui-nativemodule-arkui-nativedialog)、[@ohos.promptAction (弹窗)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-promptaction)、[Popup控制](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-popup)、[Tips控制](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-tips)、[菜单控制](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-menu)、[半模态转场](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition)）的沉浸光感效果可在全页面生效。
* [Slider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-slider)、[Toggle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-toggle)、[Select](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-select)的沉浸光感效果可在全页面生效。
* 其他组件仅在Navigation/NavDestination标题栏或横向Tabs中barPosition为BarPosition.End的底部TabBar中生效。在其他区域中设置沉浸光感效果不生效。

沉浸式材质根据设备是否支持沉浸式材质和设备算力有分档表现：

* 判断支持的设备：可通过[uiMaterial.isImmersiveMaterialSupported](#uimaterialisimmersivematerialsupported)判断设备是否支持沉浸式材质。在不支持沉浸式材质的设备上可设置沉浸式材质但无效果。
* 获取算力等级：在支持沉浸式材质的设备上，可通过[uiMaterial.getGlobalMaterialLevel](#uimaterialgetglobalmateriallevel)获取设备的材质等级。
* 高算力和中算力设备：通过材质层滤镜属性[materialFilter](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-filter-effect#materialfilter23)和阴影[shadow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#shadow)属性实现材质效果。当[systemMaterial](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#systemmaterial)属性生效后，已设置的背景色属性[backgroundColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-background#backgroundcolor)会被恢复为透明色，已设置的边框宽度[borderWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-border#borderwidth)属性会被恢复为无边框效果。
* 低算力设备：通过背景色[backgroundColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-background#backgroundcolor)、边框颜色[borderColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-border#bordercolor)、边框宽度[borderWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-border#borderwidth)、阴影[shadow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#shadow)属性实现材质效果。
* 系统设置的影响：同一材质的效果，会受到系统设置应用中沉浸光感配置项的影响，不同强弱程度的沉浸光感配置下，材质的参数和效果存在差异。

### constructor

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

constructor(options?: ImmersiveOptions)

ImmersiveMaterial的构造函数。创建的ImmersiveMaterial对象需通过组件的[systemMaterial](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#systemmaterial)通用属性设置到组件上才能生效，其设备兼容性和算力分档表现参考[ImmersiveMaterial](#immersivematerial)的描述。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:------|:------------------------------------|:-|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|options|[ImmersiveOptions](#immersiveoptions)|否|系统材质配置选项，包括材质样式、材质层赋色等。 默认值参考ImmersiveOptions接口各参数的默认值，即{style:uiMaterial.ImmersiveStyle.REGULAR, materialColor:undefined, colorInvert:false, applyShadow:true, interactive:false, lightEffect:undefined}。|

## Material

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

系统材质对象基类。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**卡片能力：** 从API版本26.0.0开始，该接口支持在ArkTS卡片中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### empty

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

static get empty(): Material

返回空材质对象，用于组件单独关闭沉浸式系统材质效果。使用方式为uiMaterial.Material.empty。

可通过设置systemMaterial(uiMaterial.Material.empty)来单独关闭某个组件的沉浸式系统材质效果。如果组件不支持组件级沉浸式系统材质接口，则无法通过此方法关闭材质效果。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

|类型|说明|
|:--------------------|:---------------|
|[Material](#material)|返回空材质对象，表示无材质效果。|

## MaterialType

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

系统材质类型枚举。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|值|说明|
|:--------|:-|:------------------------------------------------------------------------------------------------------------------------|
|IMMERSIVE|2|沉浸式材质类型。仅用于[MaterialInfo](#materialinfo)接口的type属性标识当前配置的材质类型，不映射到底层功能。实际材质效果通过[ImmersiveMaterial](#immersivematerial)类实现。|

## MaterialState

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

材质使能状态枚举，表示应用级沉浸式系统材质配置的状态。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|值|说明|
|:------|:-|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|DEFAULT|0|默认模式。[弹出框Dialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-base-dialog-overview)、[即时反馈（Toast）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-create-toast)、[AlphabetIndexer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-alphabet-indexer)在组件本身未设置背景颜色、模糊参数和阴影参数时默认开启沉浸式系统材质；[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)设置[copyOption](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#copyoption9)后长按或双击触发的文本菜单默认开启沉浸式系统材质；其他组件由应用主动设置。|
|ENABLE|1|使能模式。[弹出框Dialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-base-dialog-overview)、[即时反馈（Toast）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-create-toast)、[AlphabetIndexer](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-alphabet-indexer)、[ChipGroup](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-chipgroup)、[ChipGroupV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-chipgroupv2)、[Chip](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-chip)、[ChipV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-chipv2)、[Select](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-select)、[菜单控制](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-menu)、[Toggle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-toggle)、[SegmentButton](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbutton)、[SegmentButtonV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbuttonv2)、[Slider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-slider)、[SelectionMenu](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-selectionmenu)、[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)、[NavDestination](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navdestination)组件默认开启沉浸式系统材质；[Text](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text)设置[copyOption](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#copyoption9)后长按或双击触发的文本菜单默认开启沉浸式系统材质；[Tabs](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs)设置[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#barfloatingstyle)并生效悬浮样式，页签栏Tabbar默认开启沉浸式系统材质。此模式下，沉浸式系统材质样式生效的优先级高于组件本身设置的背景色、模糊、阴影和边框样式。其他组件需开发者主动设置。|
|DISABLE|2|禁用模式。所有组件禁止开启沉浸式系统材质，即使主动为组件设置沉浸式系统材质参数也不会生效。|

## MaterialInfo

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

材质配置信息，包含材质使能状态和材质类型。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|只读|可选|说明|
|:----|:------------------------------|:-|:-|:-------------------------------------------------------------------------------------------|
|state|[MaterialState](#materialstate)|否|否|材质使能状态配置，决定当前应用沉浸式系统材质的使能模式。不同状态影响组件默认是否开启沉浸式系统材质效果，具体参考[MaterialState](#materialstate)枚举说明。|
|type|[MaterialType](#materialtype)|否|否|系统材质类型标识，表示当前配置对应的材质类型，开发者无需也无法通过配置文件设置。该值仅用于类型标识，不映射到底层功能。|

## uiMaterial.getMaterialInfo

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

getMaterialInfo(): MaterialInfo

获取当前应用的材质配置信息。在需要根据材质使能状态决定组件是否开启或关闭沉浸式系统材质效果时，可调用此方法获取配置信息。返回的配置信息来自应用在[module.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中配置的metadata。只有在entry类型的module中配置的metadata才会生效。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

|类型|说明|
|:----------------------------|:---------------------------|
|[MaterialInfo](#materialinfo)|返回当前应用的材质配置信息，包含材质使能状态和材质类型。|

## ImmersiveStyle

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

沉浸式材质样式枚举。不同的材质样式对应不同的材质参数，主要包括材质的模糊程度、高光效果等。开发者可根据UI场景需要选择合适的材质样式：悬浮按钮和轻量提示建议使用ULTRA_THIN或THIN样式，常规内容区域和卡片建议使用REGULAR样式，需要强调层次感或遮挡背景的场景建议使用THICK或ULTRA_THICK样式。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|值|说明|
|:----------|:-|:--------------------------|
|ULTRA_THIN|0|超薄样式。材质层超薄，具有很强的透明效果。|
|THIN|1|薄样式。材质层薄，具有较强的透明效果。|
|REGULAR|2|常规样式。材质层的厚度常规，具有适度的透明和模糊效果。|
|THICK|3|厚样式。材质层厚，模糊效果较强。|
|ULTRA_THICK|4|超厚样式。材质层超厚，模糊效果很强。|

## MaterialLevel

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

材质等级枚举，表示设备的算力等级。可通过[uiMaterial.getGlobalMaterialLevel](#uimaterialgetglobalmateriallevel)获取当前设备的材质等级。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|值|说明|
|:--------|:-|:----------|
|EXQUISITE|0|高算力设备的材质等级。|
|GENTLE|1|中算力设备的材质等级。|
|SMOOTH|2|低算力设备的材质等级。|

## uiMaterial.getGlobalMaterialLevel

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

getGlobalMaterialLevel(): MaterialLevel

获取全局材质等级，与设备算力相关。该配置项由设备定义，不可修改。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

|类型|说明|
|:------------------------------|:---------|
|[MaterialLevel](#materiallevel)|返回设备的材质等级。|

## uiMaterial.isImmersiveMaterialSupported

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

isImmersiveMaterialSupported(): boolean

判断当前设备是否支持沉浸式系统材质[ImmersiveMaterial](#immersivematerial)。该配置项由设备定义，不可修改。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

|类型|说明|
|:------|:------------------------------------------------------------------|
|boolean|当前设备是否支持ImmersiveMaterial。true表示当前设备支持ImmersiveMaterial，false表示不支持。|

## LightEffectOptions

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

沉浸式材质的光感交互反馈配置。光感交互反馈是指组件在用户触摸交互时，材质表面呈现动态光感变化的视觉效果。用于自定义反馈光感的颜色。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|只读|可选|说明|
|:----|:--------------------------------------------------------------------------------------------------------|:-|:-|:---------------------------------------------------------------|
|color|[ResourceColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcecolor)|否|是|自定义交互反馈光感的颜色。设置后，交互反馈光感将使用该颜色作为显示颜色，替代默认的白色光感效果。 默认值：Color.White|

## ImmersiveOptions

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

沉浸式材质参数。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|只读|可选|说明|
|:------------|:--------------------------------------------------------------------------------------------------------|:-|:-|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|style|[ImmersiveStyle](#immersivestyle)|否|是|材质样式。不同样式对应不同的材质参数，影响材质的厚度。 **说明**：该参数仅对支持沉浸式材质的高算力和中算力设备的显示效果生效。 默认值：uiMaterial.ImmersiveStyle.REGULAR|
|materialColor|[ResourceColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcecolor)|否|是|材质层赋色。不同算力档位下生效方式不同： - 高算力和中算力设备：不设置该参数或该参数为undefined时，不额外混合纯色效果；设置为有效颜色值时，在材质层滤镜效果的基础上再混合一层纯色效果；若设置的颜色为纯不透明颜色，会遮挡材质层滤镜效果。 - 低算力设备：不设置该参数或该参数为undefined时，生效材质自带的背景色效果；设置为有效颜色值时，该颜色作为背景色[backgroundColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-background#backgroundcolor)属性值生效。 **说明**：该参数对支持沉浸式材质的所有档位的算力设备的显示效果生效。 默认值：undefined|
|colorInvert|boolean|否|是|设置了材质对象的节点的子树是否自动将颜色适配为材质背景色的反色。 若为false，则不会自动反色。 若为true，则当材质样式满足系统定义的反色条件时才会自动反色。具体的使用限制如下： - 自动反色仅在高算力和中算力设备上生效，低算力设备上设置colorInvert不会产生视觉效果差异。 - 自动反色与系统沉浸光感的强弱配置相关，沉浸式系统材质越薄、沉浸光感越强，越容易符合反色要求。 - 自动反色能力使用硬编码的颜色值（如Color.White、'#FFFFFFFF'）不会触发自动反色，仅对以下属性接口设置特殊资源（见下表1）值时生效： Text组件的[fontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#fontcolor)，Button组件的[fontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-button#fontcolor)，SymbolGlyph组件的[fontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-symbolglyph#fontcolor)，Image组件的[fillColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#fillcolor)，Search组件的[placeholderColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-search#placeholdercolor)、[fontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-search#fontcolor10)，[searchIcon](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-search#searchicon10)中的图标颜色、[cancelButton](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-search#cancelbutton10)中的图标颜色、[caretStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-search#caretstyle10)中的光标颜色，[searchButton](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-search#searchbutton) 中的按钮颜色，TabContent组件的[tabBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabcontent#tabbar)属性使用[BottomTabBarStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabcontent#bottomtabbarstyle9)，Chip组件的[prefixIcon](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-chip#prefixiconoptions)、suffixIcon属性的[fillColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-chip#iconcommonoptions)，[label](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-chip#labeloptions)属性的[fontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-chip#labeloptions)，ChipGroup组件的[itemStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-chipgroup#chipitemstyle)的[fontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-chipgroup#chipitemstyle)，TextArea组件的[fontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textarea#fontcolor)、[placeholderColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textarea#placeholdercolor)，TextInput组件的[fontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput#fontcolor)、[placeholderColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput#placeholdercolor)，SegmentButton组件的[fontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbutton#属性-1)、[selectedFontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbutton#属性-1)，SegmentButtonV2组件的[itemFontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbuttonv2#tabsegmentbuttonv2)、[itemSelectedFontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbuttonv2#tabsegmentbuttonv2)、[itemIconFillColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbuttonv2#tabsegmentbuttonv2)、[itemSelectedIconFillColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbuttonv2#tabsegmentbuttonv2)、[itemSymbolFontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbuttonv2#tabsegmentbuttonv2)、[itemSelectedSymbolFontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbuttonv2#tabsegmentbuttonv2)，Swiper组件的[fontColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper#fontcolor)。 默认值：false|
|applyShadow|boolean|否|是|是否添加材质的阴影效果。 当该参数为true时，材质中的阴影效果固定生效，优先于[shadow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#shadow)通用属性。当该参数为false时，shadow通用属性生效，材质的阴影效果不生效。 **说明**：该参数对支持沉浸式材质的所有档位的算力设备的显示效果生效。 默认值：true|
|interactive|boolean|否|是|是否启用交互形变效果。交互形变效果是指组件在用户交互时产生形变的视觉反馈效果。 当该参数为true时，启用交互形变效果。当该参数为false时，不启用交互形变效果。 **说明**：该参数对支持沉浸式材质的所有档位的算力设备的显示效果生效。 默认值：false|
|lightEffect|[LightEffectOptions](#lighteffectoptions) | null|否|是|光感交互反馈效果参数。传入LightEffectOptions对象时启用光感交互反馈；传入null时显式禁用光感交互反馈效果；不传入时默认为undefined，取决于组件是否默认有交互光感效果。 **说明**：该参数仅对支持沉浸式材质的高算力和中算力设备的显示效果生效。 默认值：undefined，跟随组件的默认效果。|

**表1** 特殊资源值对应的深浅色值

|特殊资源值|浅色|深色|
|:---------------------------------------------------------|:--------|:--------|
|$r('sys.color.brand')|#FF0A59F7|#FF317AF7|
|$r('sys.color.brand_font')|#FF0A59F7|#FF5291FF|
|$r('sys.color.warning')|#FFE84026|#FFD94838|
|$r('sys.color.font_on_primary')|#FFFFFFFF|#FFFFFFFF|
|$r('sys.color.font_primary')|#E5000000|#E5FFFFFF|
|$r('sys.color.font_secondary')|#99000000|#99FFFFFF|
|$r('sys.color.font_tertiary')|#66000000|#66FFFFFF|
|$r('sys.color.font_fourth')|#33000000|#33FFFFFF|
|$r('sys.color.font_emphasize')|#FF0A59F7|#FF5291FF|
|$r('sys.color.icon_primary')|#E5000000|#E5FFFFFF|
|$r('sys.color.icon_secondary')|#99000000|#99FFFFFF|
|$r('sys.color.icon_tertiary')|#66000000|#66FFFFFF|
|$r('sys.color.icon_fourth')|#33000000|#33FFFFFF|
|$r('sys.color.icon_emphasize')|#FF0A59F7|#FF5291FF|
|$r('sys.color.icon_sub_emphasize')|#660A59F7|#665291FF|
|$r('sys.color.comp_background_primary_contrary')|#FFFFFFFF|#FFE5E5E5|
|$r('sys.color.comp_background_primary_contrary_secondary')|#FFFFFFFF|#FF666666|
|$r('sys.color.comp_background_secondary')|#19000000|#19FFFFFF|
|$r('sys.color.comp_background_tertiary')|#0C000000|#19FFFFFF|
|$r('sys.color.comp_background_emphasize')|#FF0A59F7|#FF317AF7|
|$r('sys.color.comp_emphasize_secondary')|#330A59F7|#33317AF7|
|$r('sys.color.comp_emphasize_tertiary')|#190A59F7|#19317AF7|
|$r('sys.color.comp_divider')|#33000000|#33FFFFFF|
|$r('sys.color.interactive_hover')|#0C000000|#19FFFFFF|
|$r('sys.color.interactive_focus')|#FF0A59F7|#FF317AF7|
|$r('sys.color.interactive_pressed')|#19000000|#26FFFFFF|

## 示例

> phone | 2in1 | tablet | tv | car | wearable

### 示例1（设置沉浸式系统材质）

> phone | 2in1 | tablet | tv | car | wearable

本示例介绍如何将沉浸式材质的[ImmersiveMaterial](#immersivematerial)对象通过[systemMaterial](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#systemmaterial)属性设置给组件。

从API版本26.0.0开始，新增ImmersiveMaterial对象和systemMaterial属性。

```ts
import { uiMaterial } from '@kit.ArkUI';

@Entry
@Component
struct SystemMaterialPage {
  @State currentStyle: uiMaterial.ImmersiveStyle = uiMaterial.ImmersiveStyle.ULTRA_THIN;
  private styles: uiMaterial.ImmersiveStyle[] = [
    uiMaterial.ImmersiveStyle.ULTRA_THIN,
    uiMaterial.ImmersiveStyle.THIN,
    uiMaterial.ImmersiveStyle.REGULAR,
    uiMaterial.ImmersiveStyle.THICK,
    uiMaterial.ImmersiveStyle.ULTRA_THICK,
  ];

  build() {
    Column() {
      Tabs({ barPosition: BarPosition.End }) {
        TabContent() {
          // $r('app.media.invert')需要替换为开发者所需的图像资源文件
          Image($r('app.media.invert'))
            .width('100%')
            .height('100%')
            .objectFit(ImageFit.Cover)
        }.tabBar(new BottomTabBarStyle($r('sys.media.ohos_icon_mask_svg'), 'ULTRA_THIN')
          .labelStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
          .iconStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
        )

        TabContent() {
          Image($r('app.media.invert'))
            .width('100%')
            .height('100%')
            .objectFit(ImageFit.Cover)
        }.tabBar(new BottomTabBarStyle($r('sys.media.ohos_icon_mask_svg'), 'THIN')
          .labelStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
          .iconStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
        )

        TabContent() {
          Image($r('app.media.invert'))
            .width('100%')
            .height('100%')
            .objectFit(ImageFit.Cover)
        }.tabBar(new BottomTabBarStyle($r('sys.media.ohos_icon_mask_svg'), 'REGULAR')
          .labelStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
          .iconStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
        )

        TabContent() {
          Image($r('app.media.invert'))
            .width('100%')
            .height('100%')
            .objectFit(ImageFit.Cover)
        }.tabBar(new BottomTabBarStyle($r('sys.media.ohos_icon_mask_svg'), 'THICK')
          .labelStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
          .iconStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
        )

        TabContent() {
          Image($r('app.media.invert'))
            .width('100%')
            .height('100%')
            .objectFit(ImageFit.Cover)
        }.tabBar(new BottomTabBarStyle($r('sys.media.ohos_icon_mask_svg'), 'ULTRA_THICK')
          .labelStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
          .iconStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
        )
      }
      .animationDuration(400)
      .barFloatingStyle({
        systemMaterial: new uiMaterial.ImmersiveMaterial({
          style: this.currentStyle,
        }),
        maskColor: Color.Transparent,
      })
      .barOverlap(true)
      .onChange((index: number) => {
        this.currentStyle = this.styles[index];
      })
      .barWidth(500)
      .height('100%')
    }
    .width('100%')
    .height('100%')
  }
}
```

在支持沉浸式材质的低算力设备上表现：

ULTRA_THIN样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/D6KNHQe6TVqFQfTicw2_eQ/zh-cn_image_0000002801148732.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D3B37ADBF4783CE9FC85E4E65883131E844BF6F15D58F9844126BC212FBE267)

THIN样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/BtvM32fDSFmgteCOQ-WlNg/zh-cn_image_0000002829708587.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C70631AC2BC5EF8E6BE64E9F090437DA73DDAAC0D7DCC5D1C590B1BBDB713CB1)

REGULAR样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/hfY1NaPUTAG7Y_VqzQufCA/zh-cn_image_0000002829748531.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E08976D824F3BE546895B7A62B468D0B9C59BD3656DB8FEA6E01DD784A923CC)

THICK样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/jywFZgbsS5eyrWxZ6thGXw/zh-cn_image_0000002801308676.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=41589924DBB8A93AF20175E13B8268EC5E85370F3EBE937B203720A76B4371C3)

ULTRA_THICK样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/ACYQVUvPRRC57RRklqR6gQ/zh-cn_image_0000002801148734.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=26C5AF22B64625AB6A67E55146D84E82B267618BB355EC84FF195855E780771D)

在支持沉浸式材质的中算力设备上表现：

ULTRA_THIN样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/zQiyXCuAT92euc5Wv_630g/zh-cn_image_0000002829708589.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BE9977365F2D47F6D515A18671F2BCEB2EF1C297839AEB16242CF39F843369F)

THIN样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/1jYzmk6EQQm_wT1xeDirqw/zh-cn_image_0000002829748533.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=856C0B41EFA610B221FA3C2116D51D27EE5730243FEDF33987CADBBDA37B2D4D)

REGULAR样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/uFp_rjSKSGS3ami1VticsQ/zh-cn_image_0000002801308678.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF0AF0D497CA569885DB9996EE46815CADFA10C608001F1E306FE2B2CC1A3CB9)

THICK样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/t7_kCBh9QmCdHOqBiqWTPQ/zh-cn_image_0000002801148736.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D72E600D0D46B2E88F4DC18B9F589A118ED489871CDF45F20C1FAAA1E73C86C)

ULTRA_THICK样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/99_t7ApATDWWYyHXHqdlsg/zh-cn_image_0000002829708591.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=69525F6E8EE1B2AF1827F03AB435E2A97D8C595EAFCE07168D53B4E1D6331138)

在支持沉浸式材质的高算力设备上表现：

ULTRA_THIN样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/Fn9zyaM-RumhsyusFIpRtA/zh-cn_image_0000002829748535.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FA1DBEBF371262B638BCADBDAEC49C4EEB2F27C5BD8DFB5F3C0FB70182A68BE)

THIN样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/a0bq3v4WQjy10HDFpgIscA/zh-cn_image_0000002801308680.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BF06228F842E923C562883FD3E489DB2F54D99701F5ED0C6DDB429E2B086331)

REGULAR样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/jh3r6qv4S523mxgdMExFMQ/zh-cn_image_0000002801148738.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=74A1237B6A2821DC79C33A2EE9E3562BD56FCE2B30EE01929946F4CB2212EEF0)

THICK样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/t_Wpz1pHQBmL-Zg7yj13Uw/zh-cn_image_0000002829708593.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=28FBAE231FD7F2F5679F8CD19CB194B812B687F4082BF03A41486344AD3359B2)

ULTRA_THICK样式：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/MJR3-RcXTM2SvilancRnUQ/zh-cn_image_0000002829748537.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=458E29B4AE95D7D61E6CB9DB2927ACF94E33E3A0A3DA6BBC51EE10ADC839856B)

### 示例2（获取材质配置信息并使用空材质关闭沉浸式系统材质）

> phone | 2in1 | tablet | tv | car | wearable

本示例介绍如何通过[uiMaterial.getMaterialInfo](#uimaterialgetmaterialinfo)获取当前应用的材质配置信息，并根据配置状态使用[empty](#empty)关闭特定组件的沉浸式系统材质效果。

从API版本26.0.0开始，新增uiMaterial.getMaterialInfo方法和empty方法。

首先在[module.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)文件中配置开关信息，需注意只有在entry类型的module中配置才会生效。

```json5
{
  "module": {
    // ···
    "type": "entry", // 需注意只有在entry类型的module中配置才会生效。
    // ···
    "metadata": [{
      "name": "ohos.arkui.UIMaterial.state",
      "value": "enable"
    }],
    // ···
  }
}
```

然后按照如下内容编写示例代码。

```ts
import { uiMaterial } from '@kit.ArkUI';

@Entry
@Component
struct MaterialInfoPage {
  // 获取材质配置信息
  private info: uiMaterial.MaterialInfo = uiMaterial.getMaterialInfo();

  build() {
    Column() {
      Column({ space: 20 }) {
        Column() {
          Text(`MaterialState: ${this.info.state}`)
            .fontSize(16)
          Text(`MaterialType: ${this.info.type}`)
            .fontSize(16)
        }
        .backgroundColor(Color.White)
        .padding(15)

        // 根据状态决定组件行为
        if (this.info.state === uiMaterial.MaterialState.ENABLE) {
          // Toggle组件默认开启沉浸式系统材质
          Toggle({ type: ToggleType.Switch })
            .width(100)
            .height(50)
          // 单独关闭Toggle组件的沉浸式系统材质
          Toggle({ type: ToggleType.Switch })
            .width(100)
            .height(50)
            .systemMaterial(uiMaterial.Material.empty)
        }
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
      // $r('app.media.img')需要替换为开发者所需的图像资源文件
      .backgroundImage($r('app.media.img'))

    }.width('100%').height('100%')
  }
}
```

在支持沉浸式材质的高算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/UdeV591MQqyusDE_uAX17w/zh-cn_image_0000002801308682.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8CF9333DB70E389DDC9EE60D84F97814601EBC580DA42AD8CC022EAEC025EB9)

在支持沉浸式材质的中算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/l7F7lCWHSEixhe8q5g5O_Q/zh-cn_image_0000002801148740.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=10F156932BA3470D65B67819BBD29953D5F7673E0B54232F139D019498625569)

在支持沉浸式材质的低算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/lSveRMuzTjiFF_o39rdidw/zh-cn_image_0000002829708595.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F36C3FF080129A034A4D6D6C59540C2DF4741D7C63E6CFDA1B9BA756F274E123)

### 示例3（设置组件材质的交互形变效果）

> phone | 2in1 | tablet | tv | car | wearable

本示例介绍如何通过[ImmersiveOptions](#immersiveoptions)中的interactive接口使组件实现交互形变效果。

从API版本26.0.0开始，新增interactive接口。

```ts
import { uiMaterial } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    Column() {
      Tabs({ barPosition: BarPosition.End }) {
        TabContent() {
          // $r('app.media.invert')需要替换为开发者所需的图像资源文件。
          Image($r('app.media.invert'))
            .width('100%')
            .height('100%')
        }.tabBar(new BottomTabBarStyle($r('sys.media.ohos_icon_mask_svg'), 'tab1')
          .labelStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
          .iconStyle({ selectedColor: $r('sys.color.brand'), unselectedColor: $r('sys.color.font_primary') })
        )
      }
      .barFloatingStyle({
        systemMaterial: new uiMaterial.ImmersiveMaterial({
          style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
          // 开启交互形变效果
          interactive: true,
        }),
        maskColor: Color.Transparent,
      })
      .barOverlap(true)
      .height('100%')
    }
    .width('100%')
    .height('100%')
  }
}
```

在支持沉浸式材质的高算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/W83W1AdBTpaP_tLmJW-y7Q/zh-cn_image_0000002829748539.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6C4574BA99D032C2A981180FDCD73DB8A66F18BF0B5F6BCD875E1C2AAE2479D)

在支持沉浸式材质的中算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/eHTZWsrZS52BNc7kXp_59w/zh-cn_image_0000002801308684.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=14025F63E746063F6C7764A8AE405BB643279472C2AD6CB73E84432D0AB36DC8)

在支持沉浸式材质的低算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/EfkxiZ5uQLGl97Bgmqvp_g/zh-cn_image_0000002801148742.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=462567A34751DDDCC08E8D8E951967B06AD2DBE789C6379353213BE4800B5FED)

### 示例4（设置组件材质的光感交互反馈效果）

> phone | 2in1 | tablet | tv | car | wearable

本示例介绍如何通过[ImmersiveOptions](#immersiveoptions)中的lightEffect接口使组件实现光感交互反馈效果。

从API版本26.0.0开始，新增lightEffect接口。

```ts
// xxx.ets
import { uiMaterial } from '@kit.ArkUI';

@Styles
function systemMaterialStyle() {
  .margin(5)
  .width(70)
  .height(70)
  .borderRadius(50)
}

@Entry
@Component
struct NavigationTitleMaterialDemo {
  @State myMaterial: uiMaterial.ImmersiveMaterial = new uiMaterial.ImmersiveMaterial({
    style: uiMaterial.ImmersiveStyle.ULTRA_THIN,
    interactive: true,
    lightEffect: {},
  });
  @State titleHeight: number = 100;

  @Builder
  CustomMenuBuilder() {
    Stack() {
      Row() {
        Text('Title')
          .fontSize(30)
          .fontColor(Color.White)
          .margin({ right: 50 })

        Column() {
        }
        .systemMaterialStyle()
        .systemMaterial(this.myMaterial)

        Column() {
        }
        .systemMaterialStyle()
        .systemMaterial(this.myMaterial)

        Column() {
        }
        .systemMaterialStyle()
        .systemMaterial(this.myMaterial)
      }
      .justifyContent(FlexAlign.End)
    }
    .width('100%')
    .height(this.titleHeight)
  }

  build() {
    Stack() {
      // $r('app.media.invert')需要替换为开发者所需的图像资源文件
      Image($r('app.media.invert'))
      Navigation() {
        // 页面内容
      }
      .title({ builder: this.CustomMenuBuilder(), height: this.titleHeight })
    }
    .width('100%')
    .height('100%')
  }
}
```

在支持沉浸式材质的高算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/67e0PNSGQhCqulfAmDUM0w/zh-cn_image_0000002829708597.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E0EE07DCED9D51D4F02D9C56ACF07108757E06A25297C8E5368A85395825B6C)

在支持沉浸式材质的中算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/uowoNlumS1ycJ59TUZzE8g/zh-cn_image_0000002829748541.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DBA2E811C695A32360391112E99BF761E43124FB6E35659018BAFF2480B1E33)

在支持沉浸式材质的低算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/Z_TN-Bl0THuPp0MpYrSCaA/zh-cn_image_0000002801308686.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=025E6F3900427D6B6BB35F6C34885E2A0F6209C44F9D17283270C5936E061FE1)

### 示例5（查询材质等级与是否支持沉浸式材质）

> phone | 2in1 | tablet | tv | car | wearable

本示例介绍如何通过[getGlobalMaterialLevel](#uimaterialgetglobalmateriallevel)获取设备的材质等级，并通过[isImmersiveMaterialSupported](#uimaterialisimmersivematerialsupported)判断设备是否支持沉浸式材质，据此决定是否为组件设置沉浸式材质。通过此种适配方式，应用可以在支持和不支持沉浸式材质的不同设备上复用同一套代码，在不支持沉浸式材质的设备上自动降级为普通样式，无需为不同设备编写不同代码。

从API版本26.0.0开始，新增getGlobalMaterialLevel和isImmersiveMaterialSupported方法。

```ts
// xxx.ets
import { uiMaterial } from '@kit.ArkUI';

@Styles
function systemMaterialStyle() {
  .margin(5)
  .width(70)
  .height(70)
  .borderRadius(50)
}

@Entry
@Component
struct NavigationTitleMaterialDemo {
  private materialLevel: uiMaterial.MaterialLevel = uiMaterial.getGlobalMaterialLevel(); // 材质档位由设备决定，应用运行后不会改变
  private isSupported: boolean = uiMaterial.isImmersiveMaterialSupported(); // 是否支持沉浸式材质由设备决定，应用运行后不会改变
  @State titleHeight: number = 100;

  @Builder
  CustomMenuBuilder() {
    Stack() {
      Row() {
        Text('Title')
          .fontSize(30)
          .fontColor(Color.White)
          .margin({ right: 50 })

        Column() {
        }
        .systemMaterialStyle()
        .backgroundColor(this.isSupported ? Color.Transparent :
          '#f2f1f3f5') // 背景色写到systemMaterial之前，在支持沉浸式材质的低算力设备上，沉浸式材质中包含的背景色效果最终生效
        // 在支持沉浸式材质的设备上，设置透明的背景色和沉浸式材质，沉浸式材质后设置生效；在不支持沉浸式材质的设备上，设置'#f2f1f3f5'的背景色和undefined的无材质效果，'#f2f1f3f5'的背景色属性生效
        .systemMaterial(this.isSupported ? new uiMaterial.ImmersiveMaterial({
          style: uiMaterial.ImmersiveStyle.REGULAR,
        }) : undefined)

        Column() {
        }
        .systemMaterialStyle()
        .backgroundColor(this.isSupported ? Color.Transparent :
          $r('sys.color.comp_background_emphasize')) // 背景色写到systemMaterial之前，在支持沉浸式材质的低算力设备上，沉浸式材质中包含的背景色效果最终生效
        // 在支持沉浸式材质的设备上，设置透明的背景色和带赋色的沉浸式材质，带赋色的沉浸式材质后设置生效；在不支持沉浸式材质的设备上，设置资源值的背景色和undefined的无材质效果，资源值的背景色属性生效
        .systemMaterial(this.isSupported ? new uiMaterial.ImmersiveMaterial({
          style: uiMaterial.ImmersiveStyle.REGULAR,
          materialColor: $r('sys.color.comp_background_emphasize'),
        }) : undefined)

        Column() {
        }
        .systemMaterialStyle()
        .backgroundColor($r('sys.color.comp_background_emphasize')) // 背景色写到systemMaterial之前，在支持沉浸式材质的低算力设备上，沉浸式材质中包含的背景色效果最终生效
        // 在支持沉浸式材质的设备上，如果是高算力或中算力设备，后设置的沉浸式材质会清除背景色效果为透明色，使用材质效果；如果是低算力设备，后设置的沉浸式材质中包含的背景色效果覆盖了backgroundColor属性的效果，使用材质颜色
        // 在不支持沉浸式材质的设备上，设置systemMaterial无作用，资源值的背景色属性生效
        .systemMaterial(new uiMaterial.ImmersiveMaterial({
          style: uiMaterial.ImmersiveStyle.REGULAR,
          materialColor: $r('sys.color.comp_background_emphasize')
        }))
      }
      .justifyContent(FlexAlign.End)
    }
    .backgroundColor('#99000000')
    .width('100%')
    .height(this.titleHeight)
  }

  build() {
    Stack() {
      // $r('app.media.invert')需要替换为开发者所需的图像资源文件
      Image($r('app.media.invert'))

      Navigation() {
        Column() {
          Text(`MaterialLevel: ${this.materialLevel}`)
            .fontSize(16)

          Text(`IsImmersiveMaterialSupported: ${this.isSupported}`)
            .fontSize(16)
        }
        .backgroundColor(Color.White)
        .margin({ top: 100 })
        .padding(15)
      }
      .title({ builder: this.CustomMenuBuilder(), height: this.titleHeight })
    }
    .width('100%')
    .height('100%')
  }
}
```

在支持沉浸式材质的高算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/c6-xbZE4TfqvoNTV1FqQlg/zh-cn_image_0000002801148744.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F280195AE0123B4EA6A22270DF32581CBEC399E17E43F9C87538D1812757E01E)

在支持沉浸式材质的中算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/3dmASzbEQd6ADZNJCAzUVQ/zh-cn_image_0000002829708599.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D80DFEF29CF18EF77939BED3D3D901EC613C05A5E31D7A9ED05689FABA37538)

在支持沉浸式材质的低算力设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/22yTDAa4RlCrYN2RRcArRw/zh-cn_image_0000002829748543.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AE9C1A86AD9CBE3BC3DE4E464863B1462161D40E872E0F918DD100A00C63262)

在不支持沉浸式材质的设备上表现：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/8sj3oEM-RF64TDUiYTQfTw/zh-cn_image_0000002801308688.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060835Z&HW-CC-Expire=31536000000&HW-CC-Sign=499B7F98790D5C056E6C6F5BA86A93155B12EE2B53002D466759CFA02053F809)

