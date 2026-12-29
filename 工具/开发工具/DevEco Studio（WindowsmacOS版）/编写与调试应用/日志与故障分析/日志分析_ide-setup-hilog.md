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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/DKRB_-w9TamxEypZ3Vr8Xg/zh-cn_image_0000002793023874.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A748820A7D2F3B42D81DF84AB2D467FA5CB40CABD14D5D2D9671E8E04B4075F)：单击该按钮可以向上翻页，日志窗口取消自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/JktoX326S5qw0WvlxaL8og/zh-cn_image_0000002821743815.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1A2F6BA1AB002DE25F0DA7F4C1FE32135CE1E31410FED42417CBEA7C3C903A5)：单击该按钮可以向下翻页，日志窗口取消自动滚动。如果翻页已到底部，日志窗口自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/qM2EMoClQRKl5eDmyn0eyA/zh-cn_image_0000002821743805.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=034D7C381EA0918DF99DA2D61C98E899990519A0B59ED19BB0C9667F5D373D47)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/EZlXPF5eQzOtfZaMG5QrmA/zh-cn_image_0000002792863904.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C95A3412B4BB95402AE9D0721A6D6D44A8ED96F81C1CA4B54D395459C5450985)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/zBNn4QCaS3qJda4PD-tBRg/zh-cn_image_0000002821823805.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD7F3D154E66FADE16E75FC2B10630D63FB88C9594CC6FDE53E291290DFF4C63)：单击该按钮可以重新开启日志接收，会重新加载设备缓存日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/Z6rVM4oLQhK-WJOCqc14Wg/zh-cn_image_0000002792863894.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=371D8DD969352FCA078EDC405043D4496AD42D679166931D472F57AAC05BA1F7)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/osF-13_HQDKIqNGIZFl9Qg/zh-cn_image_0000002792863910.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F7D6B25EF22879B3694B7C377387507172C820BA6F3373636A14C6A3B8C42E5)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/J0dAW_1STIeaVycOvGWyTw/zh-cn_image_0000002821823807.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEDEA052B4C4ED5368E46F0B24B31929712071EF999AEC07782EA01D4875D26C)：单击该按钮可以对当前选择的设备进行录屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/eLiVMxqaSkiRhj6_BIwU7Q/zh-cn_image_0000002792863896.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0729EDADA123903A7D116D98818A063EF47F947B7CF9821FDB8F245505B283BB)：单击该按钮可以保存日志缓存到指定文件（在线日志）或保存离线日志文件（离线日志）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/WyfLO10MSkeLxs11cKJKPA/zh-cn_image_0000002793023872.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8EE720A476E373ACD5AF068D0B47EEBA206B35E029A11B9FF63C8D4B5995B95)：单击该按钮可以自动选择和切换已连接的设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/mhk6Nf5YS4KsgnRwjqlRqw/zh-cn_image_0000002821823795.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=93D0246C81DDA887E7FE574F802DEC69E3B2AC1261EB33BFA022B3427F2E7246)：单击该按钮可以切换日志视图以及自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/CWuYSUVbQB6VySuS12wNrw/zh-cn_image_0000002792863898.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8658C3D088BB6521AA0867215505CF250904382888D4DFF8BED0EA82D6483D9A)：单击该按钮可以关闭当前日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/RPOYAi5gQ2GSQwMlH9pjRg/zh-cn_image_0000002793023830.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=139766FB9188BF1634E05BCA9288161B2F04338A0E98256DD47B546D559612B3)：单击该按钮可以跳转到HiLog日志相关的在线帮助文档。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入希望过滤的信息，即可过滤显示所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/ErBGbX61SRKuxAasUnY0Kw/zh-cn_image_0000002821823815.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFDF8C2B005C491F4B571BA3E58B24FA0291A14A2F31FB48E7E00DE3B71EA0E3 "单击放大")按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/oRLcWqtXTHGJ84b8knc8EA/zh-cn_image_0000002821823831.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=79E20637D75681E7CD56368814C12F4689E417D17A07C23B86A6344645CC9D59 "单击放大")按钮表示是否按照正则表达式匹配过滤，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/IzLxUmwtSAuAE6Tul0DLZw/zh-cn_image_0000002793023834.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=616E5F4DB0D7820839E4B03D1113F31C05C6237E5D8886E982AA37B479636E6F)按钮表示关键字是否高亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/KpPibSQgSL-twydyDFMFsg/zh-cn_image_0000002792863872.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBD52719670AC09D64E6581A8D9BCC212AE28E2657500AD48605E1670AD78806)

