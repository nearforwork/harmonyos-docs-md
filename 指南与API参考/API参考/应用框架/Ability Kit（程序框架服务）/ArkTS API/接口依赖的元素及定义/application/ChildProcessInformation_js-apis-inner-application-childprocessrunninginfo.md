# ChildProcessInformation

> phone 26.0.1+ | 2in1 26.0.1+ | tablet 26.0.1+ | tv 26.0.1+ | car 26.0.1+ | wearable 26.0.1+

ChildProcessInformation定义子进程信息，包括子进程的PID、父进程PID及子进程名称等，可以通过[getChildProcessInfos](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-childprocessmanager#childprocessmanagergetchildprocessinfos)、[getUIAbilityChildProcessInfos](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-applicationcontext#applicationcontextgetuiabilitychildprocessinfos)方法获取。

**起始版本**：26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

## 导入模块

> phone | 2in1 | tablet | tv | car | wearable

```ts
import { childProcessManager } from '@kit.AbilityKit';
```

## 属性

> phone | 2in1 | tablet | tv | car | wearable

**起始版本**：26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

|名称|类型|只读|可选|说明|
|:----------|:-----|:-|:-|:----------|
|pid|number|否|否|子进程的PID。|
|parentPid|number|否|否|子进程的父进程PID。|
|processName|string|否|否|子进程的进程名。|

