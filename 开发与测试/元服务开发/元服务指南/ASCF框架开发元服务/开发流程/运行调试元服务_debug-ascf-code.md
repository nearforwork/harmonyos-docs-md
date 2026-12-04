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

2. 在"选择运行/调试配置"菜单中选择带 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/HMMa6Y6bSW2YhcVnjiA58w/zh-cn_image_0000002797159540.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA49AF582EABCCC1B8F8FD10059B100B2B942E149C17ADEF9A6BC52D29EA7230) 标志的entry，进入热重载模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/HtT8buWvQ4GZSCuPBgTK8A/zh-cn_image_0000002796999600.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=A57E50577DA5DA8188F2DCEFC5365C2644A184B57E9FDA74494BE33275317C3C)
3. 点击运行热重载按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/Vq2DOVysQXSl6DSn6sXKyg/zh-cn_image_0000002825599507.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3380703E2B49C1755E73CB3AC64774378EEFB3D0F8F38912E1EA90870D085B2)，开启热重载功能。待热重载启动完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/jQejXhNaQSG5OVXGWpXf0A/zh-cn_image_0000002825519541.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=50A519A6F5934127B5D6DEF38F24679994FC7CEFDDE3FC56389F77BD4E257B02)
4. 此时修改并保存css/hxml/js/json文件，可在设备中实时查看修改效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/O_Nu5dGaSCegdBE1IlfLhg/zh-cn_image_0000002797159542.gif?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=48FC0059B01BC0A5FC94B035031038030215D137A6D000AB9102032BFD518140 "点击放大")
5. 点击停止按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/ggu2iZ37R9q1XaZDF1J5MQ/zh-cn_image_0000002796999602.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=F68B4B0861FE1455C243DB366C2598E1B7CF4ED5A0965B505CD80AA4CCE83108)，停止热重载功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/tGBhtRJeQs6ObseBMl09Hw/zh-cn_image_0000002825599509.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=C852363D3A08BA3132EBE20DBCE1357148C7D97F3585F3415013C27C7DB8763A)

## 调试运行ASCF源代码

ASCF框架运行时分为视图层（Webview），逻辑层（V8引擎），均支持本地调试。

### 使用ASCF调试器

**版本限制：ASCF Plugin版本 ≥ 1.0.4.304**
> 说明
>
> DevEco Studio 6.0以下的版本，将在浏览器中打开调试页面。

1. 通过"视图-> 工具窗口-> ASCF 调试器"打开调试页面，也可以直接点击左下方工具窗口栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/ocQ37s1EREOwe7amk7Xo9w/zh-cn_image_0000002825519543.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E92CCB9993338FD6619395F22026332C5E104C87E04151A9CA515AC42C364BA)（New UI）打开。对于DevEco Studio版本在6.0.0以下的用户，可以在下方工具窗口栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/CQABwWYUTBuzT-obWS5MHQ/zh-cn_image_0000002797159544.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E0B9E34E48EF2DCEB0894D098B4D3309379A64E9A42FA930CB3845D517A1D22)打开调试页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/nPD-LakYQveMhX5LB8HCWw/zh-cn_image_0000002796999604.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=62F1271C7512DD717737BD0D2451B1F1DF31C56B41F3CF04F3DA617D60AF4B6F "点击放大")
2. 在DevEco Studio运行元服务，详细参考：[使用本地真机运行元服务](#使用本地真机运行元服务)。

3. 调试分为：视图层（Webview）和逻辑层（V8引擎），详细参考：[调试运行ASCF源代码](#调试运行ascf源代码)。

   点击ASCF 调试器的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/FMePhAXGR0i0lt_l7k2JQw/zh-cn_image_0000002825599511.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=80907E731DA598B75A5F9F21F682EE8C4C9516DA1337A499B26AD6167DDCD628)按钮，逻辑层（V8引擎）调试会在DevEco Studio中自动拉起，如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/6JJg_9aNRZexFAohAJOZGA/zh-cn_image_0000002825519545.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=35472B20F9A1C66E91291B21ED278466CC332D8C5D02782F7CC49FE68A1241B7 "点击放大")

   在浏览器中打开"chrome://inspect/#devices"，即可调试视图层（Webview）。
4. 点击ASCF 调试器的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/R9qSYZuwTOSc1aaRXMTthg/zh-cn_image_0000002797159546.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=13F0E8054F9993F764963E20212F852960AF4DC3293A8EC3B2679BEE7C191035)按钮，可以停止调试。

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/klGCU5SvTfmaAeuHfLmgrA/zh-cn_image_0000002796999606.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ECD88C6CCC12E901C019B679850FA8E607F295FC88B204D4F10C259121F03B1 "点击放大")

### 网络调试

