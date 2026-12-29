# 自定义运行/调试配置

## 配置应用可调试

应用是否支持调试，根据app.json5的debug字段和build-profile.json5的debuggable字段综合判断，app.json5的优先级高于build-profile.json5。

1. 在app.json5中配置debug字段：
   * true：应用支持调试。
   * false：应用不支持调试。
2. 如果没有配置debug字段，则根据build-profile.json5的debuggable字段判断应用是否支持调试。
   * true：应用支持调试。当[构建模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-compilation-options-customizing-guide#section192461528194916)不是release时，debuggable的缺省值是true，即支持调试。
   * false：应用不支持调试。当构建模式为release时，debuggable的缺省值是false，即不支持调试。

## 设置调试代码类型

点击**Run > Edit Configurations > Debugger**，选择相应模块，设置Debug type即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/NOGgsCFKQfqfqgHCFVWbZg/zh-cn_image_0000002821823331.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=E85E75B6F369EDF6C44D168E8ED344151CEF753EC19715521727BCCBAF39C32E)

工程调试类型默认为**Detect Automatically** ，关于各调试类型的说明如下表所示：

|调试类型|调试代码|
|:--------------------------|:-------------------------------------------|
|**Detect Automatically**|新建工程默认调试器选项。根据工程模块及其依赖的模块涉及的编程语言，自动启动对应的调试器。|
|**ArkTS/JS**|* 调试ArkTS代码 * 调试JS代码|
|**Native**|仅调试C/C++代码|
|**Dual(ArkTS/JS + Native)**|调试C/C++工程的ArkTS/JS和C/C++代码|
[**表1**调试类型配置项]

## 设置HAP安装方式

在调试阶段，HAP在设备上的安装方式有2种，可以根据实际需要进行设置。

* 安装方式一：先卸载应用/元服务后，再重新安装，该方式会清除设备上应用/元服务所有的缓存数据。 从DevEco Studio 4.1 Canary2版本开始，支持当代码无变化时，不进行推包安装。即根据模块有无变化来判断是否重新推送安装模块包，在运行调试时仅将有变化的模块及依赖它的模块重新推送安装至设备上。如entry依赖了HSP模块，当HSP模块有变化，运行调试时将同时推送安装HSP模块和entry模块。

* 安装方式二：采用覆盖安装方式，不卸载应用/元服务，该方式会保留应用/元服务的缓存数据。

设置方法如下：

单击**Run > Edit Configurations** ，设置指定模块的HAP安装方式，勾选**Keep Application Data**，则表示采用覆盖安装方式，保留应用/元服务缓存数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/7FD8TlhITdeLpmAZqpZhfQ/zh-cn_image_0000002821823321.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=A481E7870E25DF0CEE82792D6740D4F901755AF3766E0D2CCD084DB56299EF8E)

### 配置自定义调试参数

如果未进行自定义，将按默认配置安装和运行应用。如果开发者需要对应用安装、运行等流程增加参数配置，可在"Installation Options"和"Launch Options"下进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/9BwCRYKVTWiFyE8cPcyjtg/zh-cn_image_0000002793023372.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4792E6FAB3560162BDBE5739E91B069CB7C34BE7E48D063E892C20D1EB2CD9D)

* Installation Options
  * DebugLine Support：勾选Enable DebugLine表示在构建产物中系统组件增加debugline属性，用于开启[ArkUI Inspector源码跳转](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector#section1226015494335)功能。
  * Install Flags：输入bm install命令相关的选项，请参见[bm install 参数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/bm-tool#安装命令install)。如可以设置"-w 360"，表示将超时等待时间设置为360秒。
* Launch Options
  * Launch：指定在安装应用后启动的Ability。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/Kc4X0XabSTCWNGuZTnXpOg/zh-cn_image_0000002821823319.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=80765C64EA6CE5E5042F349F2BA5D2D40F3B842EB67DE30656EEE3E253B82ABF)
    * Nothing：只安装不启动任何Ability。
    * Default Ability：默认的EntryAbility。
      * Stage模型：module.json5文件中配置了"skills"属性的第一个ability；若无配置"skills"属性的ability，则取"mainElement"指定的ability（该ability需存在于"abilities"数组内）；若"mainElement"未指定，则取"abilities"数组内的第一个ability。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/kz0v9zVSSNGtbPCCa_S8_w/zh-cn_image_0000002792863410.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=76C1469042AA759FBC1915F9E36FEA1515AE45EB968BCD80EEE07E360704E2DC "单击放大")

      * FA模型：config.json文件中配置了"skills"属性的第一个ability；若无配置"skills"属性的ability，则取"mainAbility"指定的ability（该ability需存在于"abilities"数组内）；若"mainAbility"未指定，则取"abilities"数组内的第一个ability。
    * Specified Ability：工程中的UIAbility或ExtensionAbility。 您可以在工程中添加UIAbility或ExtensionAbility，详细请查看[UIAbility开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/uiability)或[ExtensionAbility开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/extensionability-overview)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/GuFC9wLJTMuwVQIoDYTm7Q/zh-cn_image_0000002821743317.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17E96B53882F9C21FF028E1532E60C9529915757FAE2E8642A54B7F1783FB63)
  * Launch Flags：输入aa start命令相关的选项，请参见[aa start 参数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/aa-tool)。

### 配置环境变量

如果开发者需要配置和管理应用开发环境，以及控制应用程序的行为，可在**Environment Variables**下配置环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/Wr_YI4-UTZy3c19mbndoOA/zh-cn_image_0000002793023376.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=349B9F2135596BC7CA3A431DDDF31543DB2D1431727CFC832CCA026851BEAC0A)

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/1bqCHAwrSBS9ZGV3uU3FqQ/zh-cn_image_0000002792863414.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F15EBED30C3F70C9F7D7B227917CA6BE3D20554A0C5CBDB6E9DC01482C78F7E)按钮，新增一行配置项。当前支持以下配置项：

