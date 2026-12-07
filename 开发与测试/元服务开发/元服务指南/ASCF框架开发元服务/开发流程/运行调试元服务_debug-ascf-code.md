# 运行调试元服务

完成元服务开发后，开发者可以根据需要，选择使用以下其中一种方式运行元服务。

## 使用本地真机运行元服务

在Phone和Tablet中运行HarmonyOS元服务的操作方法一致，可以采用USB连接方式或者无线调试的连接方式。

具体操作可参考[DevEco Studio操作指导-使用本地真机运行应用/元服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-device)。

## 使用模拟器运行元服务

DevEco Studio提供了模拟器（Emulator），模拟器模拟了真实设备的基本功能，开发者可以更灵活、更高效地进行元服务开发和调试，提升开发体验与效率。
> 说明
>
> * 需使用5.1.1 Beta以上版本的DevEco Studio（[下载地址](https://developer.huawei.com/consumer/cn/download/deveco-studio)）。
> * 与真机相比，模拟器当前仅支持部分能力，具体可查阅[模拟器与真机的差异](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-specification)。
> * 如果运行报错，开发者可参考[模拟器运行问题处理](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/faqs-runtime-emulator)。

具体操作可参考[DevEco Studio操作指导-使用模拟器运行应用/元服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-emulator)。

## 使用热重载功能进行调试

热重载是一种可以实时生效代码的功能。在DevEco Studio中启用热重载功能后，开发者对页面的 css/hxml/js/json 文件进行修改时，调试设备将自动应用更新内容，无需额外操作。大幅减少了重新编译和运行的时间，极大提升开发效率。
> 说明
>
> 开发者也可以通过ASCF命令行工具直接启用热重载功能，详细信息请参阅[开启热重载](https://developer.huawei.com/consumer/cn/doc/atomic-guides/run-ascf-cli#开启热重载)。

### 运行环境要求

使用热重载功能需满足以下条件：

* ASCF 运行时版本 ≥ 1.0.10

* ASCF ToolKit版本 ≥ 1.0.5

* ASCF Plugin版本 ≥ 1.0.4.303

### 开启热重载

1. 连接设备，在DevEco Studio中选择元服务运行的设备。

2. 在"选择运行/调试配置"菜单中选择带 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/wP3T8Bd2SRiLtorxtRT1qw/zh-cn_image_0000002800717160.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=831A631E0425FE108371D8D63818424BD5C61E345579FB52169DAED2BA6DA8DB) 标志的entry，进入热重载模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/--LRe_2HT1uChcrvhJos9w/zh-cn_image_0000002800557226.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE287046D3055E80A2941AD9A90B2C4597F0FEBB8D15076F2D31865FC5A2578C)
3. 点击运行热重载按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/ye0bYGZUT4m_0a8_pLDj_w/zh-cn_image_0000002829237033.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB998395FD1B80A9C185FDA2215AE1EB302092A7815CC2C226112DE2E260527)，开启热重载功能。待热重载启动完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/p8W3U9cMSYeBNzhJ0RrnAA/zh-cn_image_0000002829117099.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=25011514F6141480226318D66925896F20E67D60768FA24F2459B585A70E3186)
4. 此时修改并保存css/hxml/js/json文件，可在设备中实时查看修改效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/47n0UGhMQjuF9-5z212kng/zh-cn_image_0000002800717162.gif?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=B735C77F7E6465DB2C818FEC316829A7ABD267F1B7BB0829CBDB230FFE816C14 "单击放大")
5. 点击停止按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/U8uAmQSkRWKtntym-BKmUQ/zh-cn_image_0000002800557228.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=18EFC07247917CDAEA7C23C10C91627CAF9D534AB4794D7FB94FAE6B0FDA2313)，停止热重载功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/W1xpOw5wTTewrfO3yqSPLg/zh-cn_image_0000002829237035.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=57212FDC107BA7B719F5E9C66C196C79CD7B6E1A6B8F7147605FD36E8D86C5F2)

