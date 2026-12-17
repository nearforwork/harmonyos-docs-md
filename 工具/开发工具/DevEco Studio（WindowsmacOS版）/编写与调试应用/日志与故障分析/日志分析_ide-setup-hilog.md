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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/UFmFdF4qSXmEkyON52rzGw/zh-cn_image_0000002793023874.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=95E7F32EE375C023469327FD749F1A6CDC53DEC6C4F8F1C24C6E3312055215E3)：单击该按钮可以向上翻页，日志窗口取消自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/xCuEkol1Qf-KZik4p3u82Q/zh-cn_image_0000002821743815.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6C6619626117036A714AF8BFE314E88BC2109861C23C57240A5E0F96089B0AE)：单击该按钮可以向下翻页，日志窗口取消自动滚动。如果翻页已到底部，日志窗口自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/WVonrzxeQKexS5UpBI5Byw/zh-cn_image_0000002821743805.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DACBA00023700D4F4E155B01915161C31E140C8C9BAB00A7E679555C781D88D)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/aWr8q1xeS422rl6EFxJKzg/zh-cn_image_0000002792863904.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB9FB35A98DD56DB7D71040EA34685DF0B46CFB668868789E4C1C18BBF3ABFDB)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/hRsS6Q4iQDasxb4JEVH71A/zh-cn_image_0000002821823805.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=38E120293D487DA0D2D1E82DCB7AFF9ECBCBFDFED3DA6CF1BCB4B1B306CE573D)：单击该按钮可以重新开启日志接收，会重新加载设备缓存日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/a_f3AMB7R2OyAH1pmaEdnQ/zh-cn_image_0000002792863894.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CD26DBC8412E735746FE6A2E7AF30AA0B0F58A51080DE6D7E97C030BF6B6C12)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/Y6ibqBdoQ6acHVnFEqpWJw/zh-cn_image_0000002792863910.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=48FD30A8923B5467AA1A1F924F74C54493445F83BC55005C44295BD04BBAAE64)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/67celKb5RCCUBwOvusQMRQ/zh-cn_image_0000002821823807.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA6267DA067CAAC315B71903D6C4F2DA41EEC7E0C10B218B1C60A7BC3B567327)：单击该按钮可以对当前选择的设备进行录屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/n5yD6PKERFalhU9ezbQ9cg/zh-cn_image_0000002792863896.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A74F3C468F6D5ED60AF33C0183B092DED6C91AEDC86F9858AD91AB5A3D490EFC)：单击该按钮可以保存日志缓存到指定文件（在线日志）或保存离线日志文件（离线日志）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/NXnZr11ZSJWjnhxYbmPzAw/zh-cn_image_0000002793023872.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1BF1212337D2751FCDC2533151E31BC1A98350EB931050F61323684D4CB33A8)：单击该按钮可以自动选择和切换已连接的设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/jyksP5a7QvWNw8KKQs3iKg/zh-cn_image_0000002821823795.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=53AEC7FCBA451A9E62915707F13B6E25C3AF80B088105665BF4CC13DFE0D56F9)：单击该按钮可以切换日志视图以及自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/4D_Hybn0QX-B_6y9hGuB3g/zh-cn_image_0000002792863898.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5267363DE30CA7380C6C4A93D4967B29DF581A3D285ECA23B00F26993A8B18F)：单击该按钮可以关闭当前日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/JdVmylafStmZh23GF9NFEQ/zh-cn_image_0000002793023830.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=69BF910A8D3955AEBB3A10D25C2B6DC6621D1B79B93920441974E1E56E3E5D07)：单击该按钮可以跳转到HiLog日志相关的在线帮助文档。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入希望过滤的信息，即可过滤显示所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/wnNgAlBSTxayWdSXkpfUbw/zh-cn_image_0000002821823815.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3EE38197F0B0BC62F735C92A06DA7A62255E5F59A2531D4EAD1002F08F42FAE "单击放大")按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/ops7Mck4R62cZ_IRPErg8g/zh-cn_image_0000002821823831.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BE9ABDF824C5F255BF34A5A73A7866C21EB9198FE71F1A7969D3EEE6AA0BBD3 "单击放大")按钮表示是否按照正则表达式匹配过滤，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/B6BZtl1TSYWUnAV0rfomgA/zh-cn_image_0000002793023834.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA985E3D9493B6A7F64FCB81B3B4198E95D570496D3803D4F94361B4FE694A8C)按钮表示关键字是否高亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/cGTMIQdlSt6JVUc2HLu1Mw/zh-cn_image_0000002792863872.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=50111EB36CC1596E124F3D90F35EACC2E7898166FFACE8455472DC23D03F5B48)

