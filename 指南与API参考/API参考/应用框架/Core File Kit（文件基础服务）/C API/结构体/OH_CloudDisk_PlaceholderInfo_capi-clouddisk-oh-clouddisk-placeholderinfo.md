# OH_CloudDisk_PlaceholderInfo

> 2in1 26.0.1+ | tablet 26.0.1+

```c
typedef struct OH_CloudDisk_PlaceholderInfo {...} OH_CloudDisk_PlaceholderInfo
```

## 概述

> 2in1 | tablet

占位符相关操作使用的文件元数据信息。

**起始版本：** 26.0.1

**相关模块：** [CloudDisk](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-clouddisk)

**所在头文件：** [oh_cloud_disk_manager.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-cloud-disk-manager-h)

## 汇总

> 2in1 | tablet

### 成员变量

> 2in1 | tablet

|名称|描述|
|:-------------------|:----------------------------------------------|
|uint64_t logicalSize|占位符文件的逻辑大小，表示其对应云端文件的大小，单位为字节。 **起始版本：** 26.0.1|
|uint64_t atimeMs|占位符文件对应云端文件的创建时间，单位为毫秒。 **起始版本：** 26.0.1|
|uint64_t mtimeMs|占位符文件对应云端文件的最后一次修改时间，单位为毫秒。 **起始版本：** 26.0.1|

