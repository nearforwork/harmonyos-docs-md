# 日志分析

> 说明
>
> 打印日志请查看[使用HiLog打印日志](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hilog-guidelines-arkts)。

DevEco Studio提供了"Log > HiLog"窗口查看设备当前所有应用实时打印的日志信息。HiLog默认显示的日志为以下6个部分。

|第一列|第二列|第三列|第四列|第五列|第六列|
|:--|:--------|:---|:---|:---|:---|
|时间戳|进程ID和线程ID|日志标签|应用包名|日志级别|日志内容|

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/umbv-pXQT3OkBIgO9bY2xw/zh-cn_image_0000002793023874.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E8C7708BB1F1BFB47605EBE81B4049849279DA0F7DEBA8B1111B3F204E28342)：单击该按钮可以向上翻页，日志窗口取消自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/0FXcu68YSFeF9oTCMmHJ_g/zh-cn_image_0000002821743815.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=560A630E55B38440C5C5B29D70B364507EE706CFEB51ED420FEE5BF842BF1465)：单击该按钮可以向下翻页，日志窗口取消自动滚动。如果翻页已到底部，日志窗口自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/7Chg3EpiQDWbZfVCDV8w4g/zh-cn_image_0000002821743805.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F31794092EF535CC2020BBDCBCAB08E7ABBFC928186F7E13CC51CA08FAC67D5D)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/7urKiYoyRqimb6oty8SjbA/zh-cn_image_0000002792863904.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FFAE58E84F0A34CB36B1F295DE59122AC23FCC227A48D881944DA4A7F672389)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/hUO8cjKtQTuXMalHP1vk2w/zh-cn_image_0000002821823805.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED760BCB6D7F3A9032B2023C41726B4F03F8AC45D7604D2AD212AC9CD3002175)：单击该按钮可以重新开启日志接收，会重新加载设备缓存日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/sMFrnqilRsC2lAm6zEcA-Q/zh-cn_image_0000002792863894.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F5D99DCCE33FAB8CCF6E9BF3E981503289669C02B91EF0614DF340ACFE4D440)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/m7S_552CSUaRsNsrIKrWDg/zh-cn_image_0000002792863910.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=017678D20FE19B1CAB148F25C23541284E6E3ED03A2F45B428DB41D0ADDB6D52)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/yJU0IgMzRMGPXFUOJaI26A/zh-cn_image_0000002821823807.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=409FD4A4B9BB091628E6563F059797039FE022C88865D42A9CC537CF5B845480)：单击该按钮可以对当前选择的设备进行录屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/xyacbMuFTGy04f-koY15Ng/zh-cn_image_0000002792863896.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8F850153DCB76B4EE250557632EF0AA5DE790AC19AB8D39A6B6C27B07BA1142)：单击该按钮可以保存日志缓存到指定文件（在线日志）或保存离线日志文件（离线日志）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/5qySUSgdR5io96CzzrRFZw/zh-cn_image_0000002793023872.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=6803790C10854C34B6DDBF713C33AE71DB2562A6526B5EE59861EC7BBF49C32C)：单击该按钮可以自动选择和切换已连接的设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/W3Ucu6yaTs6EP7WnZdl7Kw/zh-cn_image_0000002821823795.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ECED593E6F75EC94FE69BE70F5F8534978CF97A556B7F3E5C3A97BA6ACE7005)：单击该按钮可以切换日志视图以及自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/4zGFjUmUTdWgMMBw-AAmiw/zh-cn_image_0000002792863898.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=55D9A8DCCF0A125D708DE7121FB2C3E21717F683FD5603EE52DC2165E1A5B2C4)：单击该按钮可以关闭当前日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/c3MYzgIlS6mt5ehJSPeGyw/zh-cn_image_0000002793023830.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DCF7B12732393A6891F22B1F8091A3E987A529F0A9562DFA3E4BC2C50F86D12)：单击该按钮可以跳转到HiLog日志相关的在线帮助文档。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入希望过滤的信息，即可过滤显示所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/kuNLixKCQrW9uWhOJ2uOtA/zh-cn_image_0000002821823815.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7990D4DE2A6D89660337EEF880C74BD49F5AC5D6D9AA8E7B02DC681D2F09FA1 "单击放大")按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/C7Mach_SRwCWUwO3QqcuQQ/zh-cn_image_0000002821823831.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE64B6B203242DE89D0EA6740DFC494AB2AD27BB5C67659D94C7B911335B6F4B "单击放大")按钮表示是否按照正则表达式匹配过滤，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/dgCSqAKLSrepyyp44wjmeg/zh-cn_image_0000002793023834.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E999CDC595558781AA7C60C59147B76D222FBA9EB139F6F682E0FB8863576435)按钮表示关键字是否高亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/s97bqPEGSY2NLSEN6kt-WQ/zh-cn_image_0000002792863872.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8B1D8F8F0EF9AF75F6CACA10BCA6CD966F16134EB9BE41D573D5A958999B527)

