# 自定义运行/调试配置

## 配置应用可调试

应用是否支持调试，根据app.json5的debug字段和build-profile.json5的debuggable字段综合判断，app.json5的优先级高于build-profile.json5。

1. 在app.json5中配置debug字段：
   * true：应用支持调试。
   * false：应用不支持调试。
2. 如果没有配置debug字段，则根据build-profile.json5的debuggable字段判断应用是否支持调试。
   * true：应用支持调试。当[构建模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-compilation-options-customizing-guide#section192461528194916)不是release时，debuggable的缺省值是true，即支持调试。
   * false：应用不支持调试。当构建模式为release时，debuggable的缺省值是false，即不支持调试。

## 设置调试代码类型

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/QdXImFJfQMqe_XjmwfW7ig/zh-cn_image_0000002798591116.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=715A6583A3DA7D18FA74C06FC2AE0768D21EC3590E2073DEAB6D373F77F1BD9D "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/s_CuJEDgQK6-cYdIz8FSuA/zh-cn_image_0000002798591118.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=366DFA2F2DCB4E9517F941D50F7DA267A94DFC1BC25FCC99E8CD767F301DAA60 "单击放大")按钮打开配置界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/hR9d7_GAQiCrlR-rPoewjA/zh-cn_image_0000002798751040.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=E113CA1A4FEDA7B7ED80E746070FEBCDEE49B4D092231F18E004BE39B71EF527)

在配置界面中点击**调试器** 选项并设置**调试类型**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/wrEoAFKhRXK7LTQ_S_lQBg/zh-cn_image_0000002827190963.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDE205E62C2C1755BB8B19655D0C4CB5214D0DF002130FAC42A695D6730DC331)

工程调试类型默认为Detect Automatically，关于各调试类型的说明如下表所示：

|调试类型|调试代码|
|:--------------------------|:-------------------------------------------|
|**Detect Automatically**|新建工程默认调试器选项。根据工程模块及其依赖的模块涉及的编程语言，自动启动对应的调试器。|
|**ArkTS/JS**|* 调试ArkTS代码 * 调试JS代码|
|**Native**|仅调试C/C++代码|
|**Dual(ArkTS/JS + Native)**|调试C/C++工程的ArkTS/JS和C/C++代码|
[**表1**调试类型配置项]

## 设置HAP安装方式

在调试阶段，HAP在设备上的安装方式有2种，可以根据实际需要进行设置。

* 安装方式一：先卸载应用/元服务后，再重新安装。该方式会清除设备上应用/元服务所有的缓存数据。 DevEco Studio支持当代码无变化时，不进行推包安装。即根据模块有无变化来判断是否重新推送安装模块包，在运行调试时仅将有变化的模块及依赖它的模块重新推送安装至设备上。如entry依赖了HSP模块，当HSP模块有变化，运行调试时将同时推送安装HSP模块和entry模块。

* 安装方式二：采用覆盖安装方式，不卸载应用/元服务，该方式会保留应用/元服务的缓存数据。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/5VVwPYt6TL-PvOpAyapA5w/zh-cn_image_0000002827030997.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=2784E4A6D86311926C667591ABB6CC181D88B0489BF8B2A2DAB80E9C68BC06B2 "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/icHMAkhDRIyYC_8M9khEYA/zh-cn_image_0000002798591124.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=946F1E2978A467B1B4DAA2EFF1A800B2D4264343B9EB7015DCD2D1E78A2034E1 "单击放大")按钮打开配置界面。在配置界面**通用** 中设置指定模块的HAP安装方式，勾选**保留应用数据**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/T5B6o_5PQjCZuv_HPHHzMg/zh-cn_image_0000002798591108.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=904F8AA5B9DB2389CAAB43BA4730060BFF49B4949384DAC7792B4060871E4EF7)

### 配置自定义调试参数

如果未进行自定义，将按默认配置安装和运行应用。如果开发者需要对应用安装、运行等流程增加参数配置，可在**安装参数** 和**启动参数**下进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/4AsslJb9TPKAUFuR5TkRyg/zh-cn_image_0000002798751038.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=70CB853E1D5466C535111F03E19F29FE9981E38B7A0CDCA5E8651A6E111E98C2)

