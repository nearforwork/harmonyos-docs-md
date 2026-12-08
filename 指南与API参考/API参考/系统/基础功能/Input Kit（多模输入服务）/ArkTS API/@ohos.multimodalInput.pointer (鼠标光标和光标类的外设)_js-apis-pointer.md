# @ohos.multimodalInput.pointer (鼠标光标和光标类的外设)

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

本模块提供鼠标光标和光标类型外设的管理功能，用于查询和设置鼠标光标和光标类型外设的相关属性。
> 说明
>
> * 本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

> phone | 2in1 | tablet | tv

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';
```

## pointer.setPointerVisible

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

setPointerVisible(visible: boolean, callback: AsyncCallback<void>): void

设置光标显示/隐藏状态，此状态作用于当前进程的所有窗口。光标在屏幕上的实际显示/隐藏效果还受渲染服务进程影响。使用callback异步回调。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-------|:------------------|:-|:----------------------------------------|
|visible|boolean|是|当前窗口鼠标光标是否显示。true表示显示，false表示不显示。|
|callback|AsyncCallback<void>|是|回调函数。当设置鼠标光标显示状态成功，err为undefined，否则为错误对象。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
|801|Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported. 适用版本：18+|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          try {
            // 设置鼠标指针可见性
            pointer.setPointerVisible(true, (error: BusinessError) => {
              if (error) {
                console.error(`Failed to set pointer cursor visible, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
                return;
              }
              console.info(`Succeeded in setting pointer cursor visible.`);
            });
          } catch (error) {
            console.error(`Failed to set pointer cursor visible, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
          }
        });
    }
  }
}
```

## pointer.setPointerVisible

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

setPointerVisible(visible: boolean): Promise<void>

设置光标显示/隐藏状态，此状态作用于当前进程的所有窗口。光标在屏幕上的实际显示/隐藏效果还受渲染服务进程影响。使用Promise异步回调。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:------|:------|:-|:--------------------------------|
|visible|boolean|是|当前窗口鼠标光标是否显示。true表示显示，false表示不显示。|

**返回值**：

|类型|说明|
|:------------|:---------------|
|Promise<void>|Promise对象，无返回结果。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
|801|Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported. 适用版本：18+|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          try {
            // 设置鼠标指针可见性
            pointer.setPointerVisible(false).then(() => {
              console.info(`Succeeded in setting pointer cursor visible.`);
            }).catch((error: BusinessError) => {
              console.error(`Failed to set pointer cursor, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
            })
          } catch (error) {
            console.error(`Failed to set pointer cursor, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
          }
        })
    }
  }
}
```

## pointer.setPointerVisibleSync^10+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

setPointerVisibleSync(visible: boolean): void

设置光标显示/隐藏状态，此状态作用于当前进程的所有窗口。光标在屏幕上的实际显示/隐藏效果还受渲染服务进程影响。函数调用方式为同步方式。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:------|:------|:-|:--------------------------------|
|visible|boolean|是|当前窗口鼠标光标是否显示。true表示显示，false表示不显示。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          try {
            // 同步设置鼠标指针可见性
            pointer.setPointerVisibleSync(false);
            console.info(`Succeeded in setting pointer cursor visible.`);
          } catch (error) {
            console.error(`Failed to set pointer cursor visible, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
          }
        })
    }
  }
}
```

## pointer.isPointerVisible

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

isPointerVisible(callback: AsyncCallback<boolean>): void

获取当前窗口的显示/隐藏状态，此状态反映的是多模进程对此窗口所在进程的光标显示/隐藏状态，并非真实的光标显示/隐藏情况，光标是否正确显示/隐藏还受渲染服务进程影响，使用callback异步回调。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-------|:---------------------|:-|:----------------------------------------------------------------------|
|callback|AsyncCallback<boolean>|是|回调函数。当获取鼠标光标显示状态成功，err为undefined，data为鼠标光标状态（true为显示，false为隐藏）；否则为错误对象。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          try {
            // 查询鼠标指针是否可见
            pointer.isPointerVisible((error: BusinessError, visible: boolean) => {
              if (error) {
                console.error(`Failed to get pointer visible, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
                return;
              }
              console.info(`Succeeded in getting pointer visible, visible: ${JSON.stringify(visible)}.`);
            });
          } catch (error) {
            console.error(`Failed to get pointer visible, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
          }
        })
    }
  }
}
```

## pointer.isPointerVisible

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

isPointerVisible(): Promise<boolean>

获取当前窗口的显示/隐藏状态，此状态反映的是多模进程对此窗口所在进程的光标显示/隐藏状态，并非真实的光标显示/隐藏情况，光标是否正确显示/隐藏还受渲染服务进程影响，使用Promise异步回调。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**返回值**：

|类型|说明|
|:---------------|:----------------------------------------------|
|Promise<boolean>|Promise对象。返回true表示鼠标光标为显示状态；返回false表示鼠标光标为隐藏状态。|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          try {
            // 查询鼠标指针是否可见
            pointer.isPointerVisible().then((visible: boolean) => {
              console.info(`Succeeded in getting pointer visible, visible: ${JSON.stringify(visible)}.`);
            }).catch((error: BusinessError) => {
              console.error(`Failed to get pointer, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
            })
          } catch (error) {
            console.error(`Failed to get pointer visible, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
          }
        })
    }
  }
}
```

## pointer.isPointerVisibleSync^10+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

isPointerVisibleSync(): boolean

获取当前窗口的显示/隐藏状态，此状态反映的是多模进程对此窗口所在进程的光标显示/隐藏状态，并非真实的光标显示/隐藏情况，光标是否正确显示/隐藏还受渲染服务进程影响，函数调用使用同步方式。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**返回值**：

|类型|说明|
|:------|:------------------------------------|
|boolean|返回鼠标光标显示或隐藏状态。true代表显示状态，false代表隐藏状态。|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          try {
            let visible: boolean = pointer.isPointerVisibleSync();
            console.info(`Succeeded in getting pointer visible, visible: ${JSON.stringify(visible)}.`);
          } catch (error) {
            console.error(`Failed to get pointer visible, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
          }
        })
    }
  }
}
```

## pointer.getPointerStyle

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

getPointerStyle(windowId: number, callback: AsyncCallback<PointerStyle>): void

获取指定窗口的鼠标样式类型，此接口仅支持获取本应用进程内窗口的鼠标样式类型，使用callback异步回调。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-------|:-------------------------------------------|:-|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|windowId|number|是|窗口ID。取值范围为大于等于-1的整数，取值为-1时表示全局窗口。 窗口ID合法并且对应窗口存在时，返回窗口的鼠标光标样式。 窗口ID合法但窗口不存在时，默认返回全局鼠标光标样式。 如果通过[setPointerStyle](#pointersetpointerstyle)接口为不存在的窗口设置了鼠标光标样式，使用本接口可以正常获取到该光标样式。|
|callback|AsyncCallback<[PointerStyle](#pointerstyle)>|是|回调函数。当获取鼠标样式类型成功时，err为undefined，data为鼠标样式类型；否则为错误对象。在特定场景（在设置自定义光标样式的窗口上获取样式）下返回DEVELOPER_DEFINED_ICON。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          // 获取应用内最近一个窗口
          window.getLastWindow(this.getUIContext().getHostContext(), (error: BusinessError, win: window.Window) => {
            if (error) {
              console.error(`Failed to obtain the top window, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
              return;
            }
            let windowId = win.getWindowProperties().id;
            if (windowId < 0) {
              console.info(`Invalid windowId.`);
              return;
            }
            try {
              // 获取鼠标指针样式
              pointer.getPointerStyle(windowId, (error: BusinessError, style: pointer.PointerStyle) => {
                if (error) {
                  console.error(`Failed to get pointer style, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
                  return;
                }
                console.info(`Succeeded in getting pointer style, style: ${JSON.stringify(style)}.`);
              });
            } catch (error) {
              console.error(`Failed to get pointer style, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
            }
          });
        })
    }
  }
}
```

## pointer.getPointerStyle

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

getPointerStyle(windowId: number): Promise<PointerStyle>

获取鼠标样式类型，此接口仅支持获取本应用进程内窗口的鼠标样式类型，使用Promise异步回调。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-------|:-----|:-|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|windowId|number|是|窗口ID。取值范围为大于等于-1的整数，取值为-1时表示全局窗口。 窗口ID合法并且对应窗口存在时，返回窗口的鼠标光标样式。 窗口ID合法但窗口不存在时，默认返回全局鼠标光标样式。 如果通过[setPointerStyle](#pointersetpointerstyle-1)接口为不存在的窗口设置了鼠标光标样式，使用本接口可以正常获取到该光标样式。|

**返回值**：

|类型|说明|
|:-------------------------------------|:------------------|
|Promise<[PointerStyle](#pointerstyle)>|Promise对象，返回鼠标样式类型。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          // 获取应用内最近一个窗口
          window.getLastWindow(this.getUIContext().getHostContext(), (error: BusinessError, win: window.Window) => {
            if (error.code) {
              console.error(`Failed to obtain the top window, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
              return;
            }
            let windowId = win.getWindowProperties().id;
            if (windowId < 0) {
              console.info(`Invalid windowId.`);
              return;
            }
            try {
              // 获取鼠标指针样式
              pointer.getPointerStyle(windowId).then((style: pointer.PointerStyle) => {
                console.info(`Succeeded in getting pointer style, style: ${JSON.stringify(style)}.`);
              }).catch((error: BusinessError) => {
                console.error(`Failed to get pointer style, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
              });
            } catch (error) {
              console.error(`Failed to get pointer style, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
            }
          });
        })
    }
  }
}
```

## pointer.getPointerStyleSync^10+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

getPointerStyleSync(windowId: number): PointerStyle

查询指定窗口的鼠标样式类型，如向东箭头、向西箭头、向南箭头、向北箭头等。此接口仅支持获取本应用进程内窗口的鼠标样式类型。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-------|:-----|:-|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|windowId|number|是|窗口ID。取值范围为大于等于-1的整数，取值为-1时表示全局窗口。 窗口ID合法并且对应窗口存在时，返回窗口的鼠标光标样式。 窗口ID合法但窗口不存在时，默认返回全局鼠标光标样式。 如果通过[setPointerStyleSync](#pointersetpointerstylesync10)接口为不存在的窗口设置了鼠标光标样式，使用本接口可以正常获取到该光标样式。|

**返回值**：

|类型|说明|
|:----------------------------|:--------|
|[PointerStyle](#pointerstyle)|返回鼠标样式类型。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          let windowId = -1;
          try {
            let style: pointer.PointerStyle = pointer.getPointerStyleSync(windowId);
            console.info(`Succeeded in getting pointer style, style: ${JSON.stringify(style)}.`);
          } catch (error) {
            console.error(`Failed to get pointer style, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
          }
        })
    }
  }
}
```

## pointer.setPointerStyle

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

setPointerStyle(windowId: number, pointerStyle: PointerStyle, callback: AsyncCallback<void>): void

设置指定窗口的鼠标样式类型，此接口仅支持设置本应用进程内窗口的鼠标样式类型，如需通过UIExtensionAbility进程设置宿主窗口的鼠标样式类型，请参阅[setCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-cursorcontroller#setcursor12)，使用callback异步回调。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-----------|:----------------------------|:-|:---------------------------------------------------------------------------------------------------------------------------------|
|windowId|number|是|窗口ID。取值范围为大于等于0的整数。 窗口ID合法并且对应窗口存在时，可以设置窗口的鼠标光标样式。 窗口ID合法但窗口不存在时，也可以设置鼠标光标样式。 设置结果可通过[getPointerStyle](#pointergetpointerstyle)获取。|
|pointerStyle|[PointerStyle](#pointerstyle)|是|鼠标样式。 不能传入DEVELOPER_DEFINED_ICON作为参数。|
|callback|AsyncCallback<void>|是|回调函数。当设置鼠标样式类型成功，err为undefined，否则为错误对象。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|202|Permission verification failed. A non-system application calls a system API.|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          // 获取应用内最近一个窗口
          window.getLastWindow(this.getUIContext().getHostContext(), (error: BusinessError, win: window.Window) => {
            if (error.code) {
              console.error(`Failed to obtain the top window, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
              return;
            }
            let windowId = win.getWindowProperties().id;
            if (windowId < 0) {
              console.info(`Invalid windowId.`);
              return;
            }
            try {
              // 设置鼠标指针样式
              pointer.setPointerStyle(windowId, pointer.PointerStyle.CROSS, error => {
                console.info(`Succeeded in setting pointer style.`);
              });
            } catch (error) {
              console.error(`Failed to set pointer style, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
            }
          });
        })
    }
  }
}
```

## pointer.setPointerStyle

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

setPointerStyle(windowId: number, pointerStyle: PointerStyle): Promise<void>

设置指定窗口的鼠标样式类型，此接口仅支持设置本应用进程内窗口的鼠标样式类型，如需通过UIExtensionAbility进程设置宿主窗口的鼠标样式类型，请参阅[setCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-cursorcontroller#setcursor12)，使用Promise异步回调。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-----------|:----------------------------|:-|:-----------------------------------------------------------------------------------------------------------------------------------|
|windowId|number|是|窗口ID。取值范围为大于等于0的整数。 窗口ID合法并且对应窗口存在时，可以设置窗口的鼠标光标样式。 窗口ID合法但窗口不存在时，也可以设置鼠标光标样式。 设置结果可通过[getPointerStyle](#pointergetpointerstyle-1)获取。|
|pointerStyle|[PointerStyle](#pointerstyle)|是|鼠标样式。不能传入DEVELOPER_DEFINED_ICON作为参数。|

**返回值**：

|类型|说明|
|:------------|:---------------|
|Promise<void>|Promise对象，无返回结果。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|202|Permission verification failed. A non-system application calls a system API.|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          // 获取应用内最近一个窗口
          window.getLastWindow(this.getUIContext().getHostContext(), (error: BusinessError, win: window.Window) => {
            if (error.code) {
              console.error(`Failed to obtain the top window, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
              return;
            }
            let windowId = win.getWindowProperties().id;
            if (windowId < 0) {
              console.info(`Invalid windowId.`);
              return;
            }
            try {
              // 设置鼠标指针样式
              pointer.setPointerStyle(windowId, pointer.PointerStyle.CROSS).then(() => {
                console.info(`Succeeded in setting pointer style.`);
              }).catch((error: BusinessError) => {
                console.error(`Failed to set pointer style, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
              });
            } catch (error) {
              console.error(`Failed to set pointer style, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
            }
          });
        })
    }
  }
}
```

## pointer.setPointerStyleSync^10+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

setPointerStyleSync(windowId: number, pointerStyle: PointerStyle): void

设置指定窗口的鼠标样式类型，使用同步方式返回结果。此接口仅支持设置本应用进程内窗口的鼠标样式类型，如需通过UIExtensionAbility进程设置宿主窗口的鼠标样式类型，请参阅[setCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-cursorcontroller#setcursor12)。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-----------|:----------------------------|:-|:-------------------------------------------------------------------------------------------------------------------------------------------|
|windowId|number|是|窗口ID。取值范围为大于等于0的整数。 窗口ID合法并且对应窗口存在时，可以设置窗口的鼠标光标样式。 窗口ID合法但窗口不存在时，也可以设置鼠标光标样式。 设置结果可通过[getPointerStyleSync](#pointergetpointerstylesync10)获取。|
|pointerStyle|[PointerStyle](#pointerstyle)|是|鼠标样式。不能传入DEVELOPER_DEFINED_ICON作为参数。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|202|Permission verification failed. A non-system application calls a system API.|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          // 获取应用内最近一个窗口
          window.getLastWindow(this.getUIContext().getHostContext(), (error: BusinessError, win: window.Window) => {
            if (error.code) {
              console.error(`Failed to obtain the top window, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
              return;
            }
            let windowId = win.getWindowProperties().id;
            if (windowId < 0) {
              console.info(`Invalid windowId.`);
              return;
            }
            try {
              // 同步设置鼠标指针样式
              pointer.setPointerStyleSync(windowId, pointer.PointerStyle.CROSS);
              console.info(`Succeeded in setting pointer style.`);
            } catch (error) {
              console.error(`Failed to set pointer style, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
            }
          });
        })
    }
  }
}
```

## PrimaryButton^10+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

鼠标主键类型。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

|名称|值|说明|
|:----|:-|:----|
|LEFT|0|鼠标左键。|
|RIGHT|1|鼠标右键。|

## RightClickType^10+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

右键菜单的触发方式。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

|名称|值|说明|
|:-------------------------------------------|:-|:-----------------------|
|TOUCHPAD_RIGHT_BUTTON|1|按压触控板右键区域。|
|TOUCHPAD_LEFT_BUTTON|2|按压触控板左键区域。|
|TOUCHPAD_TWO_FINGER_TAP|3|双指轻击或双指按压触控板。|
|TOUCHPAD_TWO_FINGER_TAP_OR_RIGHT_BUTTON^20+^|4|双指轻击或双指按压触控板、或按压触控板右键区域。|
|TOUCHPAD_TWO_FINGER_TAP_OR_LEFT_BUTTON^20+^|5|双指轻击或双指按压触控板、或按压触控板左键区域。|

## PointerStyle

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

鼠标光标样式类型。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

|名称|值|说明|图示|
|:-------------------------------|:---|:---------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|DEFAULT|0|默认|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/zcPVIGjASKmF3De7Gef2Sg/zh-cn_image_0000002829749763.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BE10064F746C0B471B8C0E7373B09707FEADFEE5453E347582392DAA7D0AB92)|
|EAST|1|向东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/a20jqtesTpSR_BXmQ6bScA/zh-cn_image_0000002801309910.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=504A1034C3EB8D9584F0FCF2B168CA99866AC01050EA7586D83057D473A29E2B)|
|WEST|2|向西箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/SweBOoh2T76qjkIFajFUTg/zh-cn_image_0000002801149966.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D23EB48B6E5936712223B0077912E9EA19E119BF63C19FF0D47A444A0C8CF72)|
|SOUTH|3|向南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/LBci98C5ScqRbF0pRRyG6w/zh-cn_image_0000002829709821.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=858BFB86E3EB2D9278149E2743F00AB1175F14F2720B68DB85863782AC63CCB0)|
|NORTH|4|向北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/UEjQVU5OQGq3ZVggHPkeKg/zh-cn_image_0000002829749765.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=47CC151A31981059D7CDF67C2AAF56F2DA7D0776F42EB0072322819DADB10A6F)|
|WEST_EAST|5|向西东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/WVyD8XadQUqXhq1-xjsJCA/zh-cn_image_0000002801309914.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=3308501B019D008CEE54BE5C80B6E4308CDBB2F70765B9D7B4D35F15A4C4A382)|
|NORTH_SOUTH|6|向北南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/-xSSz1m4Txy-BYTJ5CiJAw/zh-cn_image_0000002801149968.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=0432096A9EC65E02F314E7149B2D904B05A89A61DA2DD8A0E744FD6133CFF371)|
|NORTH_EAST|7|向东北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/X6LfIYNaQeWonNaLiIJ0RQ/zh-cn_image_0000002829709825.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=379AF039F4469934BC34A4B377E45E7A76971F924B07F6937E2D372DC16F5D85)|
|NORTH_WEST|8|向西北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/EM9WasreTRW7V332g6Vq4A/zh-cn_image_0000002829749769.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D6B431F2AC9F8A84B66C1E638E84CC5282D426481CE3DE893BDC0C5DDDFAA94)|
|SOUTH_EAST|9|向东南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/52bNQ3TWSoC0GQlo9Vbf5A/zh-cn_image_0000002801309916.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DF33D1419CB0FB227E91660BDAB489D59435143EBF1F7A55BB5CF2CA7AF441B)|
|SOUTH_WEST|10|向西南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/3VfCpMuhT3m6NFP2I80c3w/zh-cn_image_0000002801149972.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0E6FE02D45A083B5219361F3D9CBAD5AB4A933026AC6307987D0796212AC254)|
|NORTH_EAST_SOUTH_WEST|11|东北西南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/fdJEvIWgQX-OxZCzut4rrQ/zh-cn_image_0000002829709827.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=F82CCFB7DDD93504180EA890D6D0027D01B8EA1FF8E02EAA32EE4F0B9554C3CE)|
|NORTH_WEST_SOUTH_EAST|12|西北东南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/7z_40C_STSS3Ay8OdbytJg/zh-cn_image_0000002829749771.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=270CA58F40B9E445AB2D1C6D84CB9E25CA9D4918CECA55C978BDEF5EAB4C5080)|
|CROSS|13|准确选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/_47nq3UrSi6aSVD3Cf0shw/zh-cn_image_0000002801309920.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=B949C6006F89840FFBBE7C34A38F260CB3ACAE736687E8EF614BA98A22ECBABF)|
|CURSOR_COPY|14|复制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/C-axWwbLS-SOqilUPtTBXA/zh-cn_image_0000002801149974.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=9885E039A1F8768D8ADA041012486C0872A5784D8EA774927F31AD67C6A26FD4)|
|CURSOR_FORBID|15|不可用|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/AnZFdoCgSUmbCYU5XFwKyg/zh-cn_image_0000002829709829.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=73D23A9280542B45984776A696269C5AF3CBFF3902C789234AFDA540C0E5E851)|
|COLOR_SUCKER|16|取色器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/vKXVMu3ITsmZEdr4SaA8yA/zh-cn_image_0000002829749775.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBB2C42540F4D04E5AEBCB0B05F70E5C77AD7C8B171A4FBBCBF1537958C7F0AB)|
|HAND_GRABBING|17|并拢的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/kJR4AAj5QkiLjV1BGO5HgQ/zh-cn_image_0000002801309922.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE04E815AB06AEE1FFFB904FC02C43C1BD986B759DBFA056296B2DB0FADD5FD8)|
|HAND_OPEN|18|张开的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/T0orku7dSRednC25TX4xcA/zh-cn_image_0000002801149978.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D3688E7528DE670E3455FC146E017CED2E4FF2DF0E62BD48D5E959A1C75498E)|
|HAND_POINTING|19|手形指针|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/VV1ClEY5RuCX7Iy9ju9D3w/zh-cn_image_0000002829709833.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C5FE9DA82C3A96DB58033C12132168A827EC975A8F7223B3FA84B34C8BA6452)|
|HELP|20|帮助选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/qFQvWV4gRLeqK_9ShVSPnQ/zh-cn_image_0000002829749777.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=032FF53A1E0F841EE6BA0213797AF68609A6283BF8F01E0B47B5376B5A8CE082)|
|MOVE|21|移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/w74-O10ER-SRzavPvmvwJg/zh-cn_image_0000002801309926.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=76919EDDF3B095020AFB3236AC67D3C94B63754018D3F4BAF191833AF492C9D4)|
|RESIZE_LEFT_RIGHT|22|内部左右调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/4XFoJYMjTG-kWgKaXvbedg/zh-cn_image_0000002801149980.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED8131B24BAFAB241CBD268593698DADA76439B954550BA4DDE3C46FDFE1A1A0)|
|RESIZE_UP_DOWN|23|内部上下调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/9g4YEzY4Q-qO5YZ7uUGZZQ/zh-cn_image_0000002829709835.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=A579EAE1C75DE33D76E83191E25DAA20E3D83BD464AEE92349B6CFD14219FB7D)|
|SCREENSHOT_CHOOSE|24|截图十字准星|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/k-6ZjJmWSWaDYmdKpkN5Cg/zh-cn_image_0000002829749781.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=B22154650CF74D851B43D58E7639CFA5D5F66A5ED65DC71CAF71204E21860788)|
|SCREENSHOT_CURSOR|25|截图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/-zY-h2bBRt6NzuSw0Xfp5A/zh-cn_image_0000002801309928.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=07D8EEC9927D3230AE135995977B64D267CCD56238F3177A41C24B3CD60C3C51)|
|TEXT_CURSOR|26|文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/pCTaNdDITcC9I26uhmUUIA/zh-cn_image_0000002801149982.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF2C7129D2CEDBA5A39A3B65E41209D058F5E62A803D1EC99490E5CDA79BAAAA)|
|ZOOM_IN|27|放大|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/I6FIgmVvS7CB-25lACnpIQ/zh-cn_image_0000002829709841.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=FADE87169F6CD0BD558EDA4DF8926B956AEDB2F0F17FDBBBC1DC433D3EF6B5D9)|
|ZOOM_OUT|28|缩小|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/77e958dxRg-idBthwKUJUg/zh-cn_image_0000002829749783.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=30D3C335E3500759DD1F2C65A2B8B421BAD7658063F5714A66134007C17EBDC0)|
|MIDDLE_BTN_EAST|29|向东滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/alSCBVZJSPC1QjokC_weFw/zh-cn_image_0000002801309930.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6E40AAF8D445BD272C0D719D6CE93CBA38CB5DFDE5E242E3FDCB31FA4CCD48A)|
|MIDDLE_BTN_WEST|30|向西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/g6SJ3oUTTWWLamVoPEIzXQ/zh-cn_image_0000002801149986.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=731169B05C842F6056D24CF1BDB1EA12724396F10A7A35B28D571BDDCC355823)|
|MIDDLE_BTN_SOUTH|31|向南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/CzLsu-kkTySPrzQ_q2f2Jw/zh-cn_image_0000002829709843.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=B41800F1ED76B2380985FBBD544C0CD61ACB413CFD5CBC40AFDB9A5D07043A3F)|
|MIDDLE_BTN_NORTH|32|向北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/J90dW5sOQI-86qb4MDCDog/zh-cn_image_0000002829749787.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=92A1A320A70EA04AD79756F0B2E837944F90A0576384F2AB9522EBE55485733C)|
|MIDDLE_BTN_NORTH_SOUTH|33|向南北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/ix-RUjmIRv-CtU0BdEMOiA/zh-cn_image_0000002801309934.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=586495B1D7CA40D8487C926ACAF265DA92CE84D280CC92921BA8AB3239F88983)|
|MIDDLE_BTN_NORTH_EAST|34|向东北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/b9HUt3WYQQO2H3f2cAX6xw/zh-cn_image_0000002801149988.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=14A22771345E3F80008FF037AE8E5499F4394EA0AF41339938BED862AF3FBD17)|
|MIDDLE_BTN_NORTH_WEST|35|向西北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/zt8JAQQeTleAXsXxbZBYEQ/zh-cn_image_0000002829709847.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA2A30AFD612FE7724CF482B1B2B0B16029C9C819C8995C91F5747062458F617)|
|MIDDLE_BTN_SOUTH_EAST|36|向东南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/cwQuzeWuTNyBz8zGgp9E5A/zh-cn_image_0000002829749789.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=457EDD493F4D4D838C7816FD84FFCABE354352CFE0C822027971C003D62DD4DD)|
|MIDDLE_BTN_SOUTH_WEST|37|向西南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/DCCuifKARsivFne18BXgnQ/zh-cn_image_0000002801309936.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDBCCEF357948EAC89780728C23FFF51BB7F0B2F8920C3644C807CE8B963FDE3)|
|MIDDLE_BTN_NORTH_SOUTH_WEST_EAST|38|四向锥形移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/VsVdC7IOQC2z5KqOmIAv9w/zh-cn_image_0000002801149992.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=94A952B8161337AABE4AD1635CA11BFD97881D0FE11CF54F66C86B0C549AA339)|
|HORIZONTAL_TEXT_CURSOR^10+^|39|水平文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/9y4emfnxSqeyqX9uXI4gKg/zh-cn_image_0000002829709849.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D879F7029A8C6AF96577B8765708AA3A5EBA5A9BC9F1331A58BE3AC69B6D170)|
|CURSOR_CROSS^10+^|40|十字光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/A6tkFlwMRj6qWCbNTQmuyg/zh-cn_image_0000002829749791.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=7375296298C011FE317322C3AA30E57E9BBDF72B0A7EE7233EDF5E44B0C543C2)|
|CURSOR_CIRCLE^10+^|41|圆形光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/ytjnUT-qTHi20rBdVxxMvQ/zh-cn_image_0000002801309940.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F99136362C2181C33415240C7EFB3ECA409616F48599431132D2835372DDF16)|
|LOADING^10+^|42|正在载入动画光标 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/xbhtuSteSduNNbwPcBt5hA/zh-cn_image_0000002801149994.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C2C99682AD63EDEC9D4D21418DACFB1E81457ADAC1C367F2EA417EF59D8F3E9)|
|RUNNING^10+^|43|后台运行中动画光标 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/6pZ9tjOQSzu4BAXpbth8Bg/zh-cn_image_0000002829709851.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=72BD7791D32F9928E6E6B4589F78B7782B329BD9ACB12675E4AF1E019C4B9C10)|
|MIDDLE_BTN_EAST_WEST^18+^|44|向东西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/-t8GS86eTMWwMJQ_sHFblQ/zh-cn_image_0000002829749795.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=6025DBF0E29991E7611C0A0C9C717533C1E19F9E4055CFF262E5586D495BB149)|
|RUNNING_LEFT^22+^|45|后台运行中动画光标（拓展1）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/whzec8qDS8-Bb8glLAN1hQ/zh-cn_image_0000002801309942.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=93E76CAFD0A96934B160954209F0009214E23F12656CFF74A0BA241552AF4815)|
|RUNNING_RIGHT^22+^|46|后台运行中动画光标（拓展2）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/oY8-N4uBRxam6XDuN8BfBA/zh-cn_image_0000002801149998.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2532F3642F1B40007D414DE8BBF67E400DA6A4A6EC165ECCDE5D19FB3BF8B24)|
|AECH_DEVELOPER_DEFINED_ICON^22+^|47|圆形自定义光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/9kjnE1p9Q0aGLB4ilXfDoA/zh-cn_image_0000002829709855.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DD6463147BB7A570031B25138D8926808B46CE8D12B2D4D24C3E7A26745886E)|
|SCREENRECORDER_CURSOR^20+^|48|录屏光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/NN8nLvBaS52ZnIstXSgPNQ/zh-cn_image_0000002829749797.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=97F80CC103167B4BE3A4E5880DA7534BD7411AAB413A80FACAB128BD6EA87868)|
|LASER_CURSOR^22+^|49|悬浮光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/hvb3IzAuQfCwDe5STZ6jaA/zh-cn_image_0000002801309946.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C81289E4F89CF8CBC20844DA08B5920FE634DFA83BC57BC778DAF2F526AEDA7)|
|LASER_CURSOR_DOT^22+^|50|点击光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/cUCMT9yuR7WbWJo0CpijgA/zh-cn_image_0000002801150000.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A43EA14BDD89D6B584CE2BF8D2352B9239D043BE03E2DC882CDA5D79A8652F3)|
|LASER_CURSOR_DOT_RED^22+^|51|激光笔光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/HrwY23itTv2LInDqlCXPxw/zh-cn_image_0000002829709857.png?HW-CC-KV=V1&HW-CC-Date=20261208T060853Z&HW-CC-Expire=31536000000&HW-CC-Sign=86D9860B58B5B09B7D02819D3A5CE83B7513665270C0A1D2655433053D1BD8F3)|
|DEVELOPER_DEFINED_ICON^22+^|-100|自定义光标，开发者可使用[setCustomCursor](#pointersetcustomcursor15)设置自定义光标，不支持使用[setPointerStyle](#pointersetpointerstyle-1)直接设置。|自定义光标样式，通过接口设置。该参数用于getPointerStyle在特定场景（在设置自定义光标样式的窗口上获取样式）下返回数据，不能作为setCustomCursor、setPointerStyle接口入参使用。|

## pointer.setCustomCursor^11+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

setCustomCursor(windowId: number, pixelMap: image.PixelMap, focusX?: number, focusY?: number): Promise<void>

设置指定窗口的自定义光标样式，此接口仅支持设置本应用进程内窗口的自定义光标样式，如需通过UIExtensionAbility进程设置宿主窗口的自定义光标样式，请参阅[setCustomCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-cursorcontroller#setcustomcursor)，使用Promise异步回调。

应用窗口布局改变、热区切换、页面跳转、光标移出再回到窗口、光标在窗口不同区域移动，以上场景可能导致光标切换回系统样式，需要开发者重新设置光标样式。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-------|:------------------------------------------------------------------------------------------------------------|:-|:----------------------------------|
|windowId|number|是|窗口ID。取值为大于0的整数。|
|pixelMap|[image.PixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-image-pixelmap)|是|自定义光标资源。|
|focusX|number|否|自定义光标焦点x，取值范围：大于等于0，默认为0，单位为像素（px）。|
|focusY|number|否|自定义光标焦点y，取值范围：大于等于0，默认为0，单位为像素（px）。|

**返回值**：

|类型|说明|
|:------------|:---------------|
|Promise<void>|Promise对象，无返回结果。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { image } from '@kit.ImageKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          // app_icon为示例资源，请开发者根据实际需求配置资源文件。
          this.getUIContext()?.getHostContext()?.resourceManager.getMediaContent(
            $r('app.media.app_icon').id, (error: BusinessError, svgFileData: Uint8Array) => {
            const svgBuffer: ArrayBuffer = svgFileData.buffer.slice(0);
            let svgImageSource: image.ImageSource = image.createImageSource(svgBuffer);
            let svgDecodingOptions: image.DecodingOptions = { desiredSize: { width: 50, height: 50 } };
            // 创建PixelMap
            svgImageSource.createPixelMap(svgDecodingOptions).then((pixelMap) => {
              window.getLastWindow(this.getUIContext().getHostContext(), (error: BusinessError, win: window.Window) => {
                let windowId = win.getWindowProperties().id;
                try {
                  pointer.setCustomCursor(windowId, pixelMap).then(() => {
                    console.info(`Succeeded in setting custom cursor.`);
                  });
                } catch (error) {
                  console.error(`Failed to set custom cursor, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
                }
              });
            }).catch((error: BusinessError) => {
                console.error(`Failed to create pixel map promise, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
              });
          });
        })
    }
  }
}
```

## CustomCursor^15+^

> phone 15+ | 2in1 15+ | tablet 15+ | tv 19+

自定义光标资源。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

|名称|类型|只读|可选|说明|
|:-------|:------------------------------------------------------------------------------------------------------------|:-|:-|:--------------------------------------------------------------------|
|pixelMap|[image.PixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-image-pixelmap)|否|否|自定义光标。最小限制为资源图本身的最小限制。最大限制为256 x 256px。|
|focusX|number|否|是|自定义光标焦点的水平坐标。该坐标受自定义光标大小的限制。最小值为0，最大值为资源图的宽度最大值，该参数缺省时默认为0，单位为像素（px）。|
|focusY|number|否|是|自定义光标焦点的垂直坐标。该坐标受自定义光标大小的限制。最小值为0，最大值为资源图的高度最大值，该参数缺省时默认为0，单位为像素（px）。|

## CursorConfig^15+^

> phone 15+ | 2in1 15+ | tablet 15+ | tv 19+

自定义光标配置。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

|名称|类型|只读|可选|说明|
|:-----------|:------|:-|:-|:------------------------------------------------------------------------------|
|followSystem|boolean|否|否|是否根据系统设置调整光标大小。false表示使用自定义光标样式大小，true表示根据系统设置调整光标大小，可调整范围为：[光标资源图大小, 256×256]。|

## pointer.setCustomCursor^15+^

> phone 15+ | 2in1 15+ | tablet 15+ | tv 19+

setCustomCursor(windowId: number, cursor: CustomCursor, config: CursorConfig): Promise<void>

设置指定窗口的自定义光标样式，此接口仅支持设置本应用进程内窗口的自定义光标样式，如需通过UIExtensionAbility进程设置宿主窗口的自定义光标样式，请参阅[setCustomCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-cursorcontroller#setcustomcursor)，使用Promise异步回调。

应用窗口布局改变、热区切换、页面跳转、光标移出再回到窗口、光标在窗口不同区域移动，以上场景可能导致光标切换回系统样式，需要开发者重新设置光标样式。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-------|:------------------------------|:-|:---------------------------------------------------------------------------------------------|
|windowId|number|是|窗口ID。取值为大于0的整数。|
|cursor|[CustomCursor](#customcursor15)|是|自定义光标资源。|
|config|[CursorConfig](#cursorconfig15)|是|自定义光标配置，用于配置是否根据系统设置调整光标大小。如果CursorConfig中followSystem设置为true，则光标大小的可调整范围为：[光标资源图大小, 256×256]。|

**返回值**：

|类型|说明|
|:------------|:---------------|
|Promise<void>|Promise对象，无返回结果。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)和[鼠标光标错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-pointer)。

|错误码ID|错误信息|
|:-------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Abnormal windowId parameter passed in. 2. Abnormal pixelMap parameter passed in; 3. Abnormal focusX parameter passed in.4. Abnormal focusY parameter passed in.|
|26500001|Invalid windowId. Possible causes: The window id does not belong to the current process.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { image } from '@kit.ImageKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          // app_icon为示例资源，请开发者根据实际需求配置资源文件。
          this.getUIContext()?.getHostContext()?.resourceManager.getMediaContent(
            $r('app.media.app_icon').id, (error: BusinessError, svgFileData: Uint8Array) => {
            const svgBuffer: ArrayBuffer = svgFileData.buffer.slice(0);
            let svgImageSource: image.ImageSource = image.createImageSource(svgBuffer);
            let svgDecodingOptions: image.DecodingOptions = { desiredSize: { width: 50, height: 50 } };
            // 创建PixelMap
            svgImageSource.createPixelMap(svgDecodingOptions).then((pixelMap) => {
              // 获取应用内最近一个窗口
              window.getLastWindow(this.getUIContext().getHostContext(), (error: BusinessError, win: window.Window) => {
                let windowId = win.getWindowProperties().id;
                try {
                  // 设置自定义光标
                  pointer.setCustomCursor(windowId, { pixelMap: pixelMap, focusX: 25, focusY: 25 },
                    { followSystem: false }).then(() => {
                    console.info(`Succeeded in setting custom cursor.`);
                  });
                } catch (error) {
                  console.error(`Failed to set custom cursor, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
                }
              });
            }).catch((error: BusinessError) => {
                console.error(`Failed to create pixel map promise, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
              });
          });
        })
    }
  }
}
```

## pointer.setCustomCursorSync^11+^

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+

setCustomCursorSync(windowId: number, pixelMap: image.PixelMap, focusX?: number, focusY?: number): void

设置指定窗口的自定义光标样式，使用同步方式进行设置。此接口仅支持设置本应用进程内窗口的自定义光标样式，如需通过UIExtensionAbility进程设置宿主窗口的自定义光标样式，请参阅[setCustomCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-cursorcontroller#setcustomcursor)。

应用窗口布局改变、热区切换、页面跳转、光标移出再回到窗口、光标在窗口不同区域移动，以上场景可能导致光标切换回系统样式，需要开发者重新设置光标样式。

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-------|:------------------------------------------------------------------------------------------------------------|:-|:----------------------------------|
|windowId|number|是|窗口ID。取值为大于0的整数。|
|pixelMap|[image.PixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-image-pixelmap)|是|自定义光标资源。|
|focusX|number|否|自定义光标焦点x，取值范围：大于等于0，默认为0，单位为像素（px）。|
|focusY|number|否|自定义光标焦点y，取值范围：大于等于0，默认为0，单位为像素（px）。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { image } from '@kit.ImageKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          // app_icon为示例资源，请开发者根据实际需求配置资源文件。
          this.getUIContext()?.getHostContext()?.resourceManager.getMediaContent(
            $r('app.media.app_icon').id, (error: BusinessError, svgFileData: Uint8Array) => {
            const svgBuffer = svgFileData.buffer;
            let svgImageSource: image.ImageSource = image.createImageSource(svgBuffer);
            // 光标图片宽高
            let svgDecodingOptions: image.DecodingOptions = { desiredSize: { width: 50, height: 50 } };
            // 创建PixelMap
            svgImageSource.createPixelMap(svgDecodingOptions).then((pixelMap) => {
              // 获取应用内最近一个窗口
              window.getLastWindow(this.getUIContext().getHostContext(), (error: BusinessError, win: window.Window) => {
                let windowId = win.getWindowProperties().id;
                try {
                  // 同步设置自定义光标
                  pointer.setCustomCursorSync(windowId, pixelMap, 25, 25);
                  console.info(`Succeeded in setting custom cursor sync.`);
                } catch (error) {
                  console.error(`Failed to set custom cursor sync, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
                }
              });
            }).catch((error: BusinessError) => {
              console.error(`Failed to create pixel map promise, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
            });
          });
        }
      )
    }
  }
}
```

## pointer.getTouchpadScrollDirection

> phone 26.0.1+ | 2in1 26.0.1+ | tablet 26.0.1+ | tv 26.0.1+

getTouchpadScrollDirection(callback: AsyncCallback<boolean>): void

获取触控板滚轴方向，使用callback异步回调。

**起始版本：** 26.0.1

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**参数**：

|参数名|类型|必填|说明|
|:-------|:---------------------|:-|:--------------------------------------------------------------|
|callback|AsyncCallback<boolean>|是|回调函数。当获取触控板滚轴方向成功，err为undefined，state为true表示与手指滑动的方向一致；否则为错误对象。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          try {
            // 获取触控板滚轴方向
            pointer.getTouchpadScrollDirection((error: BusinessError, state: boolean) => {
              if (error) {
                console.error(`Failed to get touchpad scroll direction, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
                return;
              }
              console.info(`Succeeded in getting touchpad scroll direction, state: ${JSON.stringify(state)}.`);
            });
          } catch (error) {
            console.error(`Failed to get touchpad scroll direction, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
          }
        })
    }
  }
}
```

## pointer.getTouchpadScrollDirection

> phone 26.0.1+ | 2in1 26.0.1+ | tablet 26.0.1+ | tv 26.0.1+

getTouchpadScrollDirection(): Promise<boolean>

获取触控板滚轴方向，使用Promise异步回调。

**起始版本：** 26.0.1

**系统能力**：SystemCapability.MultimodalInput.Input.Pointer

**返回值**：

|类型|说明|
|:---------------|:----------------------------------------------------------------------|
|Promise<boolean>|Promise对象。返回true表示触控板滚轴方向与手指滑动的方向一致；返回false表示触控板滚轴方向与手指滑动的方向相反。默认为true。|

**错误码**：

以下错误码的详细介绍请参见[通用错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal)。

|错误码ID|错误信息|
|:----|:----------------------------------------------------------------------------------------------------------------------------------------------|
|401|Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|

**示例**：

```js
import { pointer } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  build() {
    RelativeContainer() {
      Text()
        .onClick(() => {
          try {
            // 获取触控板滚轴方向
            pointer.getTouchpadScrollDirection().then((state: boolean) => {
              console.info(`Succeeded in getting touchpad scroll direction, state: ${JSON.stringify(state)}.`);
            }).catch((error: BusinessError) => {
              console.error(`Failed to get touchpad scroll direction, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
            })
          } catch (error) {
            console.error(`Failed to get touchpad scroll direction, Code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}.`);
          }
        })
    }
  }
}
```

