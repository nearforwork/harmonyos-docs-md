# 弹出框 (Dialog)

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

弹出框是一种模态窗口，用于临时展示用户需关注的信息或待处理的操作，同时保持当前上下文环境。用户必须完成交互才能退出该模式。
> 说明
>
> * 该组件从API version 10开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> * 该组件仅可在Stage模型下使用。
>
> * 如果Dialog设置[通用属性](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-component-general-attributes)和[通用事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-component-general-events)，编译工具链会额外生成节点__Common__，并将通用属性或通用事件挂载在__Common__上，而不是直接应用到Dialog本身。这可能导致开发者设置的通用属性或通用事件不生效或不符合预期，因此，不建议Dialog设置通用属性和通用事件。

## 导入模块

> phone | 2in1 | tablet | tv | car | wearable

```ts
import { TipsDialog, SelectDialog, ConfirmDialog, AlertDialog, LoadingDialog, CustomContentDialog } from '@kit.ArkUI';
```

## 子组件

> phone | 2in1 | tablet | tv | car | wearable

无

## TipsDialog

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

TipsDialog({controller: CustomDialogController, imageRes: ResourceStr | PixelMap, imageSize?: SizeOptions, title?: ResourceStr, content?: ResourceStr, checkTips?: ResourceStr, isChecked?: boolean, checkAction?: (isChecked: boolean) => void, onCheckedChange?: Callback<boolean>, primaryButton?: ButtonOptions, secondaryButton?: ButtonOptions, theme?: Theme | CustomTheme, themeColorMode?: ThemeColorMode})

提示弹出框，用于提醒用户关注特定事项或进行确认操作。

