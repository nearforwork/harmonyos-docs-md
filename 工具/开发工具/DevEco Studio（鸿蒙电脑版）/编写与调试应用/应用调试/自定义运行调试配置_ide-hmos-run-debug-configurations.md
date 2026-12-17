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

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/_tlEocN0S3SoB-rc9aeNag/zh-cn_image_0000002838366893.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C5D96E97262F5F6517EB548B649BDEC27C701919D7B70F98C9B69347D6A10B4 "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/LrdmxZu5TGmwWZ_pkKwejQ/zh-cn_image_0000002810166980.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA15EE634EFCF2BD1892869414F2378ABC37F01153DD465A7E02D44DFD65DB22 "单击放大")按钮打开配置界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/7mc0oQU_TKKaO5NfH7U2rg/zh-cn_image_0000002838446899.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E6653609B20D538DB6E1F1B902187CE5531CFBAE29CC07EDE67A84676064FDE)

在配置界面中点击**调试器** 选项并设置**调试类型**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/HvR2lCCTS8K1zKsQmY0I5Q/zh-cn_image_0000002838446903.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=564BD2A369A4F31A85DB5B4F03A7D6ED6087FEBAB4DDFF06AD6AE57CF3877FB7)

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

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/orqNwpfGQIOB6MgVGMEr6A/zh-cn_image_0000002810166984.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2446BBDE79EC21258AAE894B0C58AB6B45890A8E3415991693EA63B2029E2B7 "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/gQifPic3SG-7apgOFzupfw/zh-cn_image_0000002810166964.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=A245D60642183D07A2FC2B7AAF543BCF62572C447A17F4CD147A93F8F841BFAB "单击放大")按钮打开配置界面。在配置界面**通用** 中设置指定模块的HAP安装方式，勾选**保留应用数据**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/EC3Ps_meQuah1TP7CKrCfQ/zh-cn_image_0000002810326964.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=75E61AE345E2EECC1B68873CD63B8811786A95E1238F8A8A8E4A33788081D372)

### 配置自定义调试参数

如果未进行自定义，将按默认配置安装和运行应用。如果开发者需要对应用安装、运行等流程增加参数配置，可在**安装参数** 和**启动参数**下进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/NCedOckwRaqYw8XTm6IPVg/zh-cn_image_0000002810166974.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=D55A98F850F8604A01DC6FA7DDA5017E0FF10E292B3956C87C640140EB435584)

* **安装参数**
  * **启用源码行跳转** ：勾选**启用源码行跳转** 表示在构建产物中系统组件增加debugline属性，用于开启[ArkUI 界面检查器源码跳转功能](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector#section44774145517)。
  * **安装标志** ：输入bm install命令相关的选项，请参见[bm install 参数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/bm-tool#安装命令install)。如设置"-w 360"，表示将超时等待时间设置为360秒。
* **启动参数**
  * **启动** ：指定在安装应用后启动的Ability。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/ELqluYLVQymf7uxVTOBUxg/zh-cn_image_0000002810326952.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB283E5FA1ABD1F92211BBFF0FB80BE90CC10D09B19B54EF7149732EFA3E5999)
    * **空**：只安装不启动任何Ability。
    * **默认 Ability** ：默认的EntryAbility，即module.json5文件中配置了"skills"属性的第一个ability；若无配置"skills"属性的ability，则取"mainElement"指定的ability（该ability需存在于"abilities"数组内）；若"mainElement"未指定，则取"abilities"数组内的第一个ability。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/ygII8-w9QT-gwsf7RrMchg/zh-cn_image_0000002838366903.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6B8C82EDF84F69E48706288DF2D5D9E54ED8B848DB72713A69AAF2C924EB84F "单击放大")
    * **指定 Ability** ：工程中的UIAbility或ExtensionAbility。

      可以在工程中添加UIAbility或ExtensionAbility，详细请参阅[UIAbility开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/uiability)或[ExtensionAbility开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/LnmN6T6bQQqm9FBbilr4CQ/zh-cn_image_0000002838366889.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A86ACF832A17BEE90B6F15ECB8C7771DFF5CACA398549C23CF31524EFE7EF57)
  * **启动标志** ：输入aa start命令相关的选项，请参见[aa start 参数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/aa-tool)。