从DevEco Studio 6.0.2 Beta1版本开始，支持使用逻辑运算符&拼接多个关键字，精准搜索日志，&字符前后要有空格。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/uo1MIEGPTnqPPZjYbKhm5w/zh-cn_image_0000002792863912.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAB1B711B7CD80C63B8E53819C4F649ED82F22A0BEE7517114D048C3926DC627)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，开发者不需要反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/3vUGUA7GT9qPOwDWhRNbYg/zh-cn_image_0000002792863870.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=70B101CDCF5C10A0EF3C4AAC4B3D6E3BD911B000EF62102B8FAEB3557217CCD0)

* All logs of selected app：按照应用进程过滤日志。
* User logs of selected app：按照应用进程过滤用户输出的日志。

当选择All logs of selected app或User logs of selected app时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。
> 说明
>
> 由于设备启动时，USB调试开关没有开启，部分系统应用没注册上，HiLog进程列表无法显示未注册上的系统应用，如需查看此部分的日志，可以[按关键字过滤](#section1264082914019)查看，或者保持USB调试开关打开的状态，重启设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/km1Fzw4pQcK4X1vKyzExtg/zh-cn_image_0000002792863908.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=702A5B7C24C4D081F02882579660FFC27EA312883165DC1D4930CBE782EF72C4)

进程选择窗口可输入PID或应用名的关键字搜索要过滤的进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/H6LFKKpbTj2Lv5uRKIPD6A/zh-cn_image_0000002793023846.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C8F5DF04ECFE2B872C2A68944A5B6F56E551D440878A0781EB6944ED4453D72)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤某一级别及以上的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/7H8afeWzQtikrF7aQC2CnQ/zh-cn_image_0000002821823803.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A976090521CF9D4EC27492CD1D2C8258EA3D24A0EC30EEC9FD7A7C46D90EBF2)

如选择Warn级别，则过滤展示Warn级别与Warn级别以上的日志信息，即展示Warn、Error、Fatal三个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/jxQwzDhtQF-b470jewZ9Tg/zh-cn_image_0000002821743821.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EF9AA23CC1B4790E9EFE28CBBAE6E013A887CE72122F15C2C7B0851694B6022)

### 按日志标签过滤日志

从26.0.0版本开始，支持根据日志标签过滤日志，可输入多个标签，不同标签之间使用英文逗号分隔。如包含特殊字符，标签需要添加引号。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/WCvE-95FSeOjbsV_ZZ57cg/zh-cn_image_0000002821823783.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C6C71F2CE1799ADF71B004965FCCC9093EA0E6C03E115362618041C2D77C378)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**Config custom filter**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/Vxt9GgDhTDCuEiKHzeYHPA/zh-cn_image_0000002821743813.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=51BE57E2241AF3C5F1360736FFC230BAD0A8DF3C1264B631AD6B6C405FAD28BA)

先前介绍的过滤选项此处均可配置，同时增加了Package name和Set to all projects配置项。

* Set to all projects：此配置当前工程及其他所有工程均可用。
* Package name：按应用包名过滤日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/sFF8x7wpQu6ozXP6wP7tqA/zh-cn_image_0000002821743787.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=B30719A7E4CBD17D389096C34B1747BCF04DCABAF27DBF46D8D80EA89D212C09)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/v7we1JC3TmK5yO9SXLsVsQ/zh-cn_image_0000002821743795.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=021B048411AF7E34BDFFD5BDBA191603C7068F564A119869FD3A8CBE8DAB7C62)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 自定义日志显示格式

开发者可以通过配置自定义格式，限制每条日志只显示用户关注的信息。

点击左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/Rm91b2wfS3uRfHBv7V69zQ/zh-cn_image_0000002792863892.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5BC6C1EC7A3DD1244BAE0030B442537D41E0654D6D5042FB84B2E737520E786)图标，将弹出自定义格式窗口。

* Standard Views：默认显示所有信息。
* Compact Views：默认显示日志级别与日志信息。
* Modify Views：进入"Hilog Format"窗口后，可以按照需要自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/o-bS1VfDQ3GXYNTQuQapMQ/zh-cn_image_0000002793023856.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA20C5DF81977B2A3F04659E7AD8739C3AB3171B92CB955094318B96A47BAB83)

