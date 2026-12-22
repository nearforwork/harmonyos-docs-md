# MatePad Edge设备上如何区分平板模式与PC模式

**Q：MatePad Edge设备上如何区分平板模式与PC模式？**

**A：** 需要结合[settings.getValueSync](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-settings#settingsgetvaluesync11)接口读取"settings.sceneboard.ispcmode"字段来判断当前是否处于PC模式，该方案要求HarmonyOS 6.1及以上版本。当字段值为"true"时表示当前处于PC模式，为"false"时表示处于平板模式。示例代码参考如下：

```ts
import { settings } from '@kit.BasicServicesKit';

const DEVICE_MODE_PARAM: string = 'settings.sceneboard.ispcmode';

@Entry
@Component
struct Index {
  @State ispcmode: string = 'unknown';

  aboutToAppear(): void {
    try {
      this.ispcmode = settings.getValueSync(
        this.getUIContext().getHostContext(), // 上下文
        DEVICE_MODE_PARAM, // 字段名称
        'false', // 数据库没有该字段的默认值
        settings.domainName.USER_PROPERTY // 指定设置域名
      );
    } catch (e) {
      console.error(`get device mode failed code: ${e?.code}, msg: ${e?.message}`);
    }
  }

  build() {
    Column() {
      Text(`${this.ispcmode}`)
        .fontSize(50)
    }
  }
}
```

