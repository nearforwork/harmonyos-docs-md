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
|DEFAULT|0|默认|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/g_lMLyU7SeSRR7M_1nVUbg/zh-cn_image_0000002815580822.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=210B55C4A0256DF0CACE22E00B6235FE819F8C8B5EF64174DB1757EED9D09B7D)|
|EAST|1|向东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/QyUN5edvQIa2nITD1RJbhQ/zh-cn_image_0000002843860563.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEB270D8E214EB122622E67FBD7A26C6DC5733D22CB9BCFD3E954DE30080C9E8)|
|WEST|2|向西箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/iqqFNQ6TQ8-TN2YdRxiUUg/zh-cn_image_0000002843780583.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BB86EC9031FEEE0621B61644ABB93B95F9AED7433BB69D4E48CB9A822BD4DDE)|
|SOUTH|3|向南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/91FTSOiQSGGtKBZHSjc4nA/zh-cn_image_0000002815740794.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=A06E2EF4051BEB3FBBE12C6870ABCE5E76EE1C642574D45A939B350F911798F9)|
|NORTH|4|向北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/pH5dPpsQSnuL1TtJSEP_tA/zh-cn_image_0000002815580824.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=54AB48267C25E6E8EF62F69BD1E9E8697743CDB1E895FC2BA12B192A93FD6FAC)|
|WEST_EAST|5|向西东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/lCqkHKPRRTqkspoMHN31EQ/zh-cn_image_0000002843860565.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFA2EAA0312F707EAF8120FAEC92227D65363E5FCC05A958397326F6746AECD9)|
|NORTH_SOUTH|6|向北南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/D16oteaPRWqwPZHTKHmKWA/zh-cn_image_0000002843780585.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=0737AB9FBA17AD656D5D7968AD7EFE3D3F7C427D779DEDC018EC061DF7D84034)|
|NORTH_EAST|7|向东北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/uMD62tvNQYCGm0wD6k6X7A/zh-cn_image_0000002815740796.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AE8048C72DC66F940073B3AE111E4737F83274A22267E56F58CFDC08672816D)|
|NORTH_WEST|8|向西北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/nH5xK-YbRxW0XbiWpUJgqg/zh-cn_image_0000002815580826.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1F2B5AEAEDAC6E69E76EE864DBED5DFE2B2E10CEC5F7106CBD27D1417D9B5C0)|
|SOUTH_EAST|9|向东南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/rEcsTTAdS8i6J_fSzyKufQ/zh-cn_image_0000002843860567.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7B786FE6F2FF0F05B53D964DC766BB154B01148C301B6D3B2ADF9BAE3D8E7D2)|
|SOUTH_WEST|10|向西南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/ioFS7WMaQ_qIqaL7tqkWDQ/zh-cn_image_0000002843780587.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC947F046FEB6DFE00D3EDB93D7718E334ED7765FCE00E801D0D12FE75C861F2)|
|NORTH_EAST_SOUTH_WEST|11|东北西南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/0_2VHe4WQAKfo2kFPBc1PA/zh-cn_image_0000002815740798.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=94EF4EB2FE72D54A62E26D4F7FF8576DC29D702A07FD504D4CAB04795D42EF07)|
|NORTH_WEST_SOUTH_EAST|12|西北东南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/F7VNzeFTQraG-KJ0Wy_ZZA/zh-cn_image_0000002815580828.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=1385DFB0ADA91A46522D9A634ADF29218F279370693B2D11F9B4017C86F3C7A4)|
|CROSS|13|准确选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/DKY9T4ySSLqDctXD_TX7lA/zh-cn_image_0000002843860569.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=C76D7B126642E68FC3CBC2E767D88FA0B3FF08B55AEDD4E1073473C7D53183ED)|
|CURSOR_COPY|14|复制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/b7Lb4j5BTSO67fLRJ_i0qg/zh-cn_image_0000002843780589.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEE05A95CBF215366D9DA4103CA65FBC637A695FF6620C5CAFD06771652085D1)|
|CURSOR_FORBID|15|不可用|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/GTYhqhkORgW27-4mgOjMlQ/zh-cn_image_0000002815740800.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB7E2F2CC8556FABBB002722589ACB277241150B656FAD2882EDCBD6269065B3)|
|COLOR_SUCKER|16|取色器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/qVaFgR0USeygznoOA8aZMQ/zh-cn_image_0000002815580830.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=303F1155F228F49D1A28D0A93DD882BBAFA69DB94984C44C035E50C3D35ECCAF)|
|HAND_GRABBING|17|并拢的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/sRArAIxLSSK-QqmGvLsU1g/zh-cn_image_0000002843860571.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=22C06F8296A27D82EB713F569575E01E11462577FAF93CF49E7CED4BB3D62545)|
|HAND_OPEN|18|张开的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/hGF4wP7DRvCbN2ddGTRh1Q/zh-cn_image_0000002843780591.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AF19C8AE1D837F5FC07B1E22B68A24009D9FA9BAF6361131B115ADC042F1AF5)|
|HAND_POINTING|19|手形指针|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/XZAGbd7mRPOT3hkG-4Ndyw/zh-cn_image_0000002815740802.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A54EF0C3F4FF3D44F5307DBEFDD046DB55BFC9455B2B3099C152ABB12B27C84)|
|HELP|20|帮助选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/mHIkCP7WQBSSP3neL-MxwQ/zh-cn_image_0000002815580832.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=90CE919E8CB10A1B5A874E0A8CF24A1496B41BE25A6ABAFDE7E7008DEA2F44FD)|
|MOVE|21|移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/Xry2iMAlTpmXDJ9nbAHIKA/zh-cn_image_0000002843860573.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE93B230CED809E5357263D95CB723630473746C1D9A17C76072A6B1E37E087F)|
|RESIZE_LEFT_RIGHT|22|内部左右调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/cn5eYX_sT7KGWvHaSYYrGw/zh-cn_image_0000002843780593.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=285E19D4901BC732A730E907E80334ABCCBAB7C7629C1400B500C31BA2EA2485)|
|RESIZE_UP_DOWN|23|内部上下调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/8ETlxEjLQQ2X_0M9Sek7xA/zh-cn_image_0000002815740804.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCB29088880ADF204D87CC655D7C9B36B3F335516F64E3BE042C2DD2D1F94933)|
|SCREENSHOT_CHOOSE|24|截图十字准星|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/OuTAC8GhQZWmZZyboVG3lw/zh-cn_image_0000002815580834.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B2E0557D937CEEFF46DF9900250CF5C11484FC798F31B665CA19662E2B5C236)|
|SCREENSHOT_CURSOR|25|截图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/eukAXaeuSoan7iGi7_CTOA/zh-cn_image_0000002843860575.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F7AD27F73BCF994AD23053A325E0CAC1F0486516D2A54F928AD3D9A3314844B)|
|TEXT_CURSOR|26|文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/rBId7dsGS3WoBWpYJRPc2Q/zh-cn_image_0000002843780595.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=08B64F0EF87E9B51C3845A7A9B3EEA7A5A1F70FF30AA0F3642748B11281FAF5D)|
|ZOOM_IN|27|放大|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/jskr3k9OQZm32qiEPcRuZw/zh-cn_image_0000002815740806.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=12129AA8D0A0C901B789E0EF6F9C4580759D2224B5E2E2A498CB6E27B7E3B949)|
|ZOOM_OUT|28|缩小|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/yW3HrBT2RviMGFzg8kZ1Yw/zh-cn_image_0000002815580836.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=84CA79D9B95DF775574A1BCB66E203A27D71DCAE73195D12476966A4CC920048)|
|MIDDLE_BTN_EAST|29|向东滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/JIyhlxf8Q3Crl1uqh-L6uA/zh-cn_image_0000002843860577.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DD886CAD4EE312BCDC766DEE7C9EDC4CB630EA0C9FE77EC5C73B7E284782431)|
|MIDDLE_BTN_WEST|30|向西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/wgm_5nZEQBGX5OnUfX78HQ/zh-cn_image_0000002843780597.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DD9F4E736C4CDD249988D18F59EE633F495EAF518536EC1479F8F2640B24F0A)|
|MIDDLE_BTN_SOUTH|31|向南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/gosfzLIFRhqAUFklquaH8w/zh-cn_image_0000002815740808.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=F51D7CD99BEB2139451CD762735E1F2EFA65CE7E562C8A691ACF824F3639F347)|
|MIDDLE_BTN_NORTH|32|向北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/C7n7VmYhTgCOF632Hj5nUw/zh-cn_image_0000002815580838.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FD182593E6B0163E41CDB944A8A6947D73433F7888FC2F6051A005290200963)|
|MIDDLE_BTN_NORTH_SOUTH|33|向南北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/Aa4Q1uFTRy-kPjjKSrvKjA/zh-cn_image_0000002843860579.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6EA55C7B975019E25A034721B52404DE4FE478E56F8E3DBEDCF4C2932D7B165)|
|MIDDLE_BTN_NORTH_EAST|34|向东北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/qH8_Ej6aQUOcrwMxFeoFig/zh-cn_image_0000002843780599.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D119CE856DE317C23F76E171F39F78389E66CBF32E39A8BAEB2AE317CABB30C)|
|MIDDLE_BTN_NORTH_WEST|35|向西北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/lTbVcWc6QUKhcYg2BU3_MQ/zh-cn_image_0000002815740810.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B2EA57761E07782D362BDCA8110B988729F8BEDE9294E27BBBF0E195CE2775B)|
|MIDDLE_BTN_SOUTH_EAST|36|向东南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/WE1VWpbQSFKG92TTTirLQg/zh-cn_image_0000002815580840.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=B51044984CBC267C1353E2A00D0F23127B81D329F2975B1CEE1E7DE4CB571B19)|
|MIDDLE_BTN_SOUTH_WEST|37|向西南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/5ONY8HcGTZaO7B1Ysr46Bw/zh-cn_image_0000002843860581.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=691C3D6F8F7AC55D79A758519207D07C1E7AF56697FCA82ADBB22F21270EA330)|
|MIDDLE_BTN_NORTH_SOUTH_WEST_EAST|38|四向锥形移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/DXx5jx9QSfOkv100SVDshQ/zh-cn_image_0000002843780601.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEFA234F04106C675865C3EED6953B693481185EDCE2AA2FA4F674D0AAAC0B99)|
|HORIZONTAL_TEXT_CURSOR^10+^|39|水平文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/BvBoGRR5QhajPuKyF0YSAg/zh-cn_image_0000002815740812.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F4D6DA37A09D8AB641A2DC5678ABFAAD47E725A892FA88A2DB3C39A7A72978D)|
|CURSOR_CROSS^10+^|40|十字光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/XJ6q6wObQROZusjnpzwvYg/zh-cn_image_0000002815580842.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DE9617B1D1A9749F1FFC91A3C541F1BD5967EE912221A6045222D168D5512DB)|
|CURSOR_CIRCLE^10+^|41|圆形光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/F23Q_zcWR8G541_uLWQaQQ/zh-cn_image_0000002843860583.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=DECC08F62E0457A402078ADAC5FBAC8719808599742265384D9BAEA6E5AFA79B)|
|LOADING^10+^|42|正在载入动画光标 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/0_xvYMY_SkCIArwAHYeV4A/zh-cn_image_0000002843780603.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=406B24DDFDFAF024DB8FBE43965395B6D512E61679312E229D402B97272CF806)|
|RUNNING^10+^|43|后台运行中动画光标 **元服务API：** 从API version 12开始，该接口支持在元服务中使用。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/HvPQvelSQLG-oTT8I-oSWQ/zh-cn_image_0000002815740814.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA484D38F4652BF2E37B3384EC2BD73CA22CCAC72193ABD3B2B40B19252E72F3)|
|MIDDLE_BTN_EAST_WEST^18+^|44|向东西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/QhIe5a6tQ66lpbAZ0hsDRw/zh-cn_image_0000002815580844.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8D18697C0E1E1AD439A40A1DA58B3BBBE5550C44D2DE887CA5C71DC54F6C49F)|
|RUNNING_LEFT^22+^|45|后台运行中动画光标（拓展1）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/INywayL8TkuF8eu5ZadjXg/zh-cn_image_0000002843860585.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B4662F4FEDDB96E90B63D4351653321994BD738373304EA8AA02A0B70224BC9)|
|RUNNING_RIGHT^22+^|46|后台运行中动画光标（拓展2）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/tPzMan5hSHKitO2TJZDitA/zh-cn_image_0000002843780605.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=240DA50714A9F7894A9DDDCCA7A7D11DD47F86BDE3F47C4982E37E3401F9608A)|
|AECH_DEVELOPER_DEFINED_ICON^22+^|47|圆形自定义光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/PW1uYm5BSaq0rLo44fuDyw/zh-cn_image_0000002815740816.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=35791B0F1148F9EC4EB219950A0E1A15CEC84F1D2F55DE7720789BA3A49D12BB)|
|SCREENRECORDER_CURSOR^20+^|48|录屏光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/27uIcsdvT9ijsnfH2zn65w/zh-cn_image_0000002815580846.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=486AF1A9A7EF5367A542C48281E1FEF8425C0FE346765E74793DBFC7B22CFD77)|
|LASER_CURSOR^22+^|49|悬浮光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/uYhj8zhTQmy3tINnFE2SiQ/zh-cn_image_0000002843860587.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C277E8D3EA61D8A9A374DBA38EA6781928936D63FF188F45CD42C9A5DB5963C)|
|LASER_CURSOR_DOT^22+^|50|点击光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/nVoPFCcARiGtzLo-tCv7cw/zh-cn_image_0000002843780607.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=6208F5BF58CF856103457E48631BA722001C46970E729EBC9BD522F85AA7DD4A)|
|LASER_CURSOR_DOT_RED^22+^|51|激光笔光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/zD-avlN7SYG3SiY_PWxiFQ/zh-cn_image_0000002815740818.png?HW-CC-KV=V1&HW-CC-Date=20261225T101808Z&HW-CC-Expire=31536000000&HW-CC-Sign=608D533762CA4A13A7131CBB403B0ACB4A1B1CE460A71FF9AF73A0C42AD1CFB2)|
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

