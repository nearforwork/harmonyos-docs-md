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
|DEFAULT|0|默认|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/2FAQqkLwTSCLXwsQCGDPpA/zh-cn_image_0000002812587852.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7B3F6F26E90020B1C64C21521D3CFEF84AF0D732217779A3A378D64F96EEC52)|
|EAST|1|向东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/Prcm4kvAQcmbW1QAR8xsIA/zh-cn_image_0000002812747856.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A0A6ADC13D481A0D94B9C0860955005191117329A96CC8616319BE088BE7439)|
|WEST|2|向西箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/0csR0tllT_2hpR632qVdHg/zh-cn_image_0000002840747699.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=50BFFDBB4982D575BDCD594A9786A5EBEE2B51DCEDC4A2AEFCDADE1E18F74F34)|
|SOUTH|3|向南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/yL9aiOtBS1iH_i6pjLdcUg/zh-cn_image_0000002840627713.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=59E226370FA739DC0F88EF28DF6E0A8A3D2198C03AB3CCDEE7ACD5CB498508E9)|
|NORTH|4|向北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/U9LhTcEYS3anZh2102fFnw/zh-cn_image_0000002812587854.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=96F2F13B40874D4C173870C4B0C7514DCF3F15FA723677A7A220E94D20635997)|
|WEST_EAST|5|向西东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/L7BlG1-mSvWFGd80U0Mvtg/zh-cn_image_0000002812747858.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D1017C3D85F096F3535FDFB92AE94BC797A1E2B0E822E12235295AC65EC6B60)|
|NORTH_SOUTH|6|向北南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/kOvmnuFcQ1auDPJqKqaGSQ/zh-cn_image_0000002840747701.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ACCDBB4B553A7E895962F246126913AF72C3ACF5E776AB62601FF1245957EA2)|
|NORTH_EAST|7|向东北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/ExTr2eeNREyW-nSwqwr8FA/zh-cn_image_0000002840627715.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B3F35A9489BF72A8DE67C132ADEED6DC03579AAC0A08A62441921FD96308C3C)|
|NORTH_WEST|8|向西北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/ABqOaEk7RnSIjUU8xmZ5gg/zh-cn_image_0000002812587856.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=F72A3BACFB2B55459455E1BAEE94AC16BDD57F825E03A02EB1AE109EE4829180)|
|SOUTH_EAST|9|向东南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/Z-EIE2esRmuV7R4BbyNDFg/zh-cn_image_0000002812747860.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEEDD48101B6CC0C3831A4E05AD815EFD33FFB6971627B37860EE0E9C9761630)|
|SOUTH_WEST|10|向西南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/AVYWXXRtTCujwSFz4nmc2w/zh-cn_image_0000002840747703.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=C29940FE713DC52375F26D719BB6D9103A2A5F66FDA58848C7C8F4F68394CFA7)|
|NORTH_EAST_SOUTH_WEST|11|东北西南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/VrGi6pj0SQ6XASTOWQ6_Bg/zh-cn_image_0000002840627717.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=4734C304B2FE77D1B72A23716672CEC71D92EA4112F0E7A29DA7B6DFA9A5766C)|
|NORTH_WEST_SOUTH_EAST|12|西北东南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/SsgxODhvRPuDhJDLz4BV2w/zh-cn_image_0000002812587858.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E74B569CB2B58FA67A31116503F9C440EB6C8692936B89E48006843EF25D939)|
|CROSS|13|准确选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/kxzq6YenQR2yto_BAW4sig/zh-cn_image_0000002812747862.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=83E08BBCEA15273C54CCBA3AC0861E6D75F70256056BD22C5B2F3811AD1B7B3E)|
|CURSOR_COPY|14|复制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/JS5R_BvIRfyMjnSoE6nr9g/zh-cn_image_0000002840747705.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=83EB8E40902D70442AC4536EC9ADD95EE67B59DE10E3A91F085779798D61CC5F)|
|CURSOR_FORBID|15|不可用|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/oanyDsfXT6-QEyoSx0MQkQ/zh-cn_image_0000002840627719.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9FDA603C3492AA77641499DAAA99CB37223050E454A2481B6A3557F88D30C22)|
|COLOR_SUCKER|16|取色器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/r1MaJpXUQjSOVPG_1VaeFQ/zh-cn_image_0000002812587860.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5BCEBD47D6FE70D231D93ECDB6E2EDA7AC10A074A8C03FE54C24E5BCE6F0FF5)|
|HAND_GRABBING|17|并拢的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/YnjOMPOcSkmubojfKKcdOA/zh-cn_image_0000002812747864.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A0AB51051F0B1F9AF80FFE49896C81198D6521A900E0AE8BAA997827BEA0A39)|
|HAND_OPEN|18|张开的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/rISnko9uQse8eiSEqzq7zg/zh-cn_image_0000002840747707.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=62271C83E7238F6F3C95CA0336E1351FE68C7E72468B1C87E1680A98A5649822)|
|HAND_POINTING|19|手形指针|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/d9vq6g-8R_qmkPSRqCXBWQ/zh-cn_image_0000002840627721.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E744B6E9D81CDEFA7956153095661C0D4882F529F3C9A727445EDD84483AA9E)|
|HELP|20|帮助选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/KgIF3B5SQguGteeU9j58pw/zh-cn_image_0000002812587862.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=04EC0776B634358E9BBBD809965EC6CD67C8175808DCB686D693EB1693CDFEDC)|
|MOVE|21|移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/M7ghhMuPR7qTIg8NWxb17A/zh-cn_image_0000002812747866.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E81B6137A0D3F7D897EE98DC0F85FD49024BFD553540B846EAC6D7A5B86E471)|
|RESIZE_LEFT_RIGHT|22|内部左右调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/gKW_wA4jRTOnjVQLuFoK9g/zh-cn_image_0000002840747709.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EA14ABFE9B8274E8A3370BF7B7B5774095F99E1E4121BB6E3AC53A35167EB09)|
|RESIZE_UP_DOWN|23|内部上下调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/txvpjes0Tb677kD5MRQOvA/zh-cn_image_0000002840627723.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6C7695D90B7C31E56D35248C978832DD5FCE9AC87264CF03059795B43C9ED04)|
|SCREENSHOT_CHOOSE|24|截图十字准星|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/b6fq5aIiSh2Ux8IxlLCx0g/zh-cn_image_0000002812587864.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=76B51ACF672E8F1876149F9EE38655ECC630BC6DA36D6946D403306CCF3902D3)|
|SCREENSHOT_CURSOR|25|截图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/DNfK9xYbSZCP6pBbMCUaXg/zh-cn_image_0000002812747868.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=8471A95D61AAFC88B1116EB317236B9659138CE7E732AD8007E1BDB9270514E5)|
|TEXT_CURSOR|26|文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/51jphQW9Rj6rFErazu_ykw/zh-cn_image_0000002840747711.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=B654340FE04ADE128DEFAD526DBFC920871FC902D6908C3788ADF1FF750F7437)|
|ZOOM_IN|27|放大|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/8tb9VBMOSra0hMn60jRonw/zh-cn_image_0000002840627725.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=012F7672AF8FD6E540870FD10A4F232086AF6C796CAD08478D37E77AC1071C48)|
|ZOOM_OUT|28|缩小|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/8wQIzPRaTBu4f2p3W3ffOQ/zh-cn_image_0000002812587866.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AB7393B1CBB0055890E102D5F7F80766F14B67776AB1C225B6CD417C4F140B1)|
|MIDDLE_BTN_EAST|29|向东滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/sXGpfas_S22xwgNbXk7tdg/zh-cn_image_0000002812747870.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=B566017F3236F14FA0676B07076982B1A20FC54EA972568BA480484B77758BA4)|
|MIDDLE_BTN_WEST|30|向西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/w0oPB61RRxqOJV7e70rW9A/zh-cn_image_0000002840747713.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F58B2E9E6FE2B0B9605994AC16333BF43FA9E058B5E9C78F801DE0F733DFC2B)|
|MIDDLE_BTN_SOUTH|31|向南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/9JZnnME4RrOy0lGbblSORg/zh-cn_image_0000002840627727.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5771C9FA98C5BF425286E0CA51E2BFDA1868E5C4E0432A0035F3D26EFACB826)|
|MIDDLE_BTN_NORTH|32|向北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/a34r0XlPS7qoWA6da3q2Tw/zh-cn_image_0000002812587868.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=782804E999C893D790EEA97EDB5BC706E4D3B42A4A944C4D75CF82F3E212F986)|
|MIDDLE_BTN_NORTH_SOUTH|33|向南北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/Sn5DiBmpRUia-zQ6u82SHw/zh-cn_image_0000002812747872.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=325799A0FCE651138D9D687336FB538C6934FD7C568D5344054745C890167BCB)|
|MIDDLE_BTN_NORTH_EAST|34|向东北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/GrlxcUyuQX6uwJtT4IYEEw/zh-cn_image_0000002840747715.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=629E7A45B006584DDB18C09DD07CA31DF0BFAF672A0E128BA9E6FA33C98AAA0E)|
|MIDDLE_BTN_NORTH_WEST|35|向西北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/dtSb-qhGQAOICRzbtKmpJw/zh-cn_image_0000002840627729.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F104CE27552870A5050B4BE3B6B61E004FD45563B80FA72A2B28E38FA2DD0DE)|
|MIDDLE_BTN_SOUTH_EAST|36|向东南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/O6ssdwW6SReAcsceJMZqww/zh-cn_image_0000002812587870.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DC2D557E2592A5FA097EE07A9349E9C0DAE2FEA8DC2C73FC0C7DEDE7E48A926)|
|MIDDLE_BTN_SOUTH_WEST|37|向西南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/Ai3T1AIiSTOmTc7FZl08cw/zh-cn_image_0000002812747874.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=92B96377CD0A942EF3C61098D6375C3FC4A5A89ADD6E934BD34F92A2DFE2B016)|
|MIDDLE_BTN_NORTH_SOUTH_WEST_EAST|38|四向锥形移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/Wwwb3rFIRh2EGlZzNaUsQA/zh-cn_image_0000002840747717.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC48B8F2358CDF659609DDBEE3200FA6ADF1B933DCD364D4F634810FE450D672)|
|HORIZONTAL_TEXT_CURSOR^10+^|39|水平文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/PeDQ8mhkRnuyZDWGj6k-pA/zh-cn_image_0000002840627731.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=A337248DAC5C3A5191DECB57F6557B91EF205AB4C627D9C80869ABF6D735AD80)|
|CURSOR_CROSS^10+^|40|十字光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/7EvdM_n3T2CyZN5a4JjUPA/zh-cn_image_0000002812587872.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEBCC7DC3FA7A18CD0274DAACE05C399FA1B4F766D2634AF717663476E8107E2)|
|CURSOR_CIRCLE^10+^|41|圆形光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/6PWzId4lTzekexBBCEbfrQ/zh-cn_image_0000002812747876.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BE1980145F4FE10F66D7E5DFCE48E8FDD8C6B51937F4D1D5B388B91DEBD9625)|
|LOADING^10+^|42|正在载入动画光标 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/wqBSgRojRRGYRFE8rQCR5A/zh-cn_image_0000002840747719.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=554E14163D56C9F9F06FC3ECE85D7A8954782D2A9F037A2EA29F4B54589A5F81)|
|RUNNING^10+^|43|后台运行中动画光标 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/o7DmR0KmRRSJECr_XftRug/zh-cn_image_0000002840627733.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=337B6487D06ACEA23723E5D09E0E6DE75033131A0AE5113E20C085D8FFE76E48)|
|MIDDLE_BTN_EAST_WEST^18+^|44|向东西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/GGKYiCPzQmGVLJimnWoR0g/zh-cn_image_0000002812587874.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF69A3F1023C1C2581A1BC9A1A7478E3D5A08E36605C83C84BE8636697FE60CC)|
|RUNNING_LEFT^22+^|45|后台运行中动画光标（拓展1）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/vciMaGVKSTazdyH1eE86cA/zh-cn_image_0000002812747878.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=77BBBBF93A24C79694EC7AEC293C48CCD6C6171A042D0263660A7830EC61BE1F)|
|RUNNING_RIGHT^22+^|46|后台运行中动画光标（拓展2）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/3W9bkFZCS96lkd-tPG8lqw/zh-cn_image_0000002840747721.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFA05B225ACA36F2DADF622862D6258D51C7948C8BB0F6C30081F23A1DAF4AEE)|
|AECH_DEVELOPER_DEFINED_ICON^22+^|47|圆形自定义光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/2EIYRoUcTT-GLMsoTEUkFQ/zh-cn_image_0000002840627735.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=62EF57420DDB43C2707571310D7901AC1C6A4A4813E0E457887FD5217B0D414F)|
|SCREENRECORDER_CURSOR^20+^|48|录屏光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/-Ksx00VnRw2bv7eEtxWtXw/zh-cn_image_0000002812587876.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE0AFB31297AD0BBFDBCD7A42501B991472F230AC656C76EF612E306800E4BA3)|
|LASER_CURSOR^22+^|49|悬浮光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Fv6tCmRsR6WErFpetNFnSQ/zh-cn_image_0000002812747880.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D70D9D87F6F5130120646A63F231318D3101D088AD40AF0CEC7E02BB36BB0ED)|
|LASER_CURSOR_DOT^22+^|50|点击光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/kTzW6-yPRBOReSQOY-eTaw/zh-cn_image_0000002840747723.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB181EE54706075E409AFA0CE35AFEE749676E8BDD1CF963B3E7DCE2FF3BFED1)|
|LASER_CURSOR_DOT_RED^22+^|51|激光笔光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/X9n7WGShTWWdvDGiF22d4Q/zh-cn_image_0000002840627737.png?HW-CC-KV=V1&HW-CC-Date=20261221T083222Z&HW-CC-Expire=31536000000&HW-CC-Sign=105C533EA9F6368EA5E88C3A4FF2D714616F6AB7E26872DC16D0F0E424F895C3)|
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

