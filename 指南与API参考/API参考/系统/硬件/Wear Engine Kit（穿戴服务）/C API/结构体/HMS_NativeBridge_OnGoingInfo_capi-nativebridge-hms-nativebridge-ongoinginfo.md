# HMS_NativeBridge_OnGoingInfo

> lite_wearable 26.0.1+

```c
typedef struct {...} HMS_NativeBridge_OnGoingInfo
```

## 概述

> lite_wearable

控制小图标显示状态的信息结构体。

**起始版本：** 26.0.1

**相关模块：** [NativeBridge](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-nativebridge)

**所在头文件：** [wear_engine_slim.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-wear-engine-slim-h)

## 汇总

> lite_wearable

### 成员变量

> lite_wearable

|名称|描述|
|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------|
|bool showStatus|后台运行的应用是否以小图标形式在前台显示。true表示显示，false表示隐藏/不显示。 **起始版本：** 26.0.1|
|const char *packName|应用的包名。 **起始版本：** 26.0.1|
|int32_t showTime|小图标在前台显示时长，单位为分钟。 **起始版本：** 26.0.1|
|const char *iconPath|小图标的路径。 **起始版本：** 26.0.1|
|[HMS_NativeBridge_InstallerCallback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-wear-engine-slim-h#hms_nativebridge_installercallback) callBack|回调函数，用于通知调用方小图标显示时长已到期，即将隐藏。 **起始版本：** 26.0.1|

