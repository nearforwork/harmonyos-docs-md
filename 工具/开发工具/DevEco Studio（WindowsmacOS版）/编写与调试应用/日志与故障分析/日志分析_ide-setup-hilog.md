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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/DNy5ga2-QQ2zX1wtZImAEw/zh-cn_image_0000002838591899.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A7766FC22C29BE0A8D19115C87678B1F054A9A27E951FCC126760013A28CAB8)：单击该按钮可以向上翻页，日志窗口取消自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/2ZlRY8_NQjGJ_akf9lVWVg/zh-cn_image_0000002810592000.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF3A14E65952A91E11ADB785B4E9823A5659B827844ED14E7E70A214B6B0A247)：单击该按钮可以向下翻页，日志窗口取消自动滚动。如果翻页已到底部，日志窗口自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/uHryldFiTYKSojMbkRJQIA/zh-cn_image_0000002838711913.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D82D27F6B8DBBA91EDC43FB84CBA16AA9694A2238B5AEB3134E2CD01BC56BCD)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/iQ4mKuzUQNyZ1vy4-fegsw/zh-cn_image_0000002810431970.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=872C971FCE2D532529B1D20FF1E5367386E7DED147FFC50D63A2E0667AD42964)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/ayNolw0kRi2IjUwe1m6kig/zh-cn_image_0000002810591970.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A2EE3C25DCEAB4D3879FB9F351F3F9973E6075200722362B921EC5D5B3DB4C2)：单击该按钮可以重新开启日志接收，会重新加载设备缓存日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/dWwFxMCSR4i3B0KjR39ThQ/zh-cn_image_0000002838711919.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=D46A546E9032446AA425760B33D8BABAC912A335AD1D7D5C4A5C6EE1737C1FA1)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/mZc_HKZmSY6K69rctGlEFA/zh-cn_image_0000002838711949.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA412667D6F4D5C72ED92E739764A39B45D568A9AEBFE6AAB1F7939BF90C1D0A)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/fjdOgtbCRficQwq3srgOqQ/zh-cn_image_0000002838591891.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D75F7A289C1F01996A1619DD46FA5BAAE27A20E7AB6771A468AF75CA5738751)：单击该按钮可以对当前选择的设备进行录屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/Ovx_jCsRQXWxM0zN7LP4hQ/zh-cn_image_0000002810591984.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2866F1EBFC948FEE08F55A0CF9557877F29C942D14AD115306B83DD6ED1AAEA)：单击该按钮可以保存日志缓存到指定文件（在线日志）或保存离线日志文件（离线日志）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/aEMaNN1qQZqYAnfwAjWLqA/zh-cn_image_0000002838591911.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE73C0EC90BA73E7A891DBD80A4D6584DBBD87497A43453D55D9FE7C43118C6A)：单击该按钮可以自动选择和切换已连接的设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/hbf3BJFhTVytbHyqQPCdxQ/zh-cn_image_0000002838711939.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4CA3D2ED75AFD573136951223B3664254F3C95D44E971BF3108CFCE58B9FD45)：单击该按钮可以切换日志视图以及自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/-_106nFKQTG4EO8AMZFBgw/zh-cn_image_0000002838591913.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=707D14BCE71DC7DA2C6D0270F7E3B9D2C6D57AE1CDAE930BF68997F6DE096BA1)：单击该按钮可以关闭当前日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/NDmlM4y4SFuj7nlzzZyskg/zh-cn_image_0000002810431988.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=91BB4D649BE9E50EE9EC4A088B64A9D49043F6E720AD157BFBB99BA3A43D5BA7)：单击该按钮可以跳转到HiLog日志相关的在线帮助文档。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入希望过滤的信息，即可过滤显示所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/ItneHK7rTSaU2nyQ57GzqQ/zh-cn_image_0000002810592018.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0FF12D6AC3D1E931070BEC0524C930EAE0AF9FD5236CBB11D56C8FE056661AB "单击放大")按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/D-pTcpoFRAu2kWrWCIEUNA/zh-cn_image_0000002810592006.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC02BE3D3685217B86D7A19CCCB2043F97EFD3C73140FA291C46E0D2CECEE7DA "单击放大")按钮表示是否按照正则表达式匹配过滤，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/PU_3dhb5Tv6C1pUUP9PtSA/zh-cn_image_0000002810591978.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A75050BE48CE01B16E0AA64FED198D4B745C7977C0295BF51800510CD8AE5AC)按钮表示关键字是否高亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/N2odAhBZTR-ZWoTppp6viQ/zh-cn_image_0000002810432014.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=69430FBD131EFBBF27741DDF4320BA1B07C7E33AEBAF79FA7C19A809B34894BB)