## 调试运行ASCF源代码

ASCF框架运行时分为视图层（Webview），逻辑层（V8引擎），均支持本地调试。

### 使用ASCF调试器

**版本限制：ASCF Plugin版本 ≥ 1.0.4.304**
> 说明
>
> DevEco Studio 6.0以下的版本，将在浏览器中打开调试页面。

1. 通过"视图-> 工具窗口-> ASCF 调试器"打开调试页面，也可以直接点击左下方工具窗口栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/mOdKj0Z-SgeaeqXqR13OOQ/zh-cn_image_0000002829117101.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF086A2F3FC783B8E8789F9F664510C5CFE6F7779D0632BD6F708AE00E310AA8)（New UI）打开。对于DevEco Studio版本在6.0.0以下的用户，可以在下方工具窗口栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/wcgu7bLjTGSAuSldP59E-Q/zh-cn_image_0000002800717164.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0BB6566855FE1BF271C9264F27ED7750F34D05AF27FF82A55B2A77F1CD4FE34)打开调试页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/Z_XPaI1USz6i__bJJDpViw/zh-cn_image_0000002800557230.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=9374842EF458A05944FDB000BEDAF09DBE65C05ECB1C633D93F9526AB9DD1FC7 "单击放大")
2. 在DevEco Studio运行元服务，详细参考：[使用本地真机运行元服务](#使用本地真机运行元服务)。

3. 调试分为：视图层（Webview）和逻辑层（V8引擎），详细参考：[调试运行ASCF源代码](#调试运行ascf源代码)。

   点击ASCF 调试器的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/JhCLM1c3RciihaetQbrC0g/zh-cn_image_0000002829237037.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE3973AEEC0846367BD5BED7DA5AA882F1D16264E7A697A5C73E349BC2D0F944)按钮，逻辑层（V8引擎）调试会在DevEco Studio中自动拉起，如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/mbY4JyoDRm6krKrF_U3aFQ/zh-cn_image_0000002829117103.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EADCC4AC7DB1C4D4379DC0485C86F2AAB626FACA59DA6E6C5F5FB21FB292219 "单击放大")

   在浏览器中打开"chrome://inspect/#devices"，即可调试视图层（Webview）。
4. 点击ASCF 调试器的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/tkXrm0GfSPmUK7ODePga_g/zh-cn_image_0000002800717166.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF16863D89CA6ACF0160DC8DD10447684FB7C8AA122E5954592008444927177E)按钮，可以停止调试。

### 使用命令打开调试页面

调试ASCF项目模式下，在ASCF项目根目录下使用以下命令开启调试功能。

开启Webview调试和V8引擎调试：

```shell
ascf debugger start
```

执行命令成功后，根据日志提示，[在chrome浏览器上打开调试工具页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-debugging-with-devtools#在chrome浏览器上打开调试工具页面)。

浏览器直接打开V8引擎调试页面：

```shell
ascf debugger start -o
```

关闭Webview调试和V8引擎调试：

```shell
ascf debugger stop
```

单独开启Webview调试：

```shell
ascf debugger start-view
```

单独关闭Webview调试：

```shell
ascf debugger stop-view
```

单独开启V8引擎调试：

```shell
ascf debugger start-service
```

单独关闭V8引擎调试：

```shell
ascf debugger stop-service
```

查看当前调试开启状态：

```shell
ascf debugger status
```

### 打开chrome调试页面

1. 当连接HarmonyOS 5.0及以上设备，ascf debugger start -ct hdc时，在电脑端Chrome浏览器地址栏中输入调试工具地址 chrome://inspect/#devices 并打开该页面。

   当连接HarmonyOS 4及以下设备，ascf debugger start -ct adb时，在日志搜索关键字start debug server url获取调试地址，在电脑端Chrome浏览器地址栏中输入调试地址并打开该页面。
2. 修改Chrome调试工具的配置。

   需要从本地的TCP 9222、TCP 9229端口发现被调试网页，所以请确保已勾选 "Discover network targets"。然后再进行网络配置。9222端口对应Webview调试窗口，9229端口对应V8引擎调试窗口。

   (1) 点击 "Configure" 按钮。

   (2) 在 "Target discovery settings" 中添加要监听的本地端口localhost:9222和localhost:9229。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/8nO7Agj0Q7Gr2rK7opxTfA/zh-cn_image_0000002800557232.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7B5AFCB0AF0C0A3799B19FFBC8A76E335EC3335EDF7AADF601A0C4670DF0101 "单击放大")

