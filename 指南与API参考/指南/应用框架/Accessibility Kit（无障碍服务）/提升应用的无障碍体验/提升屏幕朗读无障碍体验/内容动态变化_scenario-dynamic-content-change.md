# 内容动态变化

## 设计场景

界面上重要内容在动态变化后，需要实时发送变化后的朗读内容。具体地，当界面上内容发生动态变化且其内容对用户具有必要的提示/告知/指导作用，则其发生变化后需对其变化内容进行播报，可调用无障碍提供的主动播报接口进行播报。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Lm2Ee1riS122P86ZjMMz5A/zh-cn_image_0000002829706103.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F094E13ADDDED64C8A4897DE5C26044B02F60E5278BB0580FF63DF2BC467C0)

主动播报接口相关参数说明：

**表1** [EventInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-accessibility#eventinfo) 说明

|属性|类型|说明|例|
|:----------------------------|:--------|:----------|:-----------------------|
|type|EventType|主动播报事件类型|announceForAccessibility|
|bundleName|string|目标应用名|当前应用包名|
|triggerAction|Action|触发事件的Action|common|
|textAnnouncedForAccessibility|string|主动播报的内容|test123 text|

## 开发流程

```TypeScript
import { accessibility } from '@kit.AccessibilityKit'

@Entry
@Component
export struct Rule_2_1_7 {
  title: string = 'Rule 2.1.7';
  shortText: string = 'Button';
  longText: string = 'sendAccessibilityEvent';
  eventInfo: accessibility.EventInfo = ({
    type: 'announceForAccessibility',
    bundleName: 'com.samples.uiextensionandaccessibility',
    triggerAction: 'common',
    textAnnouncedForAccessibility: 'test123 text'
  });

  build() {
    NavDestination() {
      Column() {
        Blank()
        Button(this.shortText)
          .accessibilityText(this.longText)
          .align(Alignment.Center)
          .fontSize(20)
          .onClick(() => {
            accessibility.sendAccessibilityEvent(this.eventInfo).then(() => {
              console.info(`test123 Succeeded in send event, eventInfo is: ${JSON.stringify(this.eventInfo)}`);
            }).catch((error: BusinessError) => {
              // 捕获事件发送失败（rejected）的异常。
              console.error(`Failed to send event, code: ${error.code}, message: ${error.message}.`);
            });
          })
        Blank()
      }
      .width('100%')
      .height('100%')
    }
    .title(this.title)
  }
}
```

