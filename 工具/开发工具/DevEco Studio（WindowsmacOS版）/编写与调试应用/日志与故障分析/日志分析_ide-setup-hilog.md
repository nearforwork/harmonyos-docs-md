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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/hgTJBrjpRlCi-csqm1NLnw/zh-cn_image_0000002793023874.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=44E1148139D7C4FCBE8D05339412C45777B681A0713C1FBC138B84B1C1AFD5ED)：单击该按钮可以向上翻页，日志窗口取消自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/j5XnbdRUSii0O8PLBpRKHQ/zh-cn_image_0000002821743815.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C684BC136D701B9E7B2DCA791F69264387889E7FFD249BF1383AFB09511AF39F)：单击该按钮可以向下翻页，日志窗口取消自动滚动。如果翻页已到底部，日志窗口自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/LfAqEmWETgSjhkXNAF9liA/zh-cn_image_0000002821743805.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEEED84FC982D2533BF491317FB0A43F336B0486105D21D172D3C8AAC489CC9E)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/sNys9X5kRaGKY3s6k5m8DA/zh-cn_image_0000002792863904.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D7630D7EA8E20DFF32F00694DDBB871677B53EFE1BC38FC214998578C34D70A)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/-8gXf2R3S-uECMSjZnyVKQ/zh-cn_image_0000002821823805.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=49CA171817841941E7411285700D7B5C7628C439572EE52AEB28C0B6F4CB035F)：单击该按钮可以重新开启日志接收，会重新加载设备缓存日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/eiPaBzEsS4GKdWnEP7SRog/zh-cn_image_0000002792863894.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4176F46BD4CD3FA48CAF1A2A974481191D2AC0F98329D9A712D22B442E7EE7C9)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/JCKbnDemS3mrRT6owbzpaw/zh-cn_image_0000002792863910.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=780B9C44400C44D68E42B287AA5168F973452CF8912A12A26A39266CE5E1713C)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/gr3r6PPERnK4OqVlgECPnw/zh-cn_image_0000002821823807.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B293B1911547D85E312372955670A2D28AB0D3FE498D65EB6EBFC2C02B2EDBF)：单击该按钮可以对当前选择的设备进行录屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/o-cDoED6RKy1asrOEZ93cQ/zh-cn_image_0000002792863896.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB16C3ACDBC278D15CD45E4B906C7DF9EEB36D0531A7D8D6BB95E0DC69709199)：单击该按钮可以保存日志缓存到指定文件（在线日志）或保存离线日志文件（离线日志）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/SO-QRZDbSby_SlSu-Vd5zg/zh-cn_image_0000002793023872.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E2535890CAF7F1EA40AC44F8487C42966436A295377DC94D2DF03FE99D4E5B)：单击该按钮可以自动选择和切换已连接的设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/5IAoS9qAQ9qr01CzfYHhgQ/zh-cn_image_0000002821823795.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=A22DCC1576E6EB1CB8E404343A0C7A9232D2D05FE6DF94414AB4FEB0ED0851DF)：单击该按钮可以切换日志视图以及自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/FmDbPPZsTkyDU_N-Qlajiw/zh-cn_image_0000002792863898.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=3375003E367C3880ED158F503AFE5B5205DAEA07CD749B4DE82C91CD5E2C7972)：单击该按钮可以关闭当前日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/J68s4DWMT0m_hASzZiTSQg/zh-cn_image_0000002793023830.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB5F85BB948A848332359ADA916AEB0E2B489474660AD014AEBB3363E842C528)：单击该按钮可以跳转到HiLog日志相关的在线帮助文档。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入希望过滤的信息，即可过滤显示所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/reBvrWHBQLSyNO9qk0rB-Q/zh-cn_image_0000002821823815.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B854D971EF05A488ABF289A20466253D78974166BC4AC3A447B293B203522939 "点击放大")按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/q4gXt8O1QJOYjS186dZKqw/zh-cn_image_0000002821823831.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1996E4DC389BA9980E76BE8F2038F9A66F90CA60877BD9A7DD082B9BE614120 "点击放大")按钮表示是否按照正则表达式匹配过滤，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/CVdXVMoAR2OlILRj2IILBQ/zh-cn_image_0000002793023834.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6440A41F266385C8C7DE73B56D37ED84B9913C69DA5B076ADCEC891151417376)按钮表示关键字是否高亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/q5pBgk_VRuKnBC4IGu2-cQ/zh-cn_image_0000002792863872.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=403E388D6DFDF79CEF34A30B8CA90980DA529BB51514168C86AF290EB7245295)