### 配置环境变量

如果开发者需要配置和管理应用开发环境，以及控制应用程序的行为，可配置环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/a2Rc9_A7Q0KpOgym6V8Rkg/zh-cn_image_0000002810326970.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=53927372D12501CAE7DB382D395F916C158C1000AA575CCF98A2B9B279ADA305)

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/F68YKl9hQDmA39jVAdCNFQ/zh-cn_image_0000002838366891.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE0295CD43167FA9C20AFADB8806539BF2A975A4579D6B373AB511D4C12C9A64)按钮，新增一行配置项。当前支持以下配置项：

* ASAN_OPTIONS：在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等，具体可配置的value请参见[配置参数](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-asan-detection#section1496994494018)。若开发者未配置log_exe_name、abort_on_error，DevEco Studio将自动填充。ASAN_OPTIONS是应用级别的，只在entry和feature模块中配置生效，HAR/HSP模块配置不生效。

> 说明
>
> 当配置环境变量后，**保留应用数据**覆盖安装不生效。

环境变量配置完成后，需确保环境变量已勾选。

## 多模块调试

### 安装多个模块

如果一个工程中同一个设备存在多个模块（如存在entry和feature模块），且存在模块间的调用时，在调试阶段需要同时安装多个模块的Hap包到设备中。此时，需要在**多包推送**中选择多个模块，启动调试时，DevEco Studio会将所有的模块都安装到设备上。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/tDIDPh7iQMuelO-cso4UKg/zh-cn_image_0000002838446915.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D0974D8C039CB5DC7E1C4619D73F9694D0F2B69D5DC3F66CB6E386D2E873D3B "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/_V7p6jdTRpu0h-4xbYc8kQ/zh-cn_image_0000002838366905.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CE8694B29CD30B2CDF2E895D720B4E912C71A2732A086FAE3DE48CD4FF6841B "单击放大")按钮打开配置界面。在配置界面**通用** 中，勾选**多包推送**，选择多个模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/CyB9qt-3QgqB-WQj4iJE4w/zh-cn_image_0000002838446907.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=65DD7AC13D910595D6414FC730BAE3EC70FDC6614CD18BDE8AC09DF88E5899D5)

### 自动安装依赖

如果一个工程中entry/feature/HSP模块直接依赖其他HAR/HSP模块（如entry模块依赖HSP模块）及间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在调试阶段需要同时安装模块包及其所有依赖模块的包到设备中，此时，可以设置**自动依赖**，启动调试时会自动将所有依赖的模块都安装到设备上。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/jTaMkNHRTpOovQgtmw0fDw/zh-cn_image_0000002810166966.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BD39B595A6A73D006FD0E9694E44745AAFD2D9AE7ED1D6FD4551F7738E0A561 "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/1D9YG2A7Tw6v4qBp_X4MIw/zh-cn_image_0000002838446901.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B0906C9CD449E0C72460DE5FC7D5412DB02F8F47E763337955E0AF5448D85E5 "单击放大")按钮打开配置界面。在配置界面**通用** 中，勾选**自动依赖。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/E_q7J1f9TbGuL9YWUe3lOw/zh-cn_image_0000002810326950.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE6C3296B644894303EE66F73A1879FB7B425669106945DA59A3A2F1E144F0C1)

在**前置任务** 中，可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/SwrLBkv9RliJTusjDlEv7g/zh-cn_image_0000002838366899.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=D55515C0F3F957D4F3B261EA2FBA20FA10D384228D677F98CF320BBEF4AF7E26 "单击放大")添加应用启动前的任务，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/BedUvSdsRFKnwyO9SWSjwg/zh-cn_image_0000002838446913.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1336E7A4E0F8560758E528872490B758DE4E427DCF15FC5A004FA5D273FD8CE "单击放大")移除任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/9S2MXhA6SzyQuMqwutDgHQ/zh-cn_image_0000002810166962.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=C56D6DDC651321196D915AD2F1772A3A4C2D9BBCE2F75B73CE32B7636C72C5D3 "单击放大")

在勾选**自动依赖** 后，可以同时勾选**多包推送**，从而达到推送所有包的效果。