从DevEco Studio 6.0.2 Beta1版本开始，支持使用逻辑运算符&拼接多个关键字，精准搜索日志，&字符前后要有空格。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/nwIm97GDSbSUpxCkPIfo6w/zh-cn_image_0000002810592016.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=3219FDB123BABC1DE5CADE54988C5C7C87DF5EEFA17C80BC237F5FD3424CE78A)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，开发者不需要反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/_H2uXD2wS-SI4wVDlwpCpQ/zh-cn_image_0000002810432016.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E4F24ECB2E4A3E61862CA6866DE87AAFEE1162159A9F49B80B68EB890B38769)

* All logs of selected app：按照应用进程过滤日志。
* User logs of selected app：按照应用进程过滤用户输出的日志。

当选择All logs of selected app或User logs of selected app时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。
> 说明
>
> 由于设备启动时，USB调试开关没有开启，部分系统应用没注册上，HiLog进程列表无法显示未注册上的系统应用，如需查看此部分的日志，可以[按关键字过滤](#section1264082914019)查看，或者保持USB调试开关打开的状态，重启设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/DlJix7JcT2yfF6zNDWvrpg/zh-cn_image_0000002810592020.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=000BD28A0B624BADE9A740992CF4AE2B7D54F976DD4A426515C7C9D19131794B)

进程选择窗口可输入PID或应用名的关键字搜索要过滤的进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/Pe0K_NhgQ-iO4yl_Q0y_Kw/zh-cn_image_0000002810432024.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=A681DBAFA87E26523F7F4A9544E995F5C0EDA9A3EECFC9AA3FAE52FAAD105B93)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤某一级别及以上的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/SsdIvC_wQvq2f9cCee-43g/zh-cn_image_0000002810591972.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4705DCF25F703E2F3D820DD8064F41EB744B1EA47D3F3C78C05A675101F480C)

如选择Warn级别，则过滤展示Warn级别与Warn级别以上的日志信息，即展示Warn、Error、Fatal三个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/rCmq9wI4Tc-HaHIAFHzyaw/zh-cn_image_0000002810431994.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=D713FB70AB227C9CE6D2EF91A7720589BB96D7A32F8760F64F9FFF5F86AEF9BC)

### 按日志标签过滤日志

从26.0.0版本开始，支持根据日志标签过滤日志，可输入多个标签，不同标签之间使用英文逗号分隔。如包含特殊字符，标签需要添加引号。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/dGDUIe0QS2e-0pBeJ9mZRw/zh-cn_image_0000002838591929.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DE6FB2315233F06E498EFF846182907E1EFCDC1097203817660FD1CB7889A00)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**Config custom filter**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/3VvVxSt9RtCS7IthdPI85Q/zh-cn_image_0000002810432000.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F6F921DF10A22F89C82BDDA1DDA3CADBB4C30A9AF70F8CDE4BD7BFDD9BECF58)

先前介绍的过滤选项此处均可配置，同时增加了Package name和Set to all projects配置项。

* Set to all projects：此配置当前工程及其他所有工程均可用。
* Package name：按应用包名过滤日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/viD7pCr7Q6CmhR1KHVkBfg/zh-cn_image_0000002838591909.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=B81461401945A7FAEF6C58375071AC7D128812D49611399303CE2CBEB9916DF1)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/6M6nVGF5TbaNupL951MWDA/zh-cn_image_0000002838711933.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B98A63DF86D47E9F0D50088DE77D3FA706E9F0B3A60869A05B94203A5319F51)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 自定义日志显示格式

开发者可以通过配置自定义格式，限制每条日志只显示用户关注的信息。

点击左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/mYIin_8aTYWzK62n6t7YIg/zh-cn_image_0000002810431996.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F52BF90F47C9BC416E8EB0506277F08C5CAAFC3C8172864D8F32AC121445C8BF)图标，将弹出自定义格式窗口。

* Standard Views：默认显示所有信息。
* Compact Views：默认显示日志级别与日志信息。
* Modify Views：进入"Hilog Format"窗口后，可以按照需要自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/p839AFVIQNyKyhrr5tEwxw/zh-cn_image_0000002838591927.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=479D17327957367068580F39F817A9761C5696A2E9C74265EF5E86BB254C392C)

