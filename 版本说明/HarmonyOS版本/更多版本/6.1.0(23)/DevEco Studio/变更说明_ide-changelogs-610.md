# 变更说明

## DevEco Studio 6.1.0 Release引入的变更

### 编辑器新版本暂不支持C API兼容性告警的Quick Fix功能

从DevEco Studio 6.1.0 Release（6.1.0.850）版本开始，DevEco Studio编辑器不再支持Quick Fix自动快速修复C API兼容性告警。

**变更影响**

如用户编写如下代码：

工程级build-profile.json5配置为："compatibleSdkVersion": "5.1.1(19)",

同时，用户使用API 20的接口。

```screen
#include <ohaudio/native_audio_stream_manager.h>

void test()
{
    OH_AudioStreamManager_IsFastPlaybackSupported(nullptr, nullptr, AUDIOSTREAM_USAGE_UNKNOWN);
}
```

此时，老版本存在C API兼容性告警和使用APIAVAILABLE的Quick Fix能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/ft8Xy2wNQVClChFVTUThgQ/zh-cn_image_0000002603735633.png?HW-CC-KV=V1&HW-CC-Date=20261203T083102Z&HW-CC-Expire=31536000000&HW-CC-Sign=A464C5F635B6E957C2254FDF248C343528BE86C002E1155F8C8E661369F73553)

新版本保留C API告警，去掉自动修改代码的Quick Fix功能，并新增指导文档跳转链接。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/f1MY9c7oQXiWTZW9AR6mGw/zh-cn_image_0000002603737439.png?HW-CC-KV=V1&HW-CC-Date=20261203T083102Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CFB268942AC271DAF0A1D6060E32A40888361B82E0D113D9F48B2E6C9BB7762)

**适配指导**

参考[CAPI兼容性保护高阶用法](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/c-api-compatibility-warning)手动进行告警修复。

### Hvigor新版本修改为不支持自动传递compatibleSdkVersion参数给编译器

从DevEco Studio 6.1.0 Release（6.1.0.850）版本开始，DevEco Studio不自动将compatibleSdkVersion参数以"arguments": "-DOHOS_COMPATIBLE_SDK_VERSION=x.x.x"形式传递给Cmake编译器，默认不开启弱引用功能 。

**变更影响**
> 注意
>
> 在DevEco Studio版本：6.1.0.830（API 23 Release）上使用了C API兼容性保护，如果在高版本需要继续使用，必须参考[CAPI兼容性保护高阶用法](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/c-api-compatibility-warning)的步骤重新配置。

**适配指导**

参考[CAPI兼容性保护高阶用法](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/c-api-compatibility-warning)步骤重新配置。

