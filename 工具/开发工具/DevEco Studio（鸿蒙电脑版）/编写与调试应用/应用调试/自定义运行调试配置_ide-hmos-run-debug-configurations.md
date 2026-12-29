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

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/QKDzSSnsS8aSKfWoXuxUgw/zh-cn_image_0000002838366893.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7773FE9716A97FDC56C00A810CBD1D205771CDD71EA93EC00AD88B9B304F44E "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/knEGrGpfSbuvZCx-DQlROA/zh-cn_image_0000002810166980.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=62E4494D4FB647F2DFA9853860D49B7B4C5E4A2B6A2602538FB4C87C0C451D1D "单击放大")按钮打开配置界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/Dk1lIMH-TMqpMxAkvFI3HQ/zh-cn_image_0000002838446899.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1770FDA831401EC61AC06D1DC2957BBBDF8B7D6115206E09ECD896BAFF7D6FFC)

在配置界面中点击**调试器** 选项并设置**调试类型**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/XA-4ONHDRKaPdAkGuM4s4g/zh-cn_image_0000002838446903.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E1BADB88513C370220528DA8B06180A506614888427DBBF1F7BF4B09670F347)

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

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/EvNkzjJ6SD2wJARdiUVtDw/zh-cn_image_0000002810166984.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E275F493F1764E95FEF2047B43D92268BD9542225786ABE3C201A8071654A48 "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/R0Xa6JS1Rr2IullzZk7yLg/zh-cn_image_0000002810166964.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE21C85226E883AF0CA8E03131250D35E7F78BBEC22641181813C750B364E7A0 "单击放大")按钮打开配置界面。在配置界面**通用** 中设置指定模块的HAP安装方式，勾选**保留应用数据**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/qjEp08rVSi-N85nlJs7AOQ/zh-cn_image_0000002810326964.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6278E1002C09D3D96C422A062AAE2B123E28AF0792CB401B4EB705929418C044)

### 配置自定义调试参数

如果未进行自定义，将按默认配置安装和运行应用。如果开发者需要对应用安装、运行等流程增加参数配置，可在**安装参数** 和**启动参数**下进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/EnwCK2IKSWeL0wjs1YnMNA/zh-cn_image_0000002810166974.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=581D32FF2D9F81221857403EF312E19C4F2CFAA285CDF8E2F26689E185894033)

* **安装参数**
  * **启用源码行跳转** ：勾选**启用源码行跳转** 表示在构建产物中系统组件增加debugline属性，用于开启[ArkUI 界面检查器源码跳转功能](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector#section44774145517)。
  * **安装标志** ：输入bm install命令相关的选项，请参见[bm install 参数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/bm-tool#安装命令install)。如设置"-w 360"，表示将超时等待时间设置为360秒。
* **启动参数**
  * **启动** ：指定在安装应用后启动的Ability。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Ouz4cJ78TzqHodrKVe1aLw/zh-cn_image_0000002810326952.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5DB64382345FCAA20364D68B3723BFD91BE656BB889664526FE9860D4761083)
    * **空**：只安装不启动任何Ability。
    * **默认 Ability** ：默认的EntryAbility，即module.json5文件中配置了"skills"属性的第一个ability；若无配置"skills"属性的ability，则取"mainElement"指定的ability（该ability需存在于"abilities"数组内）；若"mainElement"未指定，则取"abilities"数组内的第一个ability。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/M1zAfEMNTI22X6CBMibOhg/zh-cn_image_0000002838366903.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=30163959E8E6EC67BBCDA2CFB3AC20F5BE64A92305BF13F4DEF95C507AFE0431 "单击放大")
    * **指定 Ability** ：工程中的UIAbility或ExtensionAbility。

      可以在工程中添加UIAbility或ExtensionAbility，详细请参阅[UIAbility开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/uiability)或[ExtensionAbility开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/nQnLR16hSCGrWae2tyRcAQ/zh-cn_image_0000002838366889.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF345D42B2CED46EB01AF1DBC4D3CFFE6FF45D2C6FB4D7765448D14917DA5A67)
  * **启动标志** ：输入aa start命令相关的选项，请参见[aa start 参数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/aa-tool)。

