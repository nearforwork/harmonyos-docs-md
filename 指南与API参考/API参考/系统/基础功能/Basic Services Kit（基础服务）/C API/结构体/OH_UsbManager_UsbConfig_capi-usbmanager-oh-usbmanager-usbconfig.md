# OH_UsbManager_UsbConfig

> phone 26.0.1+ | 2in1 26.0.1+ | tablet 26.0.1+ | tv 26.0.1+ | car 26.0.1+

```c
typedef struct OH_UsbManager_UsbConfig {...} OH_UsbManager_UsbConfig
```

## 概述

> phone | 2in1 | tablet | tv | car

定义USB配置。一个[OH_UsbManager_UsbDevice](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-usbmanager-oh-usbmanager-usbdevice)可以包含多个

**OH_UsbManager_UsbConfig**实例。

**起始版本：** 26.0.1

**相关模块：** [UsbManager](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-usbmanager)

**所在头文件：** [ohusb_manager.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-ohusb-manager-h)

## 汇总

> phone | 2in1 | tablet | tv | car

### 成员变量

> phone | 2in1 | tablet | tv | car

|名称|描述|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------|
|uint8_t id|USB配置的唯一标识。 **起始版本：** 26.0.1|
|uint8_t attributes|配置属性。 **起始版本：** 26.0.1|
|uint8_t maxPower|最大功耗，单位：mA。 **起始版本：** 26.0.1|
|const char *name|配置名称，可以为空。 **起始版本：** 26.0.1|
|bool isRemoteWakeup|是否支持远程唤醒。true表示支持远程唤醒；false表示不支持。 **起始版本：** 26.0.1|
|bool isSelfPowered|是否支持独立供电。true表示支持独立供电；false表示不支持。 **起始版本：** 26.0.1|
|[OH_UsbManager_UsbInterface](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-usbmanager-oh-usbmanager-usbinterface) *interfaces|支持的接口属性。 **起始版本：** 26.0.1|
|uint32_t interfaceCount|配置中的接口数量。 **起始版本：** 26.0.1|

