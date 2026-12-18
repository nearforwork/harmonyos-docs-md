# healthEvent (场景化健康事件服务)

> phone 5.0.0(12)+ | tablet 5.0.0(12)+ | wearable 5.1.1(19)+

本模块提供场景化健康事件服务。

**起始版本：** 26.0.1

## 导入模块

> phone | tablet | wearable

```typescript
import { healthService } from '@kit.HealthServiceKit';
```

> 说明
>
> 此模块为healthService子模块，需通过healthService.healthEvent方式使用。

## HealthEvent

> phone 26.0.1+ | tablet 26.0.1+

健康事件类型。

**系统能力：** SystemCapability.Health.HealthService

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

|**名称**|**类型**|可选|**说明**|
|:--------|:-----|:-|:----------------|
|eventId|number|否|健康事件ID。|
|eventName|string|是|健康事件名称，若未填写，默认为空。|

## 常量

> phone | tablet

**系统能力：** SystemCapability.Health.HealthService

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

|**名称**|**类型**|**只读**|**说明**|
|:-----------|:--------------------------|:-----|:-----------|
|sos|[HealthEvent](#healthevent)|是|SOS事件。|
|sleep|[HealthEvent](#healthevent)|是|睡眠状态事件。|
|heartRate|[HealthEvent](#healthevent)|是|心率过高/过低提醒事件。|
|bloodOxygen|[HealthEvent](#healthevent)|是|血氧偏低提醒事件。|
|fallDetect|[HealthEvent](#healthevent)|是|跌倒检测事件。|
|highlandCare|[HealthEvent](#healthevent)|是|高原关怀事件。|

## SubscribeOptions

> phone 26.0.1+ | tablet 26.0.1+

订阅选项。

**系统能力：** SystemCapability.Health.HealthService

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

|**名称**|**类型**|可选|**说明**|
|:----------|:-----|:-|:------------------------------------------|
|abilityName|string|是|订阅接收方的abilityName，默认值为"HealthEventAbility"。|

## EventSource

> phone 26.0.1+ | tablet 26.0.1+

健康事件来源。

**系统能力：** SystemCapability.Health.HealthService

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

|**名称**|**类型**|可选|**说明**|
|:---------|:-----|:-|:-----------|
|deviceName|string|否|健康事件来源的设备名称。|

## EventData

> phone 26.0.1+ | wearable 26.0.1+

健康事件数据。

**系统能力：** SystemCapability.Health.HealthService

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

|**名称**|**类型**|可选|**说明**|
|:----------|:--------------------------|:-|:--------------------|
|eventType|[HealthEvent](#healthevent)|否|健康事件类型。|
|eventSource|[EventSource](#eventsource)|否|健康事件来源。|
|eventTime|number|否|健康事件时间，Unix时间戳，单位：ms。|
|extraData|Map<string, object>|是|健康事件附加数据，若未填写，默认为空。|

## HealthEventExtensionAbility

> phone 26.0.1+ | tablet 26.0.1+

健康事件接收器，继承自[DistributedExtensionAbility](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-distributedextensionability)。

**系统能力：** SystemCapability.Health.HealthService

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

### onHealthEvent

> phone | tablet

onHealthEvent(eventData: EventData): AbilityConstant.CollaborateResult

接收健康事件数据。

**系统能力：** SystemCapability.Health.HealthService

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

|**参数名**|**类型**|必填|**说明**|
|:--------|:----------------------|:-|:------|
|eventData|[EventData](#eventdata)|是|健康事件数据。|

**返回值：**

|类型|说明|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------|:------|
|[AbilityConstant.CollaborateResult](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-ability-abilityconstant#collaborateresult18)|应用协同状态。|

## healthEvent.onEvent

> phone 26.0.1+ | tablet 26.0.1+

onEvent(eventList: HealthEvent[], option?: SubscribeOptions): Promise<void>

订阅健康事件，使用Promise异步回调。
> 说明
>
> 上述接口调用前，需先使用[init](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-healthstore#healthstoreinit)方法进行初始化。

**系统能力：** SystemCapability.Health.HealthService

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

|**参数名**|**类型**|必填|**说明**|
|:--------|:------------------------------------|:-|:------|
|eventList|[HealthEvent](#healthevent)[]|是|健康事件列表。|
|option|[SubscribeOptions](#subscribeoptions)|否|订阅选项。|

**返回值：**

|类型|说明|
|:------------|:---------------|
|Promise<void>|Promise对象，无返回结果。|

**错误码：**

以下错误码的详细介绍请参见[运动健康服务ArkTS API错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-healthservice)。

|错误码ID|错误信息|
|:---------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------|
|[201](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-healthservice#health-service-kit调用失败返回201)|Permission verification failed. The application does not have the permission required to call the API.|
|[1009100001](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-healthservice#section1009100001-不支持的事件类型)|Unsupported event types.|
|[1009104999](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-healthservice#section1009104999-通用错误码)|System internal error.|

**示例：**

```typescript
import { healthService } from '@kit.HealthServiceKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  await healthService.healthEvent.onEvent([healthService.healthEvent.sos]);
  hilog.info(0x0000, 'testTag', 'Succeeded in subscribing health event');
} catch (err) {
  hilog.error(0x0000, 'testTag', `Failed to subscribe health event. Code: ${err.code}, message: ${err.message}`);
}
```

## healthEvent.offEvent

> phone 26.0.1+ | tablet 26.0.1+

offEvent(eventList: HealthEvent[]): Promise<void>

取消订阅健康事件，使用Promise异步回调。
> 说明
>
> 上述接口调用前，需先使用[init](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-healthstore#healthstoreinit)方法进行初始化。

**系统能力：** SystemCapability.Health.HealthService

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

|**参数名**|**类型**|必填|**说明**|
|:--------|:----------------------------|:-|:------|
|eventList|[HealthEvent](#healthevent)[]|是|健康事件列表。|

**返回值：**

|类型|说明|
|:------------|:---------------|
|Promise<void>|Promise对象，无返回结果。|

**错误码：**

以下错误码的详细介绍请参见[运动健康服务ArkTS API错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-healthservice)。

|错误码ID|错误信息|
|:------------------------------------------------------------------------------------------------------------------------------|:---------------------|
|[1009104999](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-healthservice#section1009104999-通用错误码)|System internal error.|

**示例：**

```typescript
import { healthService } from '@kit.HealthServiceKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  await healthService.healthEvent.offEvent([healthService.healthEvent.sos]);
  hilog.info(0x0000, 'testTag', 'Succeeded in unsubscribing health event');
} catch (err) {
  hilog.error(0x0000, 'testTag', `Failed to unsubscribe health event. Code: ${err.code}, message: ${err.message}`);
}
```