在"Hilog Format"中自定义日志格式：

* Use as default view for new windows：新建的HiLog窗口以Standard模式显示还是以Compact模式显示，新建后开发者可再自行切换其显示模式。
* Show timestamp：是否显示日期时间 。 Format：Datetime/Time 显示日期时间/只显示时间。

* Show process id：是否显示PID-TID 。 Include thread id：是否显示TID。

* Show domain/processname/tags：可以勾选以下三个选项决定是否显示domain、processname、tag。 Show domains：是否显示domain。

  Show processnames：是否显示processname。

  Show tags：是否显示tag。

  Total column width：domain/processname/tags列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示以上勾选内容的完整信息。
* Show package names：是否显示应用包名。 Package column width：包名列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示完整信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/yk1rbIFdTJaXn4AX8LQAFw/zh-cn_image_0000002792863902.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=50BB3F4E107D1DB160F1531FAD120B8C28E946BD862D93580573772B0B855545)

## 超长日志自动换行

当日志的消息过长时，日志窗口可能不能完整显示日志消息，需要拖动滚动条查看信息。此时开发者可以点击**Soft-Wrap** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/ZRcQpagjRPyyDxRxHw-7cA/zh-cn_image_0000002821823781.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=86DAD7A6BCBE73DC8BF4407BE2EEC2C3DBBD1F75DC7F007C8BA7E1A6CD055CB9)控制日志消息自动换行。

**图1**未开启自动换行   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/W5yL7Tk0Tc2CIxYz9Elqxw/zh-cn_image_0000002792863920.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD2B37D6D02D9762A70164499EAAF2383A2F294F33C17AEDE426A4CA26B9B60D)

**图2**开启自动换行   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/t01M8FnfQnWiOQXkzUzOEw/zh-cn_image_0000002821823787.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=0220DA28AC947CC4583D85C750472C0FBB342CFF7750F730C7961B344A9CDC85)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击**Scroll to End** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/c1OqJbBEQwybUs7t6Lvgow/zh-cn_image_0000002821823809.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E8CB5FEAB987F3258009EF7E475053E4E448A18ECA9CF33D13B7E0E38BF28FC)使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/fcm7rV64SqyiG0sKPFFIVw/zh-cn_image_0000002792863888.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FA6CADB770FE9028B8CC82CA9D6D05789F3BE6E09068A0459B82F2D50D187D5)

## 导出日志信息

用户可将经上述步骤过滤后的关键日志信息保存到本地，以便进一步分析。

点击**Export HiLog** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/aqPLC49jR-mQxTQEzW_CEw/zh-cn_image_0000002793023838.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B494397120AD947FB9F1AA46E57C1B08348461CE371CAF7DFC78D8A2A2396E8)，在弹出的Export HiLog To窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/k6DzJ-7KQKWqxsvPah23sw/zh-cn_image_0000002821743785.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=D524E3FAD5FFF715D10E568D94647D5655694B651D866A7C19AB20A492C91717)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. Log组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击**Clear All** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/7EO_2kTIQIi2smPihzmPyQ/zh-cn_image_0000002821743781.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDACEEE7BD82368ECFB348EA59142E7B3202AE0F9E496202D0AA0AAEEC02C843)，将同时清除设备日志缓存和HiLog窗口日志缓存，以及当前已经打印的日志。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/qLJT_aTaR4K-Ek6Gt5Pwmg/zh-cn_image_0000002793023842.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=643B35C2AE5605F5CFC161C9AE20307DB580990EAF1CC24E578208F2226FC1EA)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

点击**Settings > Buffer**，进入缓存设置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/Dwj9S0gnR0q7ZP9hVdOxog/zh-cn_image_0000002793023868.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=058A3281D47961B406FF3AD2B8BC0A7FFDBB0DDE1A911119AE394AD9078A897C)

默认缓存大小为4096K，变更缓存大小需重启HiLog窗口后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/YMDBdRaeTPS3yjMu3DXuLA/zh-cn_image_0000002793023852.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=31836D13096DDC8E41296862DC6DDABE98CFD08E5EB358644907CA417A9D3FB5)

重启HiLog窗口操作：先点击下方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/aekqxNLXTLeVE7T2YQiNSw/zh-cn_image_0000002821743797.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=1754EDD7E0A2D32399C14DA36FD97FBD571F2956B5F6AF16319174F0758E474A)按钮，再点击上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/3O6cMTwuRe-iSxt_DwJpVA/zh-cn_image_0000002793023832.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=C49BAF37FA6E8291819DF7918DAF83CEDFFB84007323DAA97AE590291F9ADFED)按钮中的Online Log即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/0FHpi13wQ920ckm1dT6PIQ/zh-cn_image_0000002821743773.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD9418BAFCE64D703888C711704617ABD07E2C634164FFCE6EDDC528696AF91C)