**装饰器类型：**@CustomDialog

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|装饰器类型|说明|
|:-------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-|:----|:------------------------------------------------------------------------------------------------------------------------------------------------------------|
|controller|[CustomDialogController](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-custom-dialog-box#customdialogcontroller)|是|-|提示弹出框控制器，用于控制弹出框的显示和隐藏。 **说明：** 未使用@Require装饰，构造时不强制校验参数。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|imageRes|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr) | [PixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-image-pixelmap)|是|-|展示的图片。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|imageSize|[SizeOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#sizeoptions)|否|-|自定义图片尺寸。 默认值：64*64vp **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|title|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|-|提示弹出框标题。 默认不设置或设置为undefined，弹出框标题不显示。 **说明：** 标题超过两行会显示"..."。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|content|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|-|提示弹出框内容。 默认不设置或设置为undefined，弹出框内容不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|checkTips|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|-|checkbox的提示内容。 默认不设置或设置为undefined，提示内容不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|isChecked|boolean|否|@Prop|isChecked为true时，表示checkbox已选中，isChecked为false时，表示未选中。 默认值：false **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|checkAction^12+^|(isChecked: boolean) => void|否|-|checkbox的选中状态改变事件。isChecked为true时，表示checkbox已选中，isChecked为false时，表示checkbox未选中。 **说明：** 推荐使用onCheckedChange^12+^。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|onCheckedChange^12+^|[Callback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#callback12)<boolean>|否|-|checkbox的选中状态改变事件回调。回调参数类型为boolean，true表示checkbox已选中，false表示checkbox未选中。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|primaryButton|[ButtonOptions](#buttonoptions)|否|-|提示弹出框左侧按钮。 默认不设置或设置为undefined，左侧按钮不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|secondaryButton|[ButtonOptions](#buttonoptions)|否|-|提示弹出框右侧按钮。 默认不设置或设置为undefined，右侧按钮不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|theme^12+^|[Theme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#theme) | [CustomTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#customtheme)|否|-|主题信息，可以是CustomTheme或从onWillApplyTheme中获取的Theme实例。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|themeColorMode^12+^|[ThemeColorMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-foreground-blur-style#themecolormode枚举说明)|否|-|自定义弹出框深浅色模式。 默认值：ThemeColorMode.SYSTEM **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|

## SelectDialog

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

SelectDialog({controller: CustomDialogController, title: ResourceStr, content?: ResourceStr, selectedIndex?: number, confirm?: ButtonOptions, radioContent: Array<SheetInfo>, theme?: Theme | CustomTheme, themeColorMode?: ThemeColorMode})

选择类弹出框，弹框中以列表或网格的形式提供可选的内容。

**装饰器类型：**@CustomDialog

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|说明|
|:------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-|:------------------------------------------------------------------------------------------------------|
|controller|[CustomDialogController](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-custom-dialog-box#customdialogcontroller)|是|选择弹出框控制器，用于控制弹出框的显示和隐藏。 **说明：** 未使用@Require装饰，构造时不强制校验参数。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|title|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|是|选择弹出框标题。 **说明：** 标题超过两行会显示"..."。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|content|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|选择弹出框内容。 默认不设置或设置为undefined，弹出框内容不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|selectedIndex|number|否|选择弹出框的选中项。 取值范围：大于等于-1的整数。 默认值：-1，没有选中项。若设置数值小于-1，按没有选中项处理。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|confirm|[ButtonOptions](#buttonoptions)|否|选择弹出框底部按钮。 默认不设置或设置为undefined，底部按钮不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|radioContent|Array<[SheetInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-action-sheet#sheetinfo对象说明)>|是|选择弹出框的子项内容列表，每个选择项支持设置文本和选中的回调事件。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|theme^12+^|[Theme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#theme) | [CustomTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#customtheme)|否|主题信息，可以是CustomTheme或从onWillApplyTheme中获取的Theme实例。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|themeColorMode^12+^|[ThemeColorMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-foreground-blur-style#themecolormode枚举说明)|否|自定义弹出框深浅色模式。 默认值：ThemeColorMode.SYSTEM **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|

## ConfirmDialog

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

ConfirmDialog({controller: CustomDialogController, title: ResourceStr, content?: ResourceStr, checkTips?: ResourceStr, isChecked?: boolean, onCheckedChange?: Callback<boolean>, primaryButton?: ButtonOptions, secondaryButton?: ButtonOptions, theme?: Theme | CustomTheme, themeColorMode?: ThemeColorMode})

信息确认类弹出框，用于在操作未正确执行（如网络错误、电池电量过低），或未正确操作时（如指纹录入）反馈错误或提示信息。

**装饰器类型：**@CustomDialog

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|装饰器类型|说明|
|:-------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-|:----|:------------------------------------------------------------------------------------------------------------------------------|
|controller|[CustomDialogController](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-custom-dialog-box#customdialogcontroller)|是|-|确认弹出框控制器，用于控制弹出框的显示和隐藏。 **说明：** 未使用@Require装饰，构造时不强制校验参数。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|title|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|是|-|确认弹出框标题。 **说明：** 标题超过两行会显示"..."。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|content|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|-|确认弹出框内容。 默认不设置或设置为undefined，确认弹出框内容不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|checkTips|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|-|checkbox的提示内容。 默认不设置或设置为undefined，checkbox的提示内容不显示。 **说明：** 当提示内容不设置时，checkbox也会显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|isChecked|boolean|否|@Prop|isChecked为true时，表示checkbox已选中，isChecked为false时，表示未选中。 默认值：false **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|onCheckedChange^12+^|[Callback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#callback12)<boolean>|否|-|checkbox的选中状态改变事件回调。回调参数类型为boolean，true表示checkbox已选中，false表示checkbox未选中。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|primaryButton|[ButtonOptions](#buttonoptions)|否|-|确认弹出框左侧按钮。 默认不设置或设置为undefined，确认弹出框左侧按钮不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|secondaryButton|[ButtonOptions](#buttonoptions)|否|-|确认弹出框右侧按钮。 默认不设置或设置为undefined，确认弹出框右侧按钮不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|theme^12+^|[Theme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#theme) | [CustomTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#customtheme)|否|-|主题信息，可以是CustomTheme或从onWillApplyTheme中获取的Theme实例。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|themeColorMode^12+^|[ThemeColorMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-foreground-blur-style#themecolormode枚举说明)|否|-|自定义弹出框深浅色模式。 默认值：ThemeColorMode.SYSTEM **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|

## AlertDialog

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

AlertDialog({controller: CustomDialogController, primaryTitle?: ResourceStr, secondaryTitle?: ResourceStr, content: ResourceStr, primaryButton?: ButtonOptions, secondaryButton?: ButtonOptions, theme?: Theme | CustomTheme, themeColorMode?: ThemeColorMode})

警告类弹出框，用于在触发一个将产生严重后果的不可逆操作（如删除、重置、取消编辑、停止等）时进行警告。

**装饰器类型：**@CustomDialog

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|说明|
|:------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-|:--------------------------------------------------------------------------------------------------------------|
|controller|[CustomDialogController](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-custom-dialog-box#customdialogcontroller)|是|警告弹出框控制器，用于控制弹出框的显示和隐藏。 **说明：** 未使用@Require装饰，构造时不强制校验参数。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|primaryTitle^12+^|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|警告弹出框一级标题。 默认不设置或设置为undefined，警告弹出框一级标题不显示。 **说明：** 标题超过两行会显示"..."。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|secondaryTitle^12+^|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|警告弹出框二级标题。 默认不设置或设置为undefined，警告弹出框二级标题不显示。 **说明：** 标题超过两行会显示"..."。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|content|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|是|警告弹出框内容。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|primaryButton|[ButtonOptions](#buttonoptions)|否|警告弹出框左侧按钮。 默认不设置或设置为undefined，警告弹出框左侧按钮不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|secondaryButton|[ButtonOptions](#buttonoptions)|否|警告弹出框右侧按钮。 默认不设置或设置为undefined，警告弹出框右侧按钮不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|theme^12+^|[Theme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#theme) | [CustomTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#customtheme)|否|主题信息，可以是CustomTheme或从onWillApplyTheme中获取的Theme实例。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|themeColorMode^12+^|[ThemeColorMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-foreground-blur-style#themecolormode枚举说明)|否|自定义弹出框深浅色模式。 默认值：ThemeColorMode.SYSTEM **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|

## LoadingDialog

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

LoadingDialog({Controller: CustomDialogController, content?: ResourceStr, theme?: Theme | CustomTheme, themeColorMode?: ThemeColorMode})

进度加载类弹出框，用于显示操作执行中的提示信息。

**装饰器类型：**@CustomDialog

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|说明|
|:------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-|:----------------------------------------------------------------------------------------------------|
|Controller|[CustomDialogController](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-custom-dialog-box#customdialogcontroller)|是|加载弹出框控制器，用于控制弹出框的显示和隐藏。 **说明：** 未使用@Require装饰，构造时不强制校验参数。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|content|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|加载弹出框内容。 默认不设置或设置为undefined，加载弹出框内容不显示。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|theme^12+^|[Theme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#theme) | [CustomTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#customtheme)|否|主题信息，可以是CustomTheme或从onWillApplyTheme中获取的Theme实例。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|themeColorMode^12+^|[ThemeColorMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-foreground-blur-style#themecolormode枚举说明)|否|自定义弹出框深浅色模式。 默认值：ThemeColorMode.SYSTEM **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|

## CustomContentDialog^12+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

CustomContentDialog({controller: CustomDialogController, contentBuilder: () => void, primaryTitle?: ResourceStr, secondaryTitle?: ResourceStr, localizedContentAreaPadding?: LocalizedPadding, contentAreaPadding?: Padding, buttons?: ButtonOptions[], theme?: Theme | CustomTheme, themeColorMode?: ThemeColorMode})

自定义内容区弹出框，同时支持定义操作区按钮样式。

**装饰器类型：**@CustomDialog

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|装饰器类型|说明|
|:--------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-|:------------|:----------------------------------------------------------------|
|controller|[CustomDialogController](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-custom-dialog-box#customdialogcontroller)|是|-|弹出框控制器，用于控制弹出框的显示和隐藏。 **说明：** 未使用@Require装饰，构造时不强制校验参数。|
|contentBuilder|() => void|是|@BuilderParam|用于构建弹出框内容区域的组件构建函数。|
|primaryTitle|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|-|弹出框标题。 默认不设置或设置为undefined，弹出框标题不显示。 **说明：** 标题超过两行会显示"..."。|
|secondaryTitle|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|-|弹出框辅助文本。 默认不设置或设置为undefined，弹出框辅助文本不显示。 **说明：** 辅助文本超过两行会显示"..."。|
|localizedContentAreaPadding|[LocalizedPadding](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#localizedpadding12)|否|-|弹出框内容区内边距，支持按语言方向自适应。设置了该属性时，contentAreaPadding不生效。|
|contentAreaPadding|[Padding](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#padding)|否|-|弹出框内容区内边距。设置了localizedContentAreaPadding属性时该属性不生效。|
|buttons|[ButtonOptions](#buttonoptions)[]|否|-|弹出框操作区按钮，最多支持4个按钮。|
|theme|[Theme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#theme) | [CustomTheme](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-theme#customtheme)|否|-|主题信息，可以是CustomTheme或从onWillApplyTheme中获取的Theme实例。|
|themeColorMode|[ThemeColorMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-foreground-blur-style#themecolormode枚举说明)|否|-|自定义弹出框深浅色模式。 默认值：ThemeColorMode.SYSTEM。|

> 说明
>
> 当弹框高度不足时，触发全局滚动的规格为contentBuilder被压缩，压缩至小于100vp时启动全局滚动。
>
> CustomContentDialog内容区的滚动需由开发者自定义，内容区自定义滚动必须配合属性nestedScroll，nestedScroll({ scrollForward: NestedScrollMode.PARALLEL, scrollBackward: NestedScrollMode.PARALLEL })

## PopoverDialog^14+^

> phone 14+ | 2in1 14+ | tablet 14+ | tv 19+ | car 26.0.1+ | wearable 18+

PopoverDialog({visible: boolean, popover: PopoverOptions, targetBuilder: Callback<void>})

跟手弹出框，基于目标组件位置弹出，上述的TipsDialog、SelectDialog、ConfirmDialog、AlertDialog、LoadingDialog、CustomContentDialog都可作为弹出框内容。

**装饰器类型：**@Component

**元服务API：** 从API version 14开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|装饰器类型|说明|
|:------------|:------------------------------------------------------------------------------------------------------|:-|:---------------------|:-----------------------------------------------|
|visible|boolean|是|@Link|是否显示跟手弹出框。true表示显示弹出框，false表示隐藏弹出框。 默认值为false。|
|popover|[PopoverOptions](#popoveroptions14)|是|@Prop @Require|配置跟手弹出框的参数，包含弹出框内容、位置等属性，具体参见PopoverOptions类型说明。|
|targetBuilder|[Callback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#callback12)<void>|是|@Require @BuilderParam|跟手弹出框基于的目标组件构建器函数，用于定义弹出框显示的参考位置组件。|

## ButtonOptions

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | car 26.0.1+ | wearable 18+

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|只读|可选|说明|
|:----------------|:------------------------------------------------------------------------------------------------------------------------------------|:-|:-|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|value|[ResourceStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcestr)|否|否|按钮的内容。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|action|() => void|否|是|按钮的点击事件。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|background|[ResourceColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcecolor)|否|是|按钮的背景色。 默认值跟随buttonStyle。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|fontColor|[ResourceColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#resourcecolor)|否|是|按钮的字体颜色。 默认值跟随buttonStyle。 **元服务API：** 从API version 11开始，该接口支持在元服务中使用。|
|buttonStyle^12+^|[ButtonStyleMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-button#buttonstylemode11枚举说明)|否|是|按钮的样式。 默认值：2in1设备为ButtonStyleMode.NORMAL，其他设备为ButtonStyleMode.TEXTUAL。 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|role^12+^|[ButtonRole](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-button#buttonrole12枚举说明)|否|是|按钮的角色。 默认值：ButtonRole.NORMAL **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|
|defaultFocus^18+^|boolean|否|是|按钮是否设置默认焦点。按钮的实际获焦效果与弹窗内所有按钮的defaultFocus设置情况相关： - true：该按钮是默认焦点，弹窗弹出后焦点默认落在该按钮上。 - false：该按钮不是默认焦点。若弹窗内所有按钮的defaultFocus均显式设置为false，则所有按钮均不默认获焦，焦点停留在弹窗根容器上。 - undefined（未设置）：若弹窗内所有按钮均未设置defaultFocus，或仅有部分按钮设置为false且没有任何按钮设置为true，则默认焦点为显示顺序的第一个按钮，此时按钮上显式设置的false不生效。 缺省时与取值为undefined表现一致。 **元服务API：** 从API version 18开始，该接口支持在元服务中使用。|
|textAlign^24+^|[TextAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#textalign)|否|是|按钮文本的对齐方式。 默认值：TextAlign.Start **元服务API：** 从API version 24开始，该接口支持在元服务中使用。|

> 说明
>
> buttonStyle和role优先级高于fontColor和background。当buttonStyle和role设置的是默认值时，fontColor和background生效。
>
> 若同时给多个按钮设置defaultFocus为true，则默认焦点为这些按钮中显示顺序的第一个按钮。

## PopoverOptions^14+^

> phone 14+ | 2in1 14+ | tablet 14+ | tv 19+ | car 26.0.1+ | wearable 18+

跟手弹出框参数，用于设置弹出框内容、位置属性等。

继承自[CustomPopupOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-popup#custompopupoptions8类型说明)。
> 说明
>
> radius默认值为32vp。

**元服务API：** 从API version 14开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 事件

> phone | 2in1 | tablet | tv | car | wearable

不支持[通用事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-component-general-events)。

## 示例

> phone | 2in1 | tablet | tv | car | wearable

### 示例1（上图下文弹出框）

> phone | 2in1 | tablet | tv | car | wearable

上图下文弹出框，包含imageRes、content等内容。

```ts
import { TipsDialog } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  dialogControllerImage: CustomDialogController = new CustomDialogController({
    builder: TipsDialog({
      imageRes: $r('sys.media.ohos_ic_public_voice'),
      content: '想要卸载这个APP嘛?',
      primaryButton: {
        value: '取消',
        action: () => {
          console.info('Callback when the first button is clicked');
        },
      },
      secondaryButton: {
        value: '删除',
        role: ButtonRole.ERROR,
        action: () => {
          console.info('Callback when the second button is clicked');
        }
      },
      onCheckedChange: () => {
        console.info('Callback when the checkbox is clicked');
      }
    }),
  })

  build() {
    Row() {
      Stack() {
        Column(){
          Button("上图下文弹出框")
            .width(96)
            .height(40)
            .onClick(() => {
              this.dialogControllerImage.open();
            })
        }.margin({bottom: 300})
      }.align(Alignment.Bottom)
      .width('100%').height('100%')
    }
    .backgroundImageSize({ width: '100%', height: '100%' })
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/2dnUr9soTsK1GiGKANYgRA/zh-cn_image_0000002815580310.png?HW-CC-KV=V1&HW-CC-Date=20261225T101743Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9783AF89C1E6680E92947517164C1479BEC93B022CF7BDD2FB677055A4A98CD)

### 示例2（纯列表弹出框）

> phone | 2in1 | tablet | tv | car | wearable

纯列表弹出框，包含selectedIndex、radioContent等内容。

```ts
import { SelectDialog } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  // 设置默认选中radio的index
  radioIndex: number = 0;
  dialogControllerList: CustomDialogController = new CustomDialogController({
    builder: SelectDialog({
      title: '文本标题',
      selectedIndex: this.radioIndex,
      confirm: {
        value: '取消',
        action: () => {},
      },
      radioContent: [
        {
          title: '文本文本文本文本文本',
          action: () => {
            this.radioIndex = 0;
          }
        },
        {
          title: '文本文本文本文本',
          action: () => {
            this.radioIndex = 1;
          }
        },
        {
          title: '文本文本文本文本',
          action: () => {
            this.radioIndex = 2;
          }
        },
      ]
    }),
  })

  build() {
    Row() {
      Stack() {
        Column() {
          Button("纯列表弹出框")
            .width(96)
            .height(40)
            .onClick(() => {
              this.dialogControllerList.open();
            })
        }.margin({ bottom: 300 })
      }
      .align(Alignment.Bottom)
      .width('100%')
      .height('100%')
    }
    .backgroundImageSize({ width: '100%', height: '100%' })
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/TK4qHAmJTgKWX2oBG4tDtA/zh-cn_image_0000002843860053.png?HW-CC-KV=V1&HW-CC-Date=20261225T101743Z&HW-CC-Expire=31536000000&HW-CC-Sign=7482B2DFAC872AC91767CB87DE52C1DE08F9C78E9758A1F1A402B44F8626E68F)

### 示例3（文本与勾选弹出框）

> phone | 2in1 | tablet | tv | car | wearable

文本与勾选弹出框，包含content、checkTips等内容。

```ts
import { ConfirmDialog } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  isChecked: boolean = false;
  dialogControllerCheckBox: CustomDialogController = new CustomDialogController({
    builder: ConfirmDialog({
      title: '文本标题',
      content: '文本文本文本文本文本文本文本文本文本文本文本文本文本文本文本文本文本文本文本',
      // 勾选框选中状态
      isChecked: this.isChecked,
      // 勾选框说明文本
      checkTips: '禁止后不再提示',
      primaryButton: {
        value: '禁止',
        action: () => {},
      },
      secondaryButton: {
        value: '允许',
        action: () => {
          this.isChecked = false;
          console.info('Callback when the second button is clicked');
        }
      },
      onCheckedChange: () => {
        console.info('Callback when the checkbox is clicked');
      },
    }),
    autoCancel: true,
    alignment: DialogAlignment.Bottom
  })

  build() {
    Row() {
      Stack() {
        Column(){
          Button("文本+勾选弹出框")
            .width(96)
            .height(40)
            .onClick(() => {
              this.dialogControllerCheckBox.open();
            })
        }
        .margin({bottom: 300})
      }
      .align(Alignment.Bottom)
      .width('100%')
      .height('100%')
    }
    .backgroundImageSize({ width: '100%', height: '100%' })
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/1-B7_O_iSOW8-OXXa4RiBw/zh-cn_image_0000002843780073.png?HW-CC-KV=V1&HW-CC-Date=20261225T101743Z&HW-CC-Expire=31536000000&HW-CC-Sign=51E2425C334AD25F6E0EB3BEB11CC2AE14D6038FB223785E218C22AD03411E08)

### 示例4（纯文本弹出框）

> phone | 2in1 | tablet | tv | car | wearable

纯文本弹出框，包含primaryTitle、secondaryTitle、content等内容。

```ts
import { AlertDialog } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  dialogControllerConfirm: CustomDialogController = new CustomDialogController({
    builder: AlertDialog({
      primaryTitle: '弹框一级标题',
      secondaryTitle: '弹框二级标题',
      content: '文本文本文本文本文本',
      primaryButton: {
        value: '取消',
        action: () => {
        },
      },
      secondaryButton: {
        value: '确认',
        role: ButtonRole.ERROR,
        action: () => {
          console.info('Callback when the second button is clicked');
        }
      },
    }),
  })

  build() {
    Row() {
      Stack() {
        Column() {
          Button("纯文本弹出框")
            .width(96)
            .height(40)
            .onClick(() => {
              this.dialogControllerConfirm.open();
            })
        }
        .margin({ bottom: 300 })
      }
      .align(Alignment.Bottom)
      .width('100%')
      .height('100%')
    }
    .backgroundImageSize({ width: '100%', height: '100%' })
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/famvCT-xQqiEJRprBOvAeA/zh-cn_image_0000002815740282.png?HW-CC-KV=V1&HW-CC-Date=20261225T101743Z&HW-CC-Expire=31536000000&HW-CC-Sign=4737D75D037E84E37643EECFF9B12A5D34F7E4E556DE44EF4EDC862CCA391380)

### 示例5（进度加载类弹出框）

> phone | 2in1 | tablet | tv | car | wearable

进度加载类弹出框，包含content等内容。

```ts
import { LoadingDialog } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  dialogControllerProgress: CustomDialogController = new CustomDialogController({
    builder: LoadingDialog({
      content: '文本文本文本文本文本...',
    }),
  })

  build() {
    Row() {
      Stack() {
        Column() {
          Button("进度加载类弹出框")
            .width(96)
            .height(40)
            .onClick(() => {
              this.dialogControllerProgress.open();
            })
        }
        .margin({ bottom: 300 })
      }
      .align(Alignment.Bottom)
      .width('100%')
      .height('100%')
    }
    .backgroundImageSize({ width: '100%', height: '100%' })
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/VZhrbQrlT_2JVDzW2wnhhA/zh-cn_image_0000002815580312.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101743Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1A5568EE8CC7C14B2B62C17DCC08384C17AF155997079B0EE9581B5F85A8AC9)

### 示例6（自定义主题风格弹出框）

> phone | 2in1 | tablet | tv | car | wearable

自定义主题风格弹出框，包含content、theme等内容。

```ts
import { CustomColors, CustomTheme, LoadingDialog } from '@kit.ArkUI';

class CustomThemeImpl implements CustomTheme {
  colors?: CustomColors;

  constructor(colors: CustomColors) {
    this.colors = colors;
  }
}

// 自定义内容文字及loading组件主题颜色
class CustomThemeColors implements CustomColors {
  fontPrimary = '#ffd0a300';
  iconSecondary = '#ffd000cd';
}

@Entry
@Component
struct Index {
  @State customTheme: CustomTheme = new CustomThemeImpl(new CustomThemeColors());
  dialogController: CustomDialogController = new CustomDialogController({
    builder: LoadingDialog({
      content: 'text',
      theme: this.customTheme,
    })
  });

  build() {
    Row() {
      Stack() {
        Column() {
          Button("dialog")
            .width(96)
            .height(40)
            .onClick(() => {
              this.dialogController.open();
            })
        }
        .margin({ bottom: 300 })
      }
      .align(Alignment.Bottom)
      .width('100%')
      .height('100%')
    }
    .backgroundImageSize({ width: '100%', height: '100%' })
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/7AVX-XXeQpiHp7f_MGrx8Q/zh-cn_image_0000002843860055.png?HW-CC-KV=V1&HW-CC-Date=20261225T101743Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEDFDB31B4A0721DD0B9D06C33E8EC55EAD31A325465DE1092ABBBD85C5EDFC6)

### 示例7（自定义深浅色模式弹出框）

> phone | 2in1 | tablet | tv | car | wearable

自定义深浅色模式弹出框，包含content、themeColorMode等内容。

```ts
import { LoadingDialog } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  dialogController: CustomDialogController = new CustomDialogController({
    builder: LoadingDialog({
      content: 'Text',
      themeColorMode: ThemeColorMode.DARK, // 设置弹出框深浅色模式为深色模式
    })
  });

  build() {
    Row() {
      Stack() {
        Column() {
          Button("Dialog")
            .width(96)
            .height(40)
            .onClick(() => {
              this.dialogController.open();
            })
        }
        .margin({ bottom: 300 })
      }
      .align(Alignment.Bottom)
      .width('100%')
      .height('100%')
    }
    .backgroundImageSize({ width: '100%', height: '100%' })
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/gMqAAj2oQZ-j_VESEPYanw/zh-cn_image_0000002843780075.png?HW-CC-KV=V1&HW-CC-Date=20261225T101743Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE52D871425403E766850EFF128C62A4DAE356D23475580DEA021818AAA5B9C1)

### 示例8（自定义内容弹出框）

> phone | 2in1 | tablet | tv | car | wearable

支持自定义内容弹出框，包含contentBuilder、buttons等内容。

```ts
import { CustomContentDialog } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  dialogController: CustomDialogController = new CustomDialogController({
    builder: CustomContentDialog({
      primaryTitle: '标题',
      secondaryTitle: '辅助文本',
      contentBuilder: () => {
        this.buildContent();
      },
      buttons: [
        {
          value: '按钮1',
          buttonStyle: ButtonStyleMode.TEXTUAL,
          action: () => {
            console.info('Callback when the button is clicked');
          }
        },
        {
          value: '按钮2',
          buttonStyle: ButtonStyleMode.TEXTUAL,
          role: ButtonRole.ERROR
        }
      ],
    }),
  });

  build() {
    Column() {
      Button("支持自定义内容弹出框")
        .onClick(() => {
          this.dialogController.open();
        })
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
  
  // 自定义弹出框的内容区
  @Builder
  buildContent(): void {
    Column() {
      Text('内容区')
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/pDuo8g5QRkCINGOnMV-Wbw/zh-cn_image_0000002815740284.png?HW-CC-KV=V1&HW-CC-Date=20261225T101743Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF57D0DFA0018E22A2168AFE1EB8DE1DACC7CB64F5D2E85BF8A2DCC7DC1F20C1)

### 示例9（跟手弹出框）

> phone | 2in1 | tablet | tv | car | wearable

从API version 14开始，该示例展示了设置跟手弹出框（警告弹出框为例），包含visible、popover、targetBuilder等内容。

```ts
import { AlertDialog, PopoverDialog, PopoverOptions } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  @State isShow: boolean = false;
  @State popoverOptions: PopoverOptions = {
    builder: () => {
      this.dialogBuilder();
    },
    width: 320,
  }
  
  // 跟手弹出框内容
  @Builder dialogBuilder() {
    AlertDialog({
      content: '跟手弹出框',
      primaryButton: {
        value: '取消',
        action: () => {
          this.isShow = false;
        },
      },
      secondaryButton: {
        value: '确认',
        action: () => {
          this.isShow = false;
        },
      },
    });
  }

  // 跟手弹出框绑定的builder
  @Builder buttonBuilder() {
    Button('跟手弹出框目标组件')
    .onClick(() => {
      this.isShow = true;
    });
  }

  build() {
    Column() {
      PopoverDialog({
        visible: this.isShow,
        popover: this.popoverOptions,
        targetBuilder: () => {
          this.buttonBuilder();
        },
      })
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/CEqXSceoQX6B3RGjcY310A/zh-cn_image_0000002815580314.png?HW-CC-KV=V1&HW-CC-Date=20261225T101743Z&HW-CC-Expire=31536000000&HW-CC-Sign=230C010ACBB87CAED0CBC812FF214ED6F9378A7888596D9DB2FD62C851F876AE)

### 示例10（弹出框按钮设置默认获焦）

> phone | 2in1 | tablet | tv | car | wearable

从API version 18开始，该示例展示了设置默认获焦按钮弹出框（以AlertDialog为例），包含defaultFocus等内容。

```ts
import { AlertDialog } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  dialogController: CustomDialogController = new CustomDialogController({
    builder: AlertDialog({
      primaryTitle: 'AlertDialog',
      secondaryTitle: '副标题',
      content: '第二个按钮设置为默认',
      primaryButton: {
        value: 'DEFAULT',
        action: () => {}
      },
      secondaryButton: {
        value: 'TRUE',
        defaultFocus: true, // 设置该按钮为默认获焦按钮。
        action: () => {}
      },
    })
  });

  build() {
    Row() {
      Stack() {
        Column() {
          Button("AlertDialog")
            .width(96)
            .height(40)
            .onClick(() => {
              this.dialogController.open();
            })
        }
        .margin({ bottom: 300 })
      }
      .align(Alignment.Bottom)
      .width('100%')
      .height('100%')
    }
    .backgroundImageSize({ width: '100%', height: '100%' })
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/91LfO8ZjTvml9XlwIV_L9g/zh-cn_image_0000002843860057.png?HW-CC-KV=V1&HW-CC-Date=20261225T101743Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F44ACF9CBA740840C2AA861A7DB0B060EF44601B00E0BCF14AE4E1DE9272E2F)