从DevEco Studio 6.0.2 Beta1版本开始，支持使用逻辑运算符&拼接多个关键字，精准搜索日志，&字符前后要有空格。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/K23Bmei9R7iQUaHHkCgAew/zh-cn_image_0000002792863912.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=34FA20866B246BEF07B0C49F920E343C2A1C55E32B3F9F87E42BF4A1A0640AD0)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，开发者不需要反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/ql6jaNRtSjqeOVJ83d-Vng/zh-cn_image_0000002792863870.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=524B4CE3AFB8CD8C8F3B13ED0CB7C3174920968BBB767A134B170734A46F8595)

* All logs of selected app：按照应用进程过滤日志。
* User logs of selected app：按照应用进程过滤用户输出的日志。

当选择All logs of selected app或User logs of selected app时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。
> 说明
>
> 由于设备启动时，USB调试开关没有开启，部分系统应用没注册上，HiLog进程列表无法显示未注册上的系统应用，如需查看此部分的日志，可以[按关键字过滤](#section1264082914019)查看，或者保持USB调试开关打开的状态，重启设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/l7WlK0AiQrW4rFaQ0JeK0A/zh-cn_image_0000002792863908.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B4D0BE567BEE3586547D3B20BB1063D92F8AAD27074CAC277892258E0019CFC)

进程选择窗口可输入PID或应用名的关键字搜索要过滤的进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/Wr7XVdhPRw6h17Bqpnb1-Q/zh-cn_image_0000002793023846.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=904A25D53B18AB1FBDD41EEF4AA845623DB57B177D95D3D476C5968A8603C70A)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤某一级别及以上的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/f_KjbEndRe-qio16kkWJUA/zh-cn_image_0000002821823803.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E3D2A0E9C951C9BC64896EF193A07BE1DE2802AA927EBC2D48FB43C6D704B7D)

如选择Warn级别，则过滤展示Warn级别与Warn级别以上的日志信息，即展示Warn、Error、Fatal三个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/_a1CZ4HfSQS0ShrzH-U-Fg/zh-cn_image_0000002821743821.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D23DAD3442423366E74C602E6B2BD33737127A481C60651C05C4C0400338706F)

### 按日志标签过滤日志

从26.0.0版本开始，支持根据日志标签过滤日志，可输入多个标签，不同标签之间使用英文逗号分隔。如包含特殊字符，标签需要添加引号。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/OMtuANJDR-G8hxSIyGCvIg/zh-cn_image_0000002821823783.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDB9027A94819E72ABF07027EF01E8C7D4B8CE75C7217B3A4480F602DFB7C8A8)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**Config custom filter**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/8hg-eNdKRpuJnijUxr6SEA/zh-cn_image_0000002821743813.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=38D1AC51FD7A7BF05C65B914C35F28AF1228DC61E88EEA0EBE581BD1C9A55127)

先前介绍的过滤选项此处均可配置，同时增加了Package name和Set to all projects配置项。

* Set to all projects：此配置当前工程及其他所有工程均可用。
* Package name：按应用包名过滤日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/jCRG1g4eTeuBrmBDKsOP4Q/zh-cn_image_0000002821743787.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C22A4AAF787D7CD38F4A53E386E0CFF79C358B60764323E28F11E579B231529A)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Ury38I2wR7GIYyi3GZ2IRg/zh-cn_image_0000002821743795.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CD0B1C04B4BB496834374214FD3D0FC44A2F58C9C09BC6ED7F77747B00D2F18)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 自定义日志显示格式

开发者可以通过配置自定义格式，限制每条日志只显示用户关注的信息。

点击左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/NuH4WtgIR-eiVTtW8MPv0w/zh-cn_image_0000002792863892.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E124FAF63AEBBD257FF7A73239ABB7614EDB15E0874A7EB3074344606397151)图标，将弹出自定义格式窗口。

* Standard Views：默认显示所有信息。
* Compact Views：默认显示日志级别与日志信息。
* Modify Views：进入"Hilog Format"窗口后，可以按照需要自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/n8QZUDwGT1yeoIE0vq6odQ/zh-cn_image_0000002793023856.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=46480263A8489A7DD52D16BC201ADBA3FC6CBD1D43CB4B23755D45E1FCFA8A3F)

在"Hilog Format"中自定义日志格式：