### 配置环境变量

如果开发者需要配置和管理应用开发环境，以及控制应用程序的行为，可配置环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/m1GRDxA2T3-fnd9UpMbvCA/zh-cn_image_0000002810326970.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7BFC528744C7E400AB881E4434B8D3DE8C6A8D6005772135189D19FF7847BF2)

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/JtxxTSJqTyennqI3hfbUJg/zh-cn_image_0000002838366891.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=877712F0C804FEDDD59B1A88F35078180A5CBDD2964D5B26CA6F44AEB148B4C8)按钮，新增一行配置项。当前支持以下配置项：

* ASAN_OPTIONS：在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等，具体可配置的value请参见[配置参数](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-asan-detection#配置参数)。若开发者未配置log_exe_name、abort_on_error，DevEco Studio将自动填充。ASAN_OPTIONS是应用级别的，只在entry和feature模块中配置生效，HAR/HSP模块配置不生效。

> 说明
>
> 当配置环境变量后，**保留应用数据**覆盖安装不生效。

环境变量配置完成后，需确保环境变量已勾选。

## 多模块调试

### 安装多个模块

如果一个工程中同一个设备存在多个模块（如存在entry和feature模块），且存在模块间的调用时，在调试阶段需要同时安装多个模块的Hap包到设备中。此时，需要在**多包推送**中选择多个模块，启动调试时，DevEco Studio会将所有的模块都安装到设备上。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/Cr3kLOYJTESbidODQTxKQw/zh-cn_image_0000002838446915.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8F0D82FF4ABF8EB4C6930920D1FE64AC15DAC8213D280678DAA42E842EAE670 "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/cU9L5Js_R-C3NfPjG0ZkZQ/zh-cn_image_0000002838366905.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=7304CD7E8D317EDA5AC42DFDC5B34B0D710CC93E767668FD66D2B0416FA64179 "单击放大")按钮打开配置界面。在配置界面**通用** 中，勾选**多包推送**，选择多个模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/hHuRewZFQoOVm5je_6kQIQ/zh-cn_image_0000002838446907.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADFF0ECBDB1360E0B1E9D890FF4F4A18BB154ABEA50D04B3E9E9D048FCB5F853)

### 自动安装依赖

如果一个工程中entry/feature/HSP模块直接依赖其他HAR/HSP模块（如entry模块依赖HSP模块）及间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在调试阶段需要同时安装模块包及其所有依赖模块的包到设备中，此时，可以设置**自动依赖**，启动调试时会自动将所有依赖的模块都安装到设备上。

设置方法如下：

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/wGLzWZ4NRH6Se_3ch-I2Jw/zh-cn_image_0000002810166966.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A779802229BB34ACCB540E9B172ADDD3C2FFB73DFBEE4A774EB91923FD690802 "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/2t_n_pogQH6BgdJjIv-T0A/zh-cn_image_0000002838446901.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2A46996C4B7776A5F6012ED535CFB68C158898BC5EB11B7508ED72E89D88074 "单击放大")按钮打开配置界面。在配置界面**通用** 中，勾选**自动依赖。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/o7I7PVwuT1SrfIwgBJZadg/zh-cn_image_0000002810326950.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=896579A4F12611C9DF5C5E8D1CC5BBF4E437B8D0C8910FF2C68DB4758AD8F24C)

在**前置任务** 中，可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/5lbnNhd8SUSjfFakl3hZgQ/zh-cn_image_0000002838366899.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=84ABE53C40E253639E4B00465942BF456F90B17DF11AE834FA487F750640C7B1 "单击放大")添加应用启动前的任务，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/_vjqzZ3zRMe6Pr2TNwLvAQ/zh-cn_image_0000002838446913.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D79793B182B1F5651279635C49EDAD2BAE4737025B668061958454B330DB86EC "单击放大")移除任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/hKSIHDggSX-BF874EV-rNw/zh-cn_image_0000002810166962.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5409F6ED52204A4EA4BC408F6455B8E97139AC927E7840947DA3AA64067BE31 "单击放大")

在勾选**自动依赖** 后，可以同时勾选**多包推送**，从而达到推送所有包的效果。

