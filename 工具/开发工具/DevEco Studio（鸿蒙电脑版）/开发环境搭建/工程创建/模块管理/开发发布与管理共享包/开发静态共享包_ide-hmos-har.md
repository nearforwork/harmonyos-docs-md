# 开发静态共享包

HAR（Harmony Archive）是静态共享包，可以包含代码、C++库、资源和配置文件。通过HAR可以实现多个模块或多个工程共享ArkUI组件、资源等相关代码。HAR不同于HAP，不能独立安装运行在设备上，只能作为应用模块的依赖项被引用。

接下来，将简单介绍库模块的工程结构，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/Xdf2v_NCSJ-GuQo5oiycGg/zh-cn_image_0000002827191241.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDC22DC74EAA2E79C8701201C8FE16776737A5D4B866D463A19721FB48135AF1 "单击放大")

相关字段的描述如下，其余字段与Entry或Feature模块相关字段相同，可参考[C++工程目录结构](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-project-structure#section181711599584)。

* **libs**：用于存放.so文件。
* **src > main > cpp > types**：用于存放C++ API描述文件，子目录按照so维度进行划分。
* **src > main > cpp > types** **> liblibrary > Index.d.ts**：描述C++接口的方法名、入参、返回参数等信息。
* **src > main > cpp > types** **> liblibrary > oh-package.json5**：描述so三方包声明文件入口和so包名信息。
* **src > main > cpp >** **CMakeLists.tx** **t**：CMake配置文件，提供CMake构建脚本。
* **src > main > cpp > napi_init.cpp**：共享包C++代码源文件。
* **Index.ets**：共享包导出声明的入口。

本文将介绍如何创建库模块、如何编译共享包、如何引用共享包资源，以及如何发布共享包。

## 创建HAR模块

1. 点击菜单栏选择**新建 > 模块**，在工程中添加模块。
2. 在**新建模块** 界面中，选择**Static Library。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/U9Uv1wRHS9u-QRSpvULWXg/zh-cn_image_0000002827031289.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0A8C5F8BBF666659F3E6299EEE14C6341FE169F8CAAAA34F265548BF5F03777 "单击放大")
3. 在**模块信息** 界面中，设置新添加的模块信息，设置完成后，单击**确认** 完成创建。
   * **模块名**：新增模块的名称。
   * **设备类型**：支持的设备类型。
   * **Enable Native**：是否创建一个用于调用C++代码的模块，勾选表示创建，未勾选表示不创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/mAiF2vdcRUGKWxJiPbIiyg/zh-cn_image_0000002798751312.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=49DC29AC8A4AA6228889AA67010FC32E0F928840A95DA75368B8FF13B2F370FC "单击放大")

   创建完成后，会在工程目录中生成库模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/ltoQEPSHQZOaC6nsb0_vBw/zh-cn_image_0000002827191239.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3B235054623B342F8352C9648668094FB429C16B101625274FCA142DB2D30BA "单击放大")

## 编译HAR模块

开发完库模块后，选中模块名，然后通过鼠标右键，点击**构建模块**，生成HAR。

HAR可用于工程其它模块的引用，或将HAR上传至ohpm仓库，供其他开发者下载使用。若部分源码文件不需要打包至HAR中，可通过[创建.ohpmignore文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-profile#section1744183710558)，配置打包时要忽略的文件/文件夹。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/9TqZT4x5Rzm-AiWNlk6w4A/zh-cn_image_0000002798591396.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=AED33414879015DA542A0B2720D6171D5C2CC699B62EBC5A5EB53E09ED956DA3 "单击放大")

编译构建的HAR可在模块下的build目录下获取，包格式为*.har。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/u8Qw-TuUQU6xS6BLIAK8rw/zh-cn_image_0000002827031291.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=62700F5569959858ED039A523605180B88B3AE38FF7A85F56C24E24AA30385B3 "单击放大")

在编译构建HAR时，请注意以下事项：

* 编译构建HAR的过程中，不会将模块中的C++代码直接打包进.har文件中，而是将C++代码编译成动态依赖库.so文件放置在.har文件中的libs目录下。
* 在编译构建HAR的过程中，会生成资源文件ResourceTable.txt，以便编辑器可以对HAR中的资源文件进行联想。因此，如果不使用鸿蒙电脑DevEco Studio对HAR进行构建，则DevEco Studio的编辑器会无法联想HAR中的资源。