从DevEco Studio 6.0.2 Beta1版本开始，支持使用逻辑运算符&拼接多个关键字，精准搜索日志，&字符前后要有空格。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/P4979I3pRIumJ7SbuvraWw/zh-cn_image_0000002792863912.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C5FFAD529456198A2179E1BC1369F624498437B3E836FCBBA4F37624E307C6E)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，开发者不需要反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/r4jbBRViR76pzmcK0Tlm7A/zh-cn_image_0000002792863870.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5C264B39E682F59990A9E1A8CA45A7ED3D7209A681007B2397EF9B5ABBE99DE)

* All logs of selected app：按照应用进程过滤日志。
* User logs of selected app：按照应用进程过滤用户输出的日志。

当选择All logs of selected app或User logs of selected app时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。
> 说明
>
> 由于设备启动时，USB调试开关没有开启，部分系统应用没注册上，HiLog进程列表无法显示未注册上的系统应用，如需查看此部分的日志，可以[按关键字过滤](#section1264082914019)查看，或者保持USB调试开关打开的状态，重启设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/rvsX-b3fTA-LCY8HyxZdew/zh-cn_image_0000002792863908.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F53EE1759D6086DD4397E35A8474426635CE12E1C7DFE9CBC859F1F861F551FB)

进程选择窗口可输入PID或应用名的关键字搜索要过滤的进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/jpVp7knXTNG9ncACWP73ZA/zh-cn_image_0000002793023846.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E05EDCF6F0810CB34F535A7E8357301767B27160E29FA99A52F6BB7CB460DAE4)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤某一级别及以上的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/rnBxmWKyQKK9gtiWPxwuLQ/zh-cn_image_0000002821823803.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=833E1D48C0A7E4B25245BE7E275BB8772C266F86D6F89BBF4F52FD7D5E36D06C)

如选择Warn级别，则过滤展示Warn级别与Warn级别以上的日志信息，即展示Warn、Error、Fatal三个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/6rTNcBrFTTK83HVE_uX4xA/zh-cn_image_0000002821743821.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=256710733369C406F5743E0DFCD15ED1288F4655051032FD10DA087777B20CAE)

### 按日志标签过滤日志

从26.0.0版本开始，支持根据日志标签过滤日志，可输入多个标签，不同标签之间使用英文逗号分隔。如包含特殊字符，标签需要添加引号。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/4pAGH-yIQ_S6bGXstZ1OlQ/zh-cn_image_0000002821823783.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=50825B2721B878BB4A73D91D5DA351498C22E073B6F280C2AF79D2668E2E8B70)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**Config custom filter**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/VtTQqGCDTMSwPl0I3rVa3A/zh-cn_image_0000002821743813.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=32E1FFCB620B956E2D19FF715EA477DE84F13679BB0A5A5B29E6631DD3FE35EB)

先前介绍的过滤选项此处均可配置，同时增加了Package name和Set to all projects配置项。

* Set to all projects：此配置当前工程及其他所有工程均可用。
* Package name：按应用包名过滤日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/hz1Mz17qSvW3RkKUYx0OEQ/zh-cn_image_0000002821743787.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=74A358D084BC034EE24ED332D50225CA9F69DF8EA13CD8E5334F6A275B44928A)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/NtKsYRRBR12OwML5bNOziw/zh-cn_image_0000002821743795.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=34B03E4B21BB9D3BF2DD412810354FB8C7DE9C21539E60F2E860BA83C0778CF1)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 自定义日志显示格式

开发者可以通过配置自定义格式，限制每条日志只显示用户关注的信息。

点击左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/FP7JMOCsQVyYhy3VojY2bg/zh-cn_image_0000002792863892.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C8EDC59D999704979AC239ABE7A7C7FDB61259E65F59760771CAEB020FC7E70)图标，将弹出自定义格式窗口。

* Standard Views：默认显示所有信息。
* Compact Views：默认显示日志级别与日志信息。
* Modify Views：进入"Hilog Format"窗口后，可以按照需要自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/DBd8toXWRTqPZXZq7m-jUQ/zh-cn_image_0000002793023856.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2C82DE342B48C24DB85419B9AA02CD8C4BF1A67AB7450A6288BC44A7A32FCE4)