从DevEco Studio 6.0.2 Beta1版本开始，支持使用逻辑运算符&拼接多个关键字，精准搜索日志，&字符前后要有空格。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Hp7-0G8zRIeQBmebuAzQ_w/zh-cn_image_0000002792863912.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E71BFDD4616262D0A09B047C487CA1DDEA6C75EE169A1E648EB0DDF20642D07)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，开发者不需要反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/UUwlNLI5SwOJa6XHHM6G5g/zh-cn_image_0000002792863870.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9771E8BB26DA24E6AA30A524766C8526DC234FA709304357AE98474B0CE1D94)

* All logs of selected app：按照应用进程过滤日志。
* User logs of selected app：按照应用进程过滤用户输出的日志。

当选择All logs of selected app或User logs of selected app时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。
> 说明
>
> 由于设备启动时，USB调试开关没有开启，部分系统应用没注册上，HiLog进程列表无法显示未注册上的系统应用，如需查看此部分的日志，可以[按关键字过滤](#section1264082914019)查看，或者保持USB调试开关打开的状态，重启设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/1Xcr0P5DTwSRKm6Jk6okZg/zh-cn_image_0000002792863908.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2A858B35DDADD6AFE4B723E327FAA344B2DB65CE3014BCB003C5A8DBD004200)

进程选择窗口可输入PID或应用名的关键字搜索要过滤的进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/SRONHBtpRGSmnm2Ycl7n8Q/zh-cn_image_0000002793023846.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=457A878DEE347EE31FDD311B116CD74C73733B344E5374C2A1294654F95F1181)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤某一级别及以上的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/YYiSs39nQsuqCVqjxjGBMg/zh-cn_image_0000002821823803.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6566C62AF16DC23C8AF79518970676F57BBAC580E912332A8FD472F319BAF18)

如选择Warn级别，则过滤展示Warn级别与Warn级别以上的日志信息，即展示Warn、Error、Fatal三个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/bTtf8_pkSUS1R2OzVcQcFg/zh-cn_image_0000002821743821.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=32DFBCB15FD71400617DA9BA08033C46C4390C8244521AF289D492725EDD36CC)

### 按日志标签过滤日志

从26.0.0版本开始，支持根据日志标签过滤日志，可输入多个标签，不同标签之间使用英文逗号分隔。如包含特殊字符，标签需要添加引号。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/BvxbmjsnQ3SowC_Z3rtsFA/zh-cn_image_0000002821823783.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF9D0342D255DA5A36A1963C7543D6BD9E1A94B9E3509F3205641193F835D89F)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**Config custom filter**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/Y_RUXrt-QoqVaUTIS1vryA/zh-cn_image_0000002821743813.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E10CB3E544023979FB3854927CAA16A24A62DAA2B5D66AD84C5FF9C9714E108)

先前介绍的过滤选项此处均可配置，同时增加了Package name和Set to all projects配置项。

* Set to all projects：此配置当前工程及其他所有工程均可用。
* Package name：按应用包名过滤日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/rBNjki83RHmQyTo_5Uz7tQ/zh-cn_image_0000002821743787.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E6E20A896E4A31D749EDD98382DE7E20EBD880A3A6384636BBF947588F805A5)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/nrEX7O_dScSEMjGL0-8KTw/zh-cn_image_0000002821743795.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=82356D486F1266D3B770FAB66C886CC5BF127B689E87514BCAB42AFDD524DED1)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 自定义日志显示格式

开发者可以通过配置自定义格式，限制每条日志只显示用户关注的信息。

点击左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/Uor64LLoS6uyklClJhyfeg/zh-cn_image_0000002792863892.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EDF83B23A2FDCC9FF846C3AE15D064001BA158ABAEAFD83B1B2B9A1B4FB680B)图标，将弹出自定义格式窗口。

* Standard Views：默认显示所有信息。
* Compact Views：默认显示日志级别与日志信息。
* Modify Views：进入"Hilog Format"窗口后，可以按照需要自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/3ICXpduoRjWreBuWgq3ZGQ/zh-cn_image_0000002793023856.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=52E8AD0C6B6A3337CB24EB012FEE9B94171705280AD9D41860EE25975B76EBA3)

在"Hilog Format"中自定义日志格式：

