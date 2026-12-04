# OH_CloudDisk_PlaceholderCustomInfo

> 2in1 26.0.1+ | tablet 26.0.1+

```c
typedef struct OH_CloudDisk_PlaceholderCustomInfo OH_CloudDisk_PlaceholderCustomInfo
```

## 概述

> 2in1 | tablet

与占位符关联的不透明自定义信息。

**起始版本：** 26.0.1

**相关模块：** [CloudDisk](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-clouddisk)

**所在头文件：** [oh_cloud_disk_manager.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-cloud-disk-manager-h)

## 汇总

> 2in1 | tablet

### 成员变量

> 2in1 | tablet

|名称|描述|
|:------------------|:-------------------------------|
|size_t dataLength|自定义信息的长度，单位为字节。 **起始版本：** 26.0.1|
|const uint8_t *data|指向自定义信息的指针。 **起始版本：** 26.0.1|