### 网络调试

点开Chrome调试>点击Network控制板，面板展示的是has.download、has.upload、has.request、has.getImageInfo请求的资源。点击面板的请求，可以查看详细的网络请求信息。
> 说明
>
> 当前仅支持HarmonyOS 4及以下设备网络调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/QrKteFUKR4qxoqFL2gBK7g/zh-cn_image_0000002829237039.jpg?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DA49139268484FB569ED7199F3B351D79E3450B8AF1DA87D7D24F67F58DF5EB "单击放大")

### 工具链调试功能支持参数

命令行工具调试功能参数，可以通过以下命令获取帮助：

```shell
ascf debugger start --help
```

**调试**

|选项|作用|
|:-------------------|:--------------------------------------------------------------------------------------------------|
|--bundleName|指定调试ASCF的包名。 例如： ascf debugger start --bundleName com.atomicservice.1234568789|
|--open [chrome|edge]|浏览器打开V8引擎调试。支持指定chrome和edge。|
|--deviceId|当PC连接多台设备时，指定调试用设备。 例如： ascf debugger start --deviceId 123456789 可使用命令hdc list targets查询已连接的所有目标设备。|
|-ct --connectorType|设备调试工具类型，支持hdc/adb，默认hdc。当在HarmonyOS 4及以下设备上调试时，需要指定为adb。|

如果暂不支持以上命令，请升级ASCF Toolkit至版本1.0.5及以上，或参考以下方式进行调试。

* Webview调试：开启方法请参考[使用Devtools工具调试前端页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-debugging-with-devtools)。

* V8引擎调试：在manifest.json中，设置debug=true会自动开启调试功能。支持在ascf.config.json配置 "ascfDebugger": "brk" 首行断点。

  支持手动开启V8引擎调试，本地执行 hdc fport tcp:9229 tcp:9225 后，访问 [http://localhost:9229/json](http://localhost:9229/json) 后，复制 devtoolsFrontendUrl 使用浏览器打开调试页面。

### 启用调试异常

如果遇到开启调试失败问题（getDebugger[fport]error，默认[fport]为9222/9229），如果根据日志提示排查后仍无法解决，可能是因为当ASCFToolkit版本≤1.0.9时，用户电脑将localhost解析为ipv6地址，导致工具链无法正确检测到端口。可以升级ASCFToolkit到1.0.10及以上版本重试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/Rd58CviDSAiOij4C12hwMA/zh-cn_image_0000002829117105.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=D71E343034756E28C65F51A4A15AFBC2C619D87646E69E3A52D65303A449196E "单击放大")

## 调试控制台（ASCF Console）

如果想要查看console API输出的日志内容和调用has接口的信息，可以在ascf.config.json中配置 {"enableDevtools": true}, 即可开启调试面板。

在页面上出现 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/ZMA6IfPYRy-6e9hSgMe2Hg/zh-cn_image_0000002800717168.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=60F4809C73581B1CB2A91E409EE057C5E922B3E57FC24597931FE24F5505258D "单击放大") 即说明开启成功。
> 说明
>
> 开启调试控制台可能会影响页面加载时长，生产阶段不建议开启。

调试控制台主要包括以下功能：

### Console日志