* **安装参数**
  * **启用源码行跳转** ：勾选**启用源码行跳转** 表示在构建产物中系统组件增加debugline属性，用于开启[ArkUI 界面检查器源码跳转功能](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector#section44774145517)。
  * **安装标志** ：输入bm install命令相关的选项，请参见[bm install 参数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/bm-tool#安装命令install)。如设置"-w 360"，表示将超时等待时间设置为360秒。
* **启动参数**
  * **启动** ：指定在安装应用后启动的Ability。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/XAukIVi8QqGNj8UMOsQxmw/zh-cn_image_0000002798591110.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DBB8C8011FAA34141FFB6ADE891FE769A5436D7A045F8427205A2DBB1409943)
    * **空**：只安装不启动任何Ability。
    * **默认 Ability** ：默认的EntryAbility，即module.json5文件中配置了"skills"属性的第一个ability；若无配置"skills"属性的ability，则取"mainElement"指定的ability（该ability需存在于"abilities"数组内）；若"mainElement"未指定，则取"abilities"数组内的第一个ability。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/nDhsLqk6R1uLUCOVvju0aQ/zh-cn_image_0000002827031003.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D8C5B59E736DA84521BA484BA3C9F71356E5A90186B25DD224797F86B842A8A "单击放大")
    * **指定 Ability** ：工程中的UIAbility或ExtensionAbility。

      可以在工程中添加UIAbility或ExtensionAbility，详细请参阅[UIAbility开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/uiability)或[ExtensionAbility开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/iNBvyepqT3aHmZelYWJSbw/zh-cn_image_0000002798751028.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5BD2E584A6F2CEDBF12A1CEEA8B3FDF7F3F83D3A5F478FAF7BDEDC515A15DFA)
  * **启动标志** ：输入aa start命令相关的选项，请参见[aa start 参数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/aa-tool)。

### 配置环境变量

如果开发者需要配置和管理应用开发环境，以及控制应用程序的行为，可配置环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/uFlnIud8RRm3OijTA9hIug/zh-cn_image_0000002827031007.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6964E9DDC3268D4D7FE0BCF49E7E942C7B1BE7BF64700B8F5FE0B3958F54569)

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/BnGggU-3Sny4GQmlMoJSEQ/zh-cn_image_0000002827031009.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFD73593C2B6BFB697199C9393D5683F6FBB73FDBF79E648AF2A32C72044CC95)按钮，新增一行配置项。当前支持以下配置项：

* ASAN_OPTIONS：在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等，具体可配置的value请参见[配置参数](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-asan-detection#section1496994494018)。若开发者未配置log_exe_name、abort_on_error，DevEco Studio将自动填充。ASAN_OPTIONS是应用级别的，只在entry和feature模块中配置生效，HAR/HSP模块配置不生效。

> 说明
>
> 当配置环境变量后，**保留应用数据**覆盖安装不生效。

环境变量配置完成后，需确保环境变量已勾选。

## 多模块调试

### 安装多个模块

如果一个工程中同一个设备存在多个模块（如存在entry和feature模块），且存在模块间的调用时，在调试阶段需要同时安装多个模块的Hap包到设备中。此时，需要在**多包推送**中选择多个模块，启动调试时，DevEco Studio会将所有的模块都安装到设备上。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/LoBF9Q-sSqKZ-gNVlIzKaA/zh-cn_image_0000002798591120.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A75FAD1EB3EA72436921EF8E45AD64F18805A31868103E613A0D824FA357C4E "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/mPFADEE-SOuMNS1has5LRw/zh-cn_image_0000002798751030.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB603B85152FAF8382602283E1AA03317450F880D153EA2D5693FF2FBBA70D7D "单击放大")按钮打开配置界面。在配置界面**通用** 中，勾选**多包推送**，选择多个模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/s2X8zVKsSay5you0W8nWNg/zh-cn_image_0000002827190953.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E236EA6F3432A097A05DF6FE141D63E377089785ECE2631DB70C159B9512DE9)

### 自动安装依赖

如果一个工程中entry/feature/HSP模块直接依赖其他HAR/HSP模块（如entry模块依赖HSP模块）及间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在调试阶段需要同时安装模块包及其所有依赖模块的包到设备中，此时，可以设置**自动依赖**，启动调试时会自动将所有依赖的模块都安装到设备上。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/DcHfjeShRdC9y_OWbd3_qQ/zh-cn_image_0000002827190965.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E7544A7F2376206B44507A8374C7D45083C9889FEB9E1566EC0DBBFAE7C954F "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/Gp2gJtmtTo-rQpSY5zw7hA/zh-cn_image_0000002827030999.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2BD766C82D2D09B0A2F0018591F5333EB794F92E5238F8FF40A140F2A4C9773 "单击放大")按钮打开配置界面。在配置界面**通用** 中，勾选**自动依赖。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/umaslWwGRoy2ncw-tgfJMA/zh-cn_image_0000002798751026.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B9A38F36812DA0D00DB827170DB9BEE7C3ADC3E1CABF19417EF1E52763CABF4)

在**前置任务** 中，可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/MGmpkcE6RMmqkQmFTZVFyw/zh-cn_image_0000002827190959.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=141B4A8B8A4111CEA95F16818485DDBB2B60A59E8BD7440413FC41E2445E8D78 "单击放大")添加应用启动前的任务，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/682y_IcUSvCSIvlD-04kug/zh-cn_image_0000002827031011.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=99FAB7B6C06A8F4E3EFF29FDA7D2481CFCCA353B9C9C7FF91F764453E44019B9 "单击放大")移除任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/1Cbj5XYlSEyNy7ruH3048Q/zh-cn_image_0000002798751034.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2AADB12F3CD1BE9BF8A52291BD7F93C3EAD21BD2A1F5E3942A53C61BE029D0C "单击放大")

在勾选**自动依赖** 后，可以同时勾选**多包推送**，从而达到推送所有包的效果。