* ASAN_OPTIONS：在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等，具体可配置的value请参见[配置参数](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-stability-asan-detection#配置参数)。若开发者未配置log_exe_name、abort_on_error，DevEco Studio将自动填充。ASAN_OPTIONS是应用级别的，只在entry和feature模块中配置生效，HAR/HSP模块配置不生效。

> 说明
>
> 当配置Environment Variables后，"Keep Application Data"覆盖安装不生效。

环境变量配置完成后，需确保环境变量已勾选，勾选后点击**Apply**才可生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/fQcF0LNjSZ2cFSe1Oz1-Bg/zh-cn_image_0000002821743319.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=E69D9F0EF706B7E8D04070A7D2C774519768AC3161E235F6546B9B859782CD1C)

## 自动映射WebView调试链接

当应用中含有需要调试的WebView组件页面时，可以通过浏览器的DevTools工具进行页面调试，具体可参考[使用DevTools工具调试前端页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-debugging-with-devtools)。调试WebView组件需要执行转发端口等繁琐的命令行操作，因此可以在DevEco Studio中勾选**Auto WebView Debug**，该操作会在应用启动后两分钟内自动监听可调试的WebView进程并完成端口转发。

该功能从DevEco Studio 5.0.5 Release版本开始支持。

设置方法如下：

单击**Run** **>** **Edit Configurations** ，在**General** 中，勾选**Auto WebView Debug**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/muhA871AS06ZIa5dn9OS6g/zh-cn_image_0000002821823309.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=F31EE5C0914C88ED8578B0F506DB4219FF9202852EC4499E29B9944FDC016862)

开启后，当检测到设备上有可调试的WebView组件进程时，会在Run面板中打印转发成功的端口，通过浏览器的DevTools工具连接该端口即可进行WebView调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/516_EEqgS-m7tPWY6Pw_qA/zh-cn_image_0000002821743327.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C3D2D53179761A95662561DEAB11CDFF742067FCA492744D714028BB6F7AA40)

## 多模块调试

### 安装多个模块

如果一个工程中同一个设备存在多个模块（如存在entry和feature模块），且存在模块间的调用时，在调试阶段需要同时安装多个模块的Hap包到设备中。此时，需要在**Deploy Multi Hap** **/Hsp**中选择多个模块，启动调试时，DevEco Studio会将所有的模块都安装到设备上。

设置方法如下：

单击**Run > Edit Configurations** ，在**Deploy Multi Hap** **/Hsp** 中，勾选**Deploy Multi Hap/Hsp Packages**，选择多个模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/jeKpnZ9aSr-f_qAau0BUmA/zh-cn_image_0000002792863398.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0178D041340395CD1AC2A0D7D154A9BD3F0DB78CCED3432D30CA887E139D542)

### 自动安装依赖

如果一个工程中entry/feature/HSP模块直接依赖其他HAR/HSP模块（如entry模块依赖HSP模块）及间接依赖其他模块（如entry模块依赖HAR模块，HAR又依赖HSP模块），在调试阶段需要同时安装模块包及其所有依赖模块的包到设备中，此时，可以设置**Auto Dependencies**，启动调试时会自动将所有依赖的模块都安装到设备上。

设置方法如下：

单击**Run > Edit Configurations** ，在**General** 中，勾选**Auto Dependencies。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/_fs0hDCJQL6IBUOzoZhLfA/zh-cn_image_0000002821823329.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=54597667BF01EBC2FB2184C97884B4EDFFADFB417E70C77D16FBCE0791355A53)

在Before launch窗格中，您可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/fFheljZUQWmX3KYIhGx-Vw/zh-cn_image_0000002792863416.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=D307F9C05CE68AFFCDC3D2606ACB53785F402D6514DC7856680F2C7DF985722A)添加应用启动前的任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/eqYDRTeOTEm3RgWtAQTr9Q/zh-cn_image_0000002793023380.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0193659637EB3E2EDC8C9D856DC2EF563424DB87AF66493A95E9913D1BD181E)

也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/u1611XdJRUShgnAcQAMXAA/zh-cn_image_0000002793023382.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DEA00B74B2F34FB0AC8821E2EFA7EB9E72E3B13C71A4FF526F771CCCCF68DA8)移除任务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/2BrPPOj_S0axv_BT72VHsg/zh-cn_image_0000002793023368.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=498845D605C31D9C62E099C6D5B4E27ACEF183E4C830464D658E7CDF1E845755)

在勾选**Auto Dependencies** 后，可以同时勾选**Deploy Multi Hap/Hsp Packages**，从而达到推送所有包的效果。

## 多设备运行

从DevEco Studio 6.0.2 Beta1版本开始，支持同时在多个设备上运行应用，包括真机和已启动的模拟器。

1. 在设备选择框中，点击**Select Multiple Devices** ，弹出多设备选择框。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/yaZeqx1eRAOLGGE8fT7BJA/zh-cn_image_0000002792863402.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0889FD7F3181C598ECA76049C6910AA081DECFD47BD8EC82E6FA11DAAFA5783)
2. 选择需要推包运行的设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/SzbDO9zOTs6X2pUZc25RzA/zh-cn_image_0000002793023384.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=80E87B413ACA4C4CFF1786CDC740C1F542B3DCF67771DB33403582931220BC7D)

3. 设备栏会出现Multiple Devices(N)，表示选中N个设备，点击运行按钮即可同时在选中设备上运行应用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/fXB0j6ZNTAWwgCFIHPbyyw/zh-cn_image_0000002821823327.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=35568EE82FB7C145987B90E3539171A9619640189EBF290C997C5331B41F3362)

