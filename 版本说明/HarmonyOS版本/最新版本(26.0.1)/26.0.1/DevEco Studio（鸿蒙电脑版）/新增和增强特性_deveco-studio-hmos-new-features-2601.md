# 新增和增强特性

鸿蒙电脑DevEco Studio提供开发、构建、调试、调优等能力，集成DevEco Code工具，为开发者打造一站式开发体验。和Windows/macOS版DevEco Studio相比，鸿蒙电脑DevEco Studio在部分能力上仍有差异，具体差异请参见[工具能力差异](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-tools-overview#section1450195620327)。

## DevEco Studio 26.0.1 Beta2（26.0.1.223）

### 兼容性配套关系

DevEco Studio 26.0.1.223携带的工具列表、支持的API范围及开发态版本号信息如下：

|组件|版本|说明|
|:-----------------------------------------------------------------------------------------------------------------------------------------|:---------------------------|:--------------------------------------------------------------|
|HarmonyOS SDK|HarmonyOS SDK 26.0.1 Release|-|
|Hvigor|7.26.18|编译构建工具DevEco Hvigor（以下简称Hvigor）。|
|ohpm|6.0.1|OpenHarmony三方库的包管理工具。|
|modelVersion|26.0.1|开发态版本号。|
|[compatibleSdkVersion](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app#section45865492619)|最低兼容版本：5.0.0(12)|标识应用/元服务运行所需兼容的最低SDK版本。|
|[compileSdkVersion](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app#section45865492619)|26.0.1|标识编译应用/元服务所使用的SDK版本。|
|[targetSdkVersion](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app#section45865492619)|5.0.0(12)~26.0.1|标识应用/元服务运行所需目标SDK版本，介于compatibleSdkVersion和compileSdkVersion之间。|
[**表1**DevEco Studio]

DevEco Studio 26.0.1.223配套使用的命令行工具列表、支持的API范围及开发态版本号信息如下：

|组件|版本|说明|
|:-----------------------------------------------------------------------------------------------------------------------------------------|:---------------------------|:--------------------------------------------------------------|
|Command Line|26.0.1.223|命令行工具集版本。|
|codelinter|6.0.140|执行代码检查与修复的工具。|
|hvigorw|7.26.18|编译构建工具DevEco Hvigor（以下简称Hvigor）。|
|ohpm|6.0.1|OpenHarmony三方库的包管理工具。|
|sdk|HarmonyOS SDK 26.0.1 Release|-|
|modelVersion|26.0.1|开发态版本号。|
|[compatibleSdkVersion](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app#section45865492619)|最低兼容版本：5.0.0(12)|标识应用/元服务运行所需兼容的最低SDK版本。|
|[compileSdkVersion](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app#section45865492619)|26.0.1|标识编译应用/元服务所使用的SDK版本。|
|[targetSdkVersion](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app#section45865492619)|5.0.0(12)~26.0.1|标识应用/元服务运行所需目标SDK版本，介于compatibleSdkVersion和compileSdkVersion之间。|
[**表2**命令行工具]

### 新增和增强特性

* 支持在华为擎云HM940、华为擎云HM740上使用DevEco Studio。
* 新增通过命令行方式执行Instrument Test。具体请参考[使用命令行执行测试](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-hmos-instrument-test#section1926304222517)。
* DevEco Profiler Frame模板新增以下泳道。具体请参考[Frame分析](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-hmos-insight-session-frame)。
  * 新增User Events泳道，可查看用户事件开始时间、应用开始处理时间以及应用处理耗时等情况。
  * 新增Lost Frames和Hitch Time子泳道，用于识别和优化卡顿和丢帧现象。
* 新增方舟运行时函数调用泳道，即ArkTS Callstack泳道，可基于时间轴展示CPU使用率和虚拟机的执行状态，以及当前调用栈名称和调用类型。具体请参考[Time分析](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-hmos-insight-session-time)。

## DevEco Studio 26.0.1 Beta1（26.0.1.222）

### 兼容性配套关系

DevEco Studio 26.0.1.222携带的工具列表、支持的API范围及开发态版本号信息如下：

|组件|版本|说明|
|:-----------------------------------------------------------------------------------------------------------------------------------------|:---------------------------|:--------------------------------------------------------------|
|HarmonyOS SDK|HarmonyOS SDK 26.0.1 Release|-|
|Hvigor|7.26.15|编译构建工具DevEco Hvigor（以下简称Hvigor）。|
|ohpm|6.0.1|OpenHarmony三方库的包管理工具。|
|modelVersion|26.0.1|开发态版本号。|
|[compatibleSdkVersion](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app#section45865492619)|最低兼容版本：5.0.0(12)|标识应用/元服务运行所需兼容的最低SDK版本。|
|[compileSdkVersion](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app#section45865492619)|26.0.1|标识编译应用/元服务所使用的SDK版本。|
|[targetSdkVersion](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile-app#section45865492619)|5.0.0(12)~26.0.1|标识应用/元服务运行所需目标SDK版本，介于compatibleSdkVersion和compileSdkVersion之间。|
[**表3**DevEco Studio]

### 新增和增强特性

* 支持开发API 26.0.1工程。
* 工程级build-profile.json5文件的packOptions下新增installerMode字段，用于指定构建APP时，是否产出本地安装应用包，本地安装应用包不支持上架应用市场。具体请参考[工程级build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-hmos-hvigor-build-profile-app)。