在"Hilog Format"中自定义日志格式：

* Use as default view for new windows：新建的HiLog窗口以Standard模式显示还是以Compact模式显示，新建后开发者可再自行切换其显示模式。
* Show timestamp：是否显示日期时间 。 Format：Datetime/Time 显示日期时间/只显示时间。

* Show process id：是否显示PID-TID 。 Include thread id：是否显示TID。

* Show domain/processname/tags：可以勾选以下三个选项决定是否显示domain、processname、tag。 Show domains：是否显示domain。

  Show processnames：是否显示processname。

  Show tags：是否显示tag。

  Total column width：domain/processname/tags列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示以上勾选内容的完整信息。
* Show package names：是否显示应用包名。 Package column width：包名列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示完整信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/B5lWf2qcSyqT9FALWlGjYw/zh-cn_image_0000002838711901.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ECFB29372C65235CE676C7C62BD0FE08969DB8C1991A8ADB9B9EC7AB12C10C2)

## 超长日志自动换行

当日志的消息过长时，日志窗口可能不能完整显示日志消息，需要拖动滚动条查看信息。此时开发者可以点击**Soft-Wrap** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/pCuiK_rzRN27-o-FOVu8tQ/zh-cn_image_0000002838591931.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=53274D0DE31743E73AB2F67D80965F5D44E8B59B5CFFD8968C16067BE246CEF8)控制日志消息自动换行。

**图1**未开启自动换行   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/OmPZMpaeQjyllaOycNsaMQ/zh-cn_image_0000002838711941.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D2925D6A8FD4100B21E9B0CB10830F006B961FE5B98E90518BABF89054CDE89)

**图2**开启自动换行   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/yoaVFA1UTC61VXH_2dwukA/zh-cn_image_0000002838711947.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3F59E93F4E4D9C5177F374D789F3407D8EC787272ACE4652E1DF3C45B853387)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击**Scroll to End** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/iYRHTXP1R-OeLfIozqOWMA/zh-cn_image_0000002810431976.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=029F0AFCBA33909CCE4B1D00A15FD7B21D911A7D3865650A4AFECA4F8376A6FC)使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/y7cAEvQ3T8SU70w-i7KUow/zh-cn_image_0000002810592008.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=47578C234AD13CF19BB345233417075B5A0AB6D5539DAD21AC4157582D062CD1)

## 导出日志信息

用户可将经上述步骤过滤后的关键日志信息保存到本地，以便进一步分析。

点击**Export HiLog** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/tKPcI0JHQyWkSSuZR21g3w/zh-cn_image_0000002810591976.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F095A62295151EC053B0E2A8C2E0F323EE32189E10ED56A4000F23450A54948)，在弹出的Export HiLog To窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/YUqxufpiSVOGXOVxj5kBcQ/zh-cn_image_0000002810431998.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C8BE8DD87897F0D8F1BEC9B6985E4D536DDADD99F80ABF9C2525F5BE966A5C0)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. Log组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击**Clear All** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/yb_6hNk8QQ2bIoruZpguPQ/zh-cn_image_0000002838591905.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0494CCFA886025EBCA9105364067B67DBCDA404D6433080152412114C7B29A14)，将同时清除设备日志缓存和HiLog窗口日志缓存，以及当前已经打印的日志。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/H403oxqARvmrwXmyQcd6PA/zh-cn_image_0000002810431966.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9126C1D546F10E091EC286422958AE82CF35E9E5BC585900186EEBD57527169)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

点击**Settings > Buffer**，进入缓存设置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/Z51fh4O9T7G1G9MdZzJDDg/zh-cn_image_0000002838711931.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FB99ADBA8055B9B04B0673D102D6FAEBE66C219DC660F2C732C954F38C6610F)

默认缓存大小为4096K，变更缓存大小需重启HiLog窗口后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/DRv6W0hYQ4ejqup_UPRWkw/zh-cn_image_0000002838711943.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF7EE1B13EC81B309043A0C9057A6E0E7E87E422FF052EFD416ED0A7DE4E5E04)

重启HiLog窗口操作：先点击下方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/e5OsWzcyTfmAl6i9PeHe1A/zh-cn_image_0000002838591921.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ABA286744FC9AEE66F03AFE07254C9FEFE94626090D0C410D3E3C95F42C9752)按钮，再点击上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/5LvghJamSGmBGQQ8aQJSwQ/zh-cn_image_0000002810591990.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA5BE9C3BC6BB977AAEDBFB088419335E0F7601E789CF4224B506C52E3764682)按钮中的Online Log即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/jnouXxBmSv-22yMdozmByA/zh-cn_image_0000002838711897.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B4A6441C0C3CE9E6B4F300ECDF3597122A179AE77AF42DF816CBA8B0F3C481E)