* Use as default view for new windows：新建的HiLog窗口以Standard模式显示还是以Compact模式显示，新建后开发者可再自行切换其显示模式。
* Show timestamp：是否显示日期时间 。 Format：Datetime/Time 显示日期时间/只显示时间。

* Show process id：是否显示PID-TID 。 Include thread id：是否显示TID。

* Show domain/processname/tags：可以勾选以下三个选项决定是否显示domain、processname、tag。 Show domains：是否显示domain。

  Show processnames：是否显示processname。

  Show tags：是否显示tag。

  Total column width：domain/processname/tags列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示以上勾选内容的完整信息。
* Show package names：是否显示应用包名。 Package column width：包名列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示完整信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/u2kcLKK7Rs6_HihGiAfcSw/zh-cn_image_0000002792863902.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E19A3491402BC30EF7E62A564518D81EF0430D3F5908CE0C58E3454B093E6B1)

## 超长日志自动换行

当日志的消息过长时，日志窗口可能不能完整显示日志消息，需要拖动滚动条查看信息。此时开发者可以点击**Soft-Wrap** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/5robV1lfRsqTmvw9W7-4wA/zh-cn_image_0000002821823781.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B69944F502F22807CAF67BE316FCD4E251E338104DE9F73CD0BB07FD136825AF)控制日志消息自动换行。

**图1**未开启自动换行   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/JwyzD79dTRyG0DoaOU0fgw/zh-cn_image_0000002792863920.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F094C6537A626D63CD2DCD030ED8C2065C132E67FC33CB807366C1076191C7F)

**图2**开启自动换行   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/wuVrihgVSQKZU7zV2Sb1gg/zh-cn_image_0000002821823787.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=9846066C0C3D0EB0FD9554E46A4BC712328EB4A29B8B07FF7273B129B4625155)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击**Scroll to End** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/iFP89vjLRxCb8PaVpskpaw/zh-cn_image_0000002821823809.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDF5F8AD435F0007CA4EF066A3CCA39F7AEC69DC4A5FD998EF57A61AC07F114F)使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/OY6v-x0CQya4qxF38s7yaw/zh-cn_image_0000002792863888.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5BBC28368801F465D488E44ECC9275039BC78E727F12C6050ABC84940FF8B1B)

## 导出日志信息

用户可将经上述步骤过滤后的关键日志信息保存到本地，以便进一步分析。

点击**Export HiLog** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/1QgFPNs7SvWKvPFsOfoC-g/zh-cn_image_0000002793023838.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4AC97CA5674D34318E0D92D0B7326D8B657C9A94C5C54F14F7287EC607823AE)，在弹出的Export HiLog To窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/M38PpgYIQdy2XMLsUXIjZA/zh-cn_image_0000002821743785.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B53F2714F31AF6962C7BA1E614B40C75CC420F4A4E43B0CB88108FB3FD1CFAF4)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. Log组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击**Clear All** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/FtGqXzGwQUSS4GUBrgkH6Q/zh-cn_image_0000002821743781.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D43CF93B0FD32D8534DE1E89FA99E4EBF085A007AECAC57946F28796E655E7DE)，将同时清除设备日志缓存和HiLog窗口日志缓存，以及当前已经打印的日志。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/LiJGuXSNT224wCDM4hqBwA/zh-cn_image_0000002793023842.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B48DD80AB715A0E3E0073DA9E9D35CB5B94579A783C3B73B57ED992A7AE40A3F)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

点击**Settings > Buffer**，进入缓存设置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/O7Ljwrr0StCsp-OvQrxJ_w/zh-cn_image_0000002793023868.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EF80EC85D1F7A08E30A610137D532BF3900EB7CE488ADD4038F79D87EB95E62)

默认缓存大小为4096K，变更缓存大小需重启HiLog窗口后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/E1AUPzasRXSdF-rZGutZOg/zh-cn_image_0000002793023852.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FE6EF1768CD91E63A1B9F091DE9C4E06FEC50372ADC6FB76B469F0523B2FD4E)

重启HiLog窗口操作：先点击下方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/n-XQcm0sQbOEqoxWhYrVfw/zh-cn_image_0000002821743797.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4D81F3DA89A6187396EE9E05C53ACA67EE680D975F70D42F293A8A70BE9670A)按钮，再点击上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/FFEISAUCRmiRAjENdefpjw/zh-cn_image_0000002793023832.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4579B89B4AF04BBC6B1E4C0B5A946D4C1C234A7530F07AE466D67EB95930CD77)按钮中的Online Log即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/PsML2exTSBayzl184duodA/zh-cn_image_0000002821743773.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E4C33E38B3095FA7DD8B74EAD78DA1C0D6B0C6E57F959C920C0F48BA61AB606)