在"Hilog Format"中自定义日志格式：

* Use as default view for new windows：新建的HiLog窗口以Standard模式显示还是以Compact模式显示，新建后开发者可再自行切换其显示模式。
* Show timestamp：是否显示日期时间 。 Format：Datetime/Time 显示日期时间/只显示时间。

* Show process id：是否显示PID-TID 。 Include thread id：是否显示TID。

* Show domain/processname/tags：可以勾选以下三个选项决定是否显示domain、processname、tag。 Show domains：是否显示domain。

  Show processnames：是否显示processname。

  Show tags：是否显示tag。

  Total column width：domain/processname/tags列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示以上勾选内容的完整信息。
* Show package names：是否显示应用包名。 Package column width：包名列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示完整信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/eSosc0F8S6StAmps-e02tw/zh-cn_image_0000002792863902.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0823AE484092E9E78D15AB48A1669ECCA249E4C1B145404A31C0C29FDE2C1FC6)

## 超长日志自动换行

当日志的消息过长时，日志窗口可能不能完整显示日志消息，需要拖动滚动条查看信息。此时开发者可以点击**Soft-Wrap** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/EXOJDwenQ_aimUCR2yEZEQ/zh-cn_image_0000002821823781.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=480735F2C425137FBD755566243A34D2C853D438119400C093426EB3CB5ECCD4)控制日志消息自动换行。

**图1**未开启自动换行   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/g-zc_32KQSCnKRFH0sLMCA/zh-cn_image_0000002792863920.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E0AF812CCB1E81922824B4A8118C514438A6869AF89F80276E6DFF9976B44E4)

**图2**开启自动换行   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/vO6E-U0zRTaQF1FXuFvmlQ/zh-cn_image_0000002821823787.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=82E63BA3CE51F1E5808AFD500790E89941497FB590DC428AD837FF30E90CE49E)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击**Scroll to End** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/_J1wzovFRaiKzaY7b824XA/zh-cn_image_0000002821823809.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=50F1A5C70AA83DBA3D6E0500898CD5CD5E61ABFB79660C09BE9FC937B3E8BE64)使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/Qbab882PRmCQKROoEKFLwQ/zh-cn_image_0000002792863888.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=13EC5D2F266202F3DC4535F37D6111F45BB1A060BBFA03265DA7DCD6F4E51BB5)

## 导出日志信息

用户可将经上述步骤过滤后的关键日志信息保存到本地，以便进一步分析。

点击**Export HiLog** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/bPlQwa0mTdWsBhMq752Bfw/zh-cn_image_0000002793023838.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9D292D816D866EA05E0EACBA8B267AEC50200282C0E1115B38042CDE2B3BADA)，在弹出的Export HiLog To窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/B0mVDcr2RZiyFaf6yxOpgA/zh-cn_image_0000002821743785.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=85EB49EA640E6FB33B9937E8368B88E3265589ECFB1251B02DFAB5FF853F3129)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. Log组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击**Clear All** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/5wyPy6MrRBiWg1K3NtEvvw/zh-cn_image_0000002821743781.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CA4A5FB1E62057571C82DD01B1F744F802995300B91319A2C949A3D13851656)，将同时清除设备日志缓存和HiLog窗口日志缓存，以及当前已经打印的日志。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/kBP1OZ0lSnWYrMlDgSxiAQ/zh-cn_image_0000002793023842.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFB496FF10C5FED7DDC29652CCFFAAC95BA14FB0B19B23447181592F513F25F3)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

点击**Settings > Buffer**，进入缓存设置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/U-uUeSLQSFe75ykwYNMayQ/zh-cn_image_0000002793023868.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B93BF5F92DE727E32AD967882D20F2150287ADA28EC529A3182CEE1E9244E1AB)

默认缓存大小为4096K，变更缓存大小需重启HiLog窗口后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/QwfUrYmdTraVEwJreYQdJg/zh-cn_image_0000002793023852.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=922AA0B86447DDE63BBDB5DDDD63B6CBAB54B3D9F87AA099675E5EB5ECC65100)