* Use as default view for new windows：新建的HiLog窗口以Standard模式显示还是以Compact模式显示，新建后开发者可再自行切换其显示模式。
* Show timestamp：是否显示日期时间 。 Format：Datetime/Time 显示日期时间/只显示时间。

* Show process id：是否显示PID-TID 。 Include thread id：是否显示TID。

* Show domain/processname/tags：可以勾选以下三个选项决定是否显示domain、processname、tag。 Show domains：是否显示domain。

  Show processnames：是否显示processname。

  Show tags：是否显示tag。

  Total column width：domain/processname/tags列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示以上勾选内容的完整信息。
* Show package names：是否显示应用包名。 Package column width：包名列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示完整信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/vznN597YTCaRU89hwFnbUA/zh-cn_image_0000002792863902.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=A69185DF0D3968BF1D0CC4489D06C3E5673BD4A498A42C47A31B383CC2B7AD3B)

## 超长日志自动换行

当日志的消息过长时，日志窗口可能不能完整显示日志消息，需要拖动滚动条查看信息。此时开发者可以点击**Soft-Wrap** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/xcALZgO2RqOzobn4YcOSqg/zh-cn_image_0000002821823781.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3B46680A2133281152BF4FF1FD10596D8EF742A59C83266E9673340E0488E2F)控制日志消息自动换行。

**图1**未开启自动换行   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/nf2ToM8DS1Wd_QjsdD4wfw/zh-cn_image_0000002792863920.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDA4A3B0D9A9ED57F2F116906473A5268320368022A7736A3B673B2AB7636BE5)

**图2**开启自动换行   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/SAj273p_Rw-jlIXiAzwelw/zh-cn_image_0000002821823787.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C4FC5198C3B037D708A06E73C18CA64FAD4F120DF2EEAFA5AE9EC863472C9AB)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击**Scroll to End** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/aBEQCsCkShOj8Qubzt2-jQ/zh-cn_image_0000002821823809.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D25CAAC3CFDE472AADF24E5E377AD87504E8861454248C47AFDECF154175B4AB)使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/4Fu_xAmrTRGV6c-qu43VWQ/zh-cn_image_0000002792863888.gif?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAD0CE0C5E883F1EA645A8168E586104A561D9D28E3AED5FC45AEC8D46EBAF62)

## 导出日志信息

用户可将经上述步骤过滤后的关键日志信息保存到本地，以便进一步分析。

点击**Export HiLog** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/nGTq1vXxR4uJKqjc-YJaxg/zh-cn_image_0000002793023838.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC95223D7AF17E36678E27276177CBD9EF7088477AFE3214F5A65F585A92F0D0)，在弹出的Export HiLog To窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/R7sR75VeSCGrYFbBeknexw/zh-cn_image_0000002821743785.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=31969FB91C6617B4062876B6F580E00084A63AAC590673A5C4B4B7BFEDBBF3D2)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. Log组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击**Clear All** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/vDauaiFeSBe-hNipfmmIxA/zh-cn_image_0000002821743781.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=A925ED43EA235D6312A50D6C58BAF186858F8D0BEB825C495EDB45457E4F2530)，将同时清除设备日志缓存和HiLog窗口日志缓存，以及当前已经打印的日志。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/D8Epm0opTcSWVznAtU_97w/zh-cn_image_0000002793023842.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EBA18DE1A55DFDFF7D8FE71887AE33263EC4078623F178F4AF9FF7BC8E248C9)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

点击**Settings > Buffer**，进入缓存设置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/uCCxaXRDRtKJlRU5N688dA/zh-cn_image_0000002793023868.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=09F1ACE2EF277F8C88AA55923AEB6CAFFB9B6A1A97A8EEAEE86CBBD7ECD5E52C)

默认缓存大小为4096K，变更缓存大小需重启HiLog窗口后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/n2zD2oLVT9-QKW3LFOKxOA/zh-cn_image_0000002793023852.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6D45B45D47B1E686B062E60DA84249334338BD9B5B57AD50B8FB5BC99B0ECFC)

重启HiLog窗口操作：先点击下方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/veT9Pw0WSI-MIWO-MAWbNQ/zh-cn_image_0000002821743797.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=17A7B8E151F185C4238B101DBC5111A1F162D40C7913B37CF0AC680396FA4B75)按钮，再点击上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/oV9Zfx3hR6OkaHio40kSEQ/zh-cn_image_0000002793023832.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=820A4DFFF2FA86A1D05F55570ED9B26189C33725A7B137A37C64E717AF8EEFDB)按钮中的Online Log即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/pyAjpGqGQfuiEuJlAWTkUQ/zh-cn_image_0000002821743773.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F25938D2DE8B6B22BB055C04C1FD31A04D537F3B50FB865521906C923B461662)