当日志量超出缓存时，顶部的旧日志不断被清除，因而顶部日志信息处于不停滚动的状态。此时若想查看此处的日志信息，可在日志滚动时，点击右键，勾选**Pause Output**暂停窗口打印，查看完后再取消勾选，重新开始打印日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/lZ0Q46udT6ygKwr8dTl0uQ/zh-cn_image_0000002792863914.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F4DDE42CCF5B94128F232E844610224EF08C971BC61C42436D5D3872DF48D77)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存，默认为256K。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/Ud55RDFfRTOSNt9xljofMw/zh-cn_image_0000002821743811.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AF661FEE79CBE54561597CC5A6560EC85D5C636B44A1519BC3553742161EF59 "单击放大")

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/5-gM--TgSMOdpe6cAxNdpQ/zh-cn_image_0000002793023878.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3E90FDBB013ADBA6DEBB5DED29578EB5F26B09C97725CD37DB539CBD795D7D4 "单击放大")

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/ilup-zFoQYiazWXyZvYqTA/zh-cn_image_0000002821743799.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C833B1375703D3A67D5465F09230474A286DF07A7DE8932498BC16E329FA957 "单击放大")

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

## 查看/导出设备离线日志

DevEco Studio提供查看设备离线日志的功能，支持查看设备中/data/log/hilog路径中的日志，离线日志窗口中展示的是经过解析和DevEco Studio格式化之后的日志。

点击HiLog窗口左上角New，随后点击Offline Log即可打开离线日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/rZx94cwvRkaLtOwFhRfDQg/zh-cn_image_0000002793023862.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=608742ED947B9D14B5E3FC7BA8A9F2A91CBA7BE780BECFAC17B11AD668D132A5)

离线日志窗口左边工具栏中的按钮、日志级别下拉框和搜索框和在线日志的功能一致，设备下拉框仅支持选择真机和模拟器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/ynbvPTCDTQ6_suITvwd1BQ/zh-cn_image_0000002821743801.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB6CE00B4699A2F734F3D26782CDF6B407B8150EF172BE258D3DBC66AD301CF5)

离线日志支持通过时间筛选设备上的日志文件，默认时间范围为打开窗口时的前三十分钟，除显示格式外，也支持通过键入yyyyMMddHHmm后回车进行时间输入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/B1qvPVSEQhesmiVc_YiFHg/zh-cn_image_0000002821823785.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C9B61775368C917411DA72CFB4E1EA082934E4F24A9D5019C752C30E41FF76F)

在输入时间之后，日志文件下拉框会进行刷新，点击文件会从设备端下载并自动解析后输出到离线日志窗口。

由于最新的日志文件内容还在更新中，在达到设定的大小前，内容会不断增多。如果重新打开离线日志窗口或者修改时间，日志文件列表都会刷新，会从设备端重新下载最新的日志文件，解析的内容会更多。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/XRwGnlU4Qt6osmS7obWjYQ/zh-cn_image_0000002821743793.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AC3B60A25F6EA238E2855422790CEE9585B7C69B9070E24BF64860A922EFF8C)离线日志窗口能输出的文本量可参考[设置HiLog窗口缓存](#section106741332995)进行设置，设置较小可能无法显示选择文件的所有日志，推荐设置6M(6144K)。

通过设置窗口的缓存大小可能无法展示完整的日志，可点击左侧工具栏的保存按钮导出离线日志，支持导出解析后未经DevEco Studio格式化的原始日志文件，导出的文件可以看到完整日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/_2pqnCphRLu1P5zWrlXkfQ/zh-cn_image_0000002793023840.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=B624E4C10CE1E45049FFCBAEF78088FC679F298EF063855E42778D782C79972F)

## 终止应用

从DevEco Studio 6.0.0 Beta5版本开始，在日志窗口点击**右键 > Force Stop App**，可以终止该日志所属进程的应用，不支持系统应用和release签名的应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/Kd5nTAEeRQuBH0tmdtZARw/zh-cn_image_0000002821823825.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=1212AF01DE5FDBF12D8867B107D2D6259B74710E93CCC800C8A48DEDFD973A3E)