当日志量超出缓存时，顶部的旧日志不断被清除，因而顶部日志信息处于不停滚动的状态。此时若想查看此处的日志信息，可在日志滚动时，点击右键，勾选**Pause Output**暂停窗口打印，查看完后再取消勾选，重新开始打印日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/8_OfVAF0Tu69teL5KEB4Mw/zh-cn_image_0000002792863914.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AF3BE0B52DF0746EA13E6D6EC94461503071A8E872DD8E1B3320D7AAE91795E)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存，默认为256K。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/6XXj2WuPQfSqqG3HPzSLEw/zh-cn_image_0000002821743811.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=22E2E8C3B3622B48996C4735C1A7505539D4F10072B9EA8E773D48A36DC4A1DB "点击放大")

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/NHHzw0c1TPWFWB1031Kw4w/zh-cn_image_0000002793023878.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=586459E70B6BA01281E86B24435C5D1580C687248D03CBBDA3BF29F6406ECA79 "点击放大")

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/XsFfkeXiS2CtBy-6UFEeOw/zh-cn_image_0000002821743799.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4864E5429A7288B5F9DB2C42C223F1BB0A194CDE7D82DA4B102BEEFB23875A72 "点击放大")

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

## 查看/导出设备离线日志

DevEco Studio提供查看设备离线日志的功能，支持查看设备中/data/log/hilog路径中的日志，离线日志窗口中展示的是经过解析和DevEco Studio格式化之后的日志。

点击HiLog窗口左上角New，随后点击Offline Log即可打开离线日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/XSPDO2_sTB2SijB4pdBiCQ/zh-cn_image_0000002793023862.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=92490724F6393B4DBD7F74ED6D1FDC4ECD5A39779E825CDE69F66024AF327A7D)

离线日志窗口左边工具栏中的按钮、日志级别下拉框和搜索框和在线日志的功能一致，设备下拉框仅支持选择真机和模拟器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/IGjSzmq9SWuwbUmSzNmwjQ/zh-cn_image_0000002821743801.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=243838F8AC7A8D4C6DF0BF34AB638D75861256C5082B898BE38DE23A121F5264)

离线日志支持通过时间筛选设备上的日志文件，默认时间范围为打开窗口时的前三十分钟，除显示格式外，也支持通过键入yyyyMMddHHmm后回车进行时间输入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/WeyAVbQ8RrSUpILBvukZdA/zh-cn_image_0000002821823785.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2AABA0FD234A4D9E2EEC6954AA29675AA0E222135B4FB6520BD47D52089A751)

在输入时间之后，日志文件下拉框会进行刷新，点击文件会从设备端下载并自动解析后输出到离线日志窗口。

由于最新的日志文件内容还在更新中，在达到设定的大小前，内容会不断增多。如果重新打开离线日志窗口或者修改时间，日志文件列表都会刷新，会从设备端重新下载最新的日志文件，解析的内容会更多。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/jszd0AjaTvavrrcmIkyDqg/zh-cn_image_0000002821743793.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=3189795E416C38CB78435BE17881CAA9E32187A9234F1C492F463F2378048AD7)离线日志窗口能输出的文本量可参考[设置HiLog窗口缓存](#section106741332995)进行设置，设置较小可能无法显示选择文件的所有日志，推荐设置6M(6144K)。

通过设置窗口的缓存大小可能无法展示完整的日志，可点击左侧工具栏的保存按钮导出离线日志，支持导出解析后未经DevEco Studio格式化的原始日志文件，导出的文件可以看到完整日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/PO84WDakRSKAqs06qjit8w/zh-cn_image_0000002793023840.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6374CEF6E359118885FA25A1521B3C86A1F62220FD5E9772D35A5093BE3E1FC4)

## 终止应用

从DevEco Studio 6.0.0 Beta5版本开始，在日志窗口点击**右键 > Force Stop App**，可以终止该日志所属进程的应用，不支持系统应用和release签名的应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/C6bVf2mpSea6V1vkstMxLQ/zh-cn_image_0000002821823825.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A3B735862A576D79B717753960D4A7F06E9B53BFC29F10B2EE22D2780AA98A7)