当日志量超出缓存时，顶部的旧日志不断被清除，因而顶部日志信息处于不停滚动的状态。此时若想查看此处的日志信息，可在日志滚动时，点击右键，勾选**Pause Output**暂停窗口打印，查看完后再取消勾选，重新开始打印日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/1LGMAdBVQ9Oljo0whTswug/zh-cn_image_0000002810432018.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A9EF161437564F8AFE3C05B9D3963919B325AE4FD2EDC91720A2F6C7E9B30F7)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存，默认为256K。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/BCkUpVdlT5-ppUyGJOhpFA/zh-cn_image_0000002838591915.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=780E37C7AE5565FED00B5BE484A42D35CCD06544311373F16222790BD89D5CAC "单击放大")

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/vukwBeduRJyHz2HBoNl87A/zh-cn_image_0000002838711911.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=C846725ED54B27AD1CF734B445A69DEB41870FA52D2EA6E6100C09B5C2EBB24E "单击放大")

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/_8jMTP4TQPS3QReyKvAseg/zh-cn_image_0000002810432006.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0757F10A0296D4D01A7F193ACE7A987E8B6B7B95B17CC29BFEA1B28206A7B53F "单击放大")

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

## 查看/导出设备离线日志

DevEco Studio提供查看设备离线日志的功能，支持查看设备中/data/log/hilog路径中的日志，离线日志窗口中展示的是经过解析和DevEco Studio格式化之后的日志。

点击HiLog窗口左上角New，随后点击Offline Log即可打开离线日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/-mfWN9nnQH2FjgxUVcmE1A/zh-cn_image_0000002810432008.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=219BD8D1BC81337A4CDBBE63F0B2CB529EA594CBA0CFA88E3FA3118F992D4FF2)

离线日志窗口左边工具栏中的按钮、日志级别下拉框和搜索框和在线日志的功能一致，设备下拉框仅支持选择真机和模拟器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/56hvwdJLStGUt_-UVW7g3g/zh-cn_image_0000002810431980.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=67EBF0CB628F61362AFD40D33DBF3A058E6B524577DF22CBE91014F54A0E2DC2)

离线日志支持通过时间筛选设备上的日志文件，默认时间范围为打开窗口时的前三十分钟，除显示格式外，也支持通过键入yyyyMMddHHmm后回车进行时间输入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/7b9jwHS-SJ2k8NySUGerjw/zh-cn_image_0000002838591933.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=531345DB56D4509B53769E33B4A36BC317A82166AB7AFD3054A900C7DC597DC1)

在输入时间之后，日志文件下拉框会进行刷新，点击文件会从设备端下载并自动解析后输出到离线日志窗口。

由于最新的日志文件内容还在更新中，在达到设定的大小前，内容会不断增多。如果重新打开离线日志窗口或者修改时间，日志文件列表都会刷新，会从设备端重新下载最新的日志文件，解析的内容会更多。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/gLsxPoTzS5C5RvZZ0P53Sg/zh-cn_image_0000002838591919.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF6069D3DCAF61A50DEB19206514CE274FAEB71E9C5D5D2F6AEA97CF4D1C74F6)离线日志窗口能输出的文本量可参考[设置HiLog窗口缓存](#section106741332995)进行设置，设置较小可能无法显示选择文件的所有日志，推荐设置6M(6144K)。

通过设置窗口的缓存大小可能无法展示完整的日志，可点击左侧工具栏的保存按钮导出离线日志，支持导出解析后未经DevEco Studio格式化的原始日志文件，导出的文件可以看到完整日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/7wmWsyQmR0KtRarSQxcq5Q/zh-cn_image_0000002838591883.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8E790C39823A6371A3648AC23DB0002013311332AB8964597F4774596ADCD8D)

## 终止应用

从DevEco Studio 6.0.0 Beta5版本开始，在日志窗口点击**右键 > Force Stop App**，可以终止该日志所属进程的应用，不支持系统应用和release签名的应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/u9pgxR_mTzeVUqguz3yZDg/zh-cn_image_0000002810592010.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=32A951E3AB4F496DA1CA949B36E824CF74E5B026498A3EA869A7D192B9CB3B27)