当日志量超出缓存时，顶部的旧日志不断被清除，因而顶部日志信息处于不停滚动的状态。此时若想查看此处的日志信息，可在日志滚动时，点击右键，勾选**Pause Output**暂停窗口打印，查看完后再取消勾选，重新开始打印日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/jHSxEgiSRgmQj9BoXwLtcg/zh-cn_image_0000002792863914.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=39AA0782FAECA5186A4E0D79EA57A7DB03AB4FC76084996CE8A1B7B6D6FCC511)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存，默认为256K。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/TyxUzda4Qr-Z3v1zx1eNCQ/zh-cn_image_0000002821743811.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DAC479CF1DBB0D5B43095F9F644F1DA58B1B2F6BD7DD80EB337EBB07D37FF29 "单击放大")

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Pe5zGAUjS6GYLrA-Qh5A6A/zh-cn_image_0000002793023878.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F0DB72F5858FF0C8A9A9ABAC32656D987903B01A2585EF98F768CA0FF68FE64 "单击放大")

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/3KXBeyp7Qo6jXXDlm8uyJw/zh-cn_image_0000002821743799.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1DBFEBEDD984472B95132891E9202906590A130F0564E93A571EC69662FDFA2 "单击放大")

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

## 查看/导出设备离线日志

DevEco Studio提供查看设备离线日志的功能，支持查看设备中/data/log/hilog路径中的日志，离线日志窗口中展示的是经过解析和DevEco Studio格式化之后的日志。

点击HiLog窗口左上角New，随后点击Offline Log即可打开离线日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/zdIpoxoKSO-LmDoAVn-IqA/zh-cn_image_0000002793023862.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F470D6CC0F1BC99584691451975AFC25B0497D35400EFAA5EB7231E3D441B7E)

离线日志窗口左边工具栏中的按钮、日志级别下拉框和搜索框和在线日志的功能一致，设备下拉框仅支持选择真机和模拟器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/yTuXp_PESPWF3ZJebLF3BA/zh-cn_image_0000002821743801.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=18F73BDDC3B158C7D87D8A195427B6630E66F9D13BE17D99E524D6B816B8FE39)

离线日志支持通过时间筛选设备上的日志文件，默认时间范围为打开窗口时的前三十分钟，除显示格式外，也支持通过键入yyyyMMddHHmm后回车进行时间输入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/OfmX7vhzRouexpsGm16KxQ/zh-cn_image_0000002821823785.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=B31F4D0D102104938FB85CA3D55DFAD655A8F25A1014B1DAAA25219B0FC25DF8)

在输入时间之后，日志文件下拉框会进行刷新，点击文件会从设备端下载并自动解析后输出到离线日志窗口。

由于最新的日志文件内容还在更新中，在达到设定的大小前，内容会不断增多。如果重新打开离线日志窗口或者修改时间，日志文件列表都会刷新，会从设备端重新下载最新的日志文件，解析的内容会更多。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/NuhbQJwHTdCFsI42PDzG9Q/zh-cn_image_0000002821743793.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=07C4090C7E1E6F91193CA764F255340268428382E8D87FE32B2F3B0B69EC3D20)离线日志窗口能输出的文本量可参考[设置HiLog窗口缓存](#section106741332995)进行设置，设置较小可能无法显示选择文件的所有日志，推荐设置6M(6144K)。

通过设置窗口的缓存大小可能无法展示完整的日志，可点击左侧工具栏的保存按钮导出离线日志，支持导出解析后未经DevEco Studio格式化的原始日志文件，导出的文件可以看到完整日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/ak0HFPsMT-qUICXboiWrIA/zh-cn_image_0000002793023840.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D4D23E31B03ECBA4DD710814E27955BD90CA5FF1DD39D2E91E90877057AE69A)

## 终止应用

从DevEco Studio 6.0.0 Beta5版本开始，在日志窗口点击**右键 > Force Stop App**，可以终止该日志所属进程的应用，不支持系统应用和release签名的应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/_VTaOKe3ToCeuHqJov4vMQ/zh-cn_image_0000002821823825.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DE620FF957BCE5B8F06F76B4847A53D8831B3E1169AAE2592E5E17F9060A313)