点开Chrome调试>点击Network控制板，面板展示的是has.download、has.upload、has.request、has.getImageInfo请求的资源。点击面板的请求，可以查看详细的网络请求信息。
> 说明
>
> 当前仅支持HarmonyOS 4及以下设备网络调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/WgnB26C5Sne97O_d_K2ICQ/zh-cn_image_0000002825599513.jpg?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EEECCEA1366932909EB78486388488EDC3D900AF6FB72A9884F96E078AD0BFB "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/2r7UHrtaSVehiHTccoiS7w/zh-cn_image_0000002825519547.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=98869B4652964FC53FB205709F8D3A9FF9132C0BA4392788558C927C91F0889B "点击放大")

## 调试控制台（ASCF Console）

如果想要查看console API输出的日志内容和调用has接口的信息，可以在ascf.config.json中配置 {"enableDevtools": true}, 即可开启调试面板。

在页面上出现 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/zvKMy4sPRJeRKsbxolydxw/zh-cn_image_0000002797159548.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=356724D16FE0413A25F51D316BAB3C3E028BCC40CEF0598ED98438B09D526D0F "点击放大") 即说明开启成功。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/oRCGz1z1ShSRO_G2pPUw5A/zh-cn_image_0000002796999608.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=000A39DCF07A24F16B3166EA5B19488A4B35E4C5CCD5C44DE53A9D2CDF36B6CC "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/oy7x3uWUSPu95stshyEmkg/zh-cn_image_0000002825599515.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B9C18CF826F995F50A4C4A9EB98CCD3C440C502F290181B0838FD0B0FEC2C6B "点击放大")

### Api（接口调用和网络请求）

* 实时显示has对象下的相关 api 执行记录
* Filter框输入关键字已进行记录筛选
* 使用分类标签All, Mark, XHR...等进行记录分类显示
* 长按记录可弹出操作项：
* 复制：将记录数据执行复制操作，将其复制到剪切板
* 其他操作项含义与Console功能类似
* 点击条目可展示详情

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/gGoIIKaaTRag3ciYh87Zug/zh-cn_image_0000002825519549.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=37A3209EA5AB21F2D5ED2A72AB939437200964DD0304B35E05924171F427CD4F "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/dqswZ7R1R-2Uk1Le8JMJlA/zh-cn_image_0000002797159550.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C669D88859CE3666DB4CF5470FF646058EB792D6B7C67F3BE19572C42481662 "点击放大")

### Storage（本地存储）

* 显示 Storage 记录
* Filter框输入关键字已进行记录筛选
* 长按操作项含义与Console功能类似
* 点击条目后，再点击X按钮可将其删除
* 点击Filter框左侧的刷新按钮可刷新全部数据
* 点击条目显示详情

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/hBqJ60yIQF-M5GaYHiMAzg/zh-cn_image_0000002796999610.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B556238A0D253EE14D89917855E4205823E283382E9E321138709E0E91178CB "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/X4Yadr-kQy605lF5RBwfXQ/zh-cn_image_0000002825599517.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=A87C0DE08CCE70CBCD2F1F2F95FC3D4805BFA296B8858944B8827CFA5E08D054 "点击放大")

## 查看ASCF日志

在 DevEco 在底部找到 Log 面板，筛选你正在开发的应用，过滤关键字006F 或 ascf-app，观察是否有告警、错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/kkHlpnL0Q6yxJ28yYaCntA/zh-cn_image_0000002825519551.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C5DAB76ADDFF6CBB9687BCD17C5BB153ED013ABDFA6677C2BAD2C13BC8D4B8D "点击放大")

使用ASCF助手在VSCode中开发，查看开发者打印日志，请参考[打开日志](https://developer.huawei.com/consumer/cn/doc/atomic-guides/ascf-assistant#打开日志)。

如果报错中包含 xxx is not defined，可能是对应的 api 在元服务中还未实现，需要对接口做适配。

## ASCF助手调试

1. 点击VSCode下方调试按钮，可以编译运行元服务并拉起调试页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/gEH5bqkkSzOO4ZkyF3TU9w/zh-cn_image_0000002797159552.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=0890327ABBD5AB0781938F5A39434521BDB140AB784B91CD58C5C9F208DCD25B "点击放大")
2. 调试分为：视图层（Webview）和逻辑层（V8引擎），详细参考：[调试运行ASCF源代码](#调试运行ascf源代码)。

   逻辑层（V8引擎）调试会在vscode中自动拉起，如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/r-J0QE0rSc21eNnyxoRRwQ/zh-cn_image_0000002796999612.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=04B6808E60E757E6A371CCFDF140CAD5D9AB3B79A70C538B8499B564A547E3FD "点击放大")

   在浏览器中打开"chrome://inspect/#devices"，即可调试视图层（Webview）。