重启HiLog窗口操作：先点击下方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/7rJUtBeKQj6lh63sfZDCWw/zh-cn_image_0000002821743797.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBD9E9716FCF9D267847B812CDCCD724C4BB1B41DE4E09549D79C509D1D26984)按钮，再点击上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/jJ5WJNpQSWSH6wrE1x5rfQ/zh-cn_image_0000002793023832.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=C387223E684584AA10FFEC41C117FFCD3D9493A4B05958ECA7A5F4B221BFE89C)按钮中的Online Log即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/xJzECAiNSGWsxMi1FsnO8A/zh-cn_image_0000002821743773.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=39CEB1EE83D8D6F56F22288537E326C4A5F1C5ACCD2E2833CD0DE9DB8FF7014D)

当日志量超出缓存时，顶部的旧日志不断被清除，因而顶部日志信息处于不停滚动的状态。此时若想查看此处的日志信息，可在日志滚动时，点击右键，勾选**Pause Output**暂停窗口打印，查看完后再取消勾选，重新开始打印日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/xxsgZq2hTvOofpQ_w9QeUQ/zh-cn_image_0000002792863914.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF9C44D7A12773A0710EFB207EF4D5CF620C0D34207DC43AE24249F42FEBAB99)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存，默认为256K。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/rs3__7VuQLSeTyz5rB7ldw/zh-cn_image_0000002821743811.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF81F01DD620ABA55A763C702C80F9FC6DB3315F6A28303E0838A92915D9A03D "单击放大")

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/kMT40mfzQv6U_UN4DQ9ylg/zh-cn_image_0000002793023878.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=C13AF356ADC93C443836B338A87BA283386C94D625CAF43E0D9A68F24B6D64A6 "单击放大")

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/GbcUeyWdT1OVyUkjEPoUBg/zh-cn_image_0000002821743799.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0388F7DD71F5F8596159DCA9B0C7CDDCA035309BB783D6DD437EE609D1ECCC5B "单击放大")

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

## 查看/导出设备离线日志

DevEco Studio提供查看设备离线日志的功能，支持查看设备中/data/log/hilog路径中的日志，离线日志窗口中展示的是经过解析和DevEco Studio格式化之后的日志。

点击HiLog窗口左上角New，随后点击Offline Log即可打开离线日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/2xy6nKsdTmCdajCO67eSpg/zh-cn_image_0000002793023862.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F509AA196440D10F96EEC349E5FCEEEE44A6EB23C57A8F5E8986CFB802156790)

离线日志窗口左边工具栏中的按钮、日志级别下拉框和搜索框和在线日志的功能一致，设备下拉框仅支持选择真机和模拟器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/3UbEXQVcTaqnDU1VpHw8MA/zh-cn_image_0000002821743801.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=08DBEE414A67650E2D20A30FFA89B6898B045A50EE05B9ABBCE345E39D427ED3)

离线日志支持通过时间筛选设备上的日志文件，默认时间范围为打开窗口时的前三十分钟，除显示格式外，也支持通过键入yyyyMMddHHmm后回车进行时间输入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/epcUi3m8Sw2h3ApkH9txNw/zh-cn_image_0000002821823785.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=908FE0FD8A9C8018D8738E390F16E1688D871A4746039BC36FBB83463A320B1B)

在输入时间之后，日志文件下拉框会进行刷新，点击文件会从设备端下载并自动解析后输出到离线日志窗口。

由于最新的日志文件内容还在更新中，在达到设定的大小前，内容会不断增多。如果重新打开离线日志窗口或者修改时间，日志文件列表都会刷新，会从设备端重新下载最新的日志文件，解析的内容会更多。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/rjwQp3nIRU2Rgt3KJInLng/zh-cn_image_0000002821743793.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A357343ADE4581EE40EDB5461319DDE0A22A09175A3C5CA59A2A5100EAA11AE)离线日志窗口能输出的文本量可参考[设置HiLog窗口缓存](#section106741332995)进行设置，设置较小可能无法显示选择文件的所有日志，推荐设置6M(6144K)。

通过设置窗口的缓存大小可能无法展示完整的日志，可点击左侧工具栏的保存按钮导出离线日志，支持导出解析后未经DevEco Studio格式化的原始日志文件，导出的文件可以看到完整日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/5AEyYMOsReCdUjKKIbSG5A/zh-cn_image_0000002793023840.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B6314F36498D4EC328E9A9C6BFF09D63DB7C4D9168BCA192BE0D0F8838034AE)

## 终止应用

从DevEco Studio 6.0.0 Beta5版本开始，在日志窗口点击**右键 > Force Stop App**，可以终止该日志所属进程的应用，不支持系统应用和release签名的应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/4QQCgVaGTyei4h3dV-6ylQ/zh-cn_image_0000002821823825.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=2563DACE5AB472E049794BAB3CE1E765355F1BAAB249B3011A62449DE5B8AE81)