* 实时显示console.log/info/warn/error记录；
* Filter框输入关键字已进行记录筛选；
* 使用分类标签All, Mark, Log, Errors, Warnings...等进行记录分类显示
* 长按记录可弹出操作项：
* 复制：将记录数据执行复制操作
* 取消置顶/置顶显示：将记录取消置顶/置顶显示，最多可置顶三条
* 取消留存/留存：留存是指将记录保留下来，使其不受清除
* 取消全部留存：取消所有留存的记录
* 取消标记/标记：标记就是将数据添加一个Mark的分类，可以通过筛选栏快速分类显示
* 取消全部标记：取消所有标记的记录

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/BkGjcWm9R3SHEKw5StSnng/zh-cn_image_0000002800557234.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=26698AC535DA7C2E28F2803D2DF29BDD2EAF7019D4CB454C4C78341298682D31 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/8WpGP-ZjRlewBPqpRnmDTg/zh-cn_image_0000002829237041.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=942512A9FC0B4067461D0113058170E7F7B593A5179D662DBEDAFDA3BC58D949 "单击放大")

### Api（接口调用和网络请求）

* 实时显示has对象下的相关 api 执行记录
* Filter框输入关键字已进行记录筛选
* 使用分类标签All, Mark, XHR...等进行记录分类显示
* 长按记录可弹出操作项：
* 复制：将记录数据执行复制操作，将其复制到剪切板
* 其他操作项含义与Console功能类似
* 点击条目可展示详情

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/n7dn6AKQTBugxiVQEBNeiA/zh-cn_image_0000002829117107.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=2579E4F75F7F2111BC78ED4193B4305B9633BC4D814B934A497A791774251A97 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/R5PkjiO0RKayb9ICBm2KQg/zh-cn_image_0000002800717170.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=96168664F1BFE2E895AFB30C36A9A5241B8425A649C9F2BF0645FA3D6C1BE5CE "单击放大")

### Storage（本地存储）

* 显示 Storage 记录
* Filter框输入关键字已进行记录筛选
* 长按操作项含义与Console功能类似
* 点击条目后，再点击X按钮可将其删除
* 点击Filter框左侧的刷新按钮可刷新全部数据
* 点击条目显示详情

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/sjBkcCVgSXqtaJu_e0dTBw/zh-cn_image_0000002800557236.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=12159E1B3DCB3D57C2EC9B0A1C50A9389DDC18256A833937DDBF6D5906790538 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/yN_4nGhnSESTLsiaAZdlkA/zh-cn_image_0000002829237043.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=38328E70B286E4B1F3769999546B8F34010447816407F231F1A7306AF2527D98 "单击放大")

## 查看ASCF日志

在 DevEco 在底部找到 Log 面板，筛选你正在开发的应用，过滤关键字006F 或 ascf-app，观察是否有告警、错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/J2uEYZsLQda2KVrFtNlLhA/zh-cn_image_0000002829117109.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A9B491CCB74DEF698856D2138A1D5B29F8C2C90007CC9186EF438B84B792F03 "单击放大")

使用ASCF助手在VSCode中开发，查看开发者打印日志，请参考[打开日志](https://developer.huawei.com/consumer/cn/doc/atomic-guides/ascf-assistant#打开日志)。

如果报错中包含 xxx is not defined，可能是对应的 api 在元服务中还未实现，需要对接口做适配。

## ASCF助手调试

1. 点击VSCode下方调试按钮，可以编译运行元服务并拉起调试页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/0CGGdx_OT36UJx6sRpBs_Q/zh-cn_image_0000002800717172.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE34F954B3A719B3A0E78712BE44906DCAED50FFBF10FCD51C5D26FB7F42679D "单击放大")
2. 调试分为：视图层（Webview）和逻辑层（V8引擎），详细参考：[调试运行ASCF源代码](#调试运行ascf源代码)。

   逻辑层（V8引擎）调试会在vscode中自动拉起，如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/hyn141pwRz-MwL2FXoTKDg/zh-cn_image_0000002800557238.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=32A3AE1519CDB8FDA8D3475520652906704EC2440D9966588AE87CA002CB78B5 "单击放大")

   在浏览器中打开"chrome://inspect/#devices"，即可调试视图层（Webview）。

