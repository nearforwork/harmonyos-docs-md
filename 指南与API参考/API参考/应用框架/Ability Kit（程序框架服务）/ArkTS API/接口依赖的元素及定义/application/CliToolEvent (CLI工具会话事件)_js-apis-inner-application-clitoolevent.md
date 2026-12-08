# CliToolEvent (CLI工具会话事件)

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

CliToolEvent用于描述CLI工具进程运行期间产生的会话事件信息。

**起始版本：** 26.0.1

## 导入模块

> phone | 2in1 | tablet | tv | car | wearable

```ts
import { common } from '@kit.AbilityKit';
```

## CliToolEvent

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

CLI工具会话事件信息。

**起始版本：** 26.0.1

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

**模型约束**：此接口仅可在Stage模型下使用。

|名称|类型|只读|可选|说明|
|:------------|:------------------------------|:-|:-|:---------|
|toolEventType|[ToolEventType](#tooleventtype)|否|否|CLI工具事件类型。|
|data|string|否|否|CLI工具事件数据。|

## ToolEventType

> phone 26.0.0+ | 2in1 26.0.0+ | tablet 26.0.0+ | tv 26.0.0+ | car 26.0.1+ | wearable 26.0.0+

CLI工具会话事件类型。

**起始版本：** 26.0.1

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

**模型约束**：此接口仅可在Stage模型下使用。

|名称|值|说明|
|:-----|:-------|:------|
|STDOUT|'stdout'|标准输出事件。|
|STDERR|'stderr'|标准错误事件。|
|EXIT|'exit'|进程退出事件。|
|ERROR|'error'|进程错误事件。|

