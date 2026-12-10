# 系统数据

## FPS数据

FPS（Frames Per Second）即每秒能显示的画面数量，用以衡量游戏画面的流畅度，帧率越高，流畅度越高。

### 总览

在"测试总览"栏查看FPS总览数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/OD7slqExQT6IXI43BV44Sg/zh-cn_image_0000002348453868.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFD16A10EFA1A9EF28CCD77ED8CEE33D1D991770F5FBE66AECD067591C7582E7)

|数据指标|单位|含义|说明|
|:----------------|:--|:---------------------------------------|:-----------|
|屏幕刷新率|Hz|游戏画面在测试过程中采集的刷新次数范围。|-|
|平均帧率|FPS|游戏画面在采集过程中平均每秒显示的帧数。|建议尽量达到屏幕刷新率。|
|最差丢帧|FPS|最差丢帧=满帧-最低帧率。|数值越低越好。|
|AI调度生效时长|s|采集过程中AI调度的生效时长。|-|
|卡顿次数（小卡顿/中卡顿/大卡顿）|次/h|平均每小时内出现的卡顿次数。（卡顿次数=小卡顿数+2*中卡顿数+3*大卡顿数。）|数值越低越好。|
|BigJank|次|平均每10分钟出现严重卡顿的次数。|数值越低越好。|
|Jank|次|平均每10分钟出现卡顿的次数。|数值越低越好。|
|抖动率|-|一段时间内帧率的变化程度。|数值越低越好。|
|帧率方差|-|一段时间内帧率的方差。|数值越低越好。|
|帧率标准差|-|一段时间内帧率的标准差。|数值越低越好。|
|平均单帧耗时|ms|一段时间内的单帧平均耗时。|数值越低越好。|
|单帧超100ms占比|-|帧耗时大于等于100ms的占比。|数值越低越好。|
|帧间隔超100ms次数|次|平均每小时内连续两帧之间超过100ms的次数。|数值越低越好。|
|单帧耗时方差|-|一段时间内的帧耗时方差。|数值越低越好。|
|单帧耗时标准差|-|一段时间内的帧耗时标准差。|数值越低越好。|

### 详情

在"测试详情"栏查看FPS详细数据。

* FPS ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/l3XRvH4oSJS5n-2SAF2rvQ/zh-cn_image_0000002382054577.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=C83A5919AA1004154212EFD67E532CCC6C4F677400D7850F39E7BAC4E2373B12)

  * 观察fps数据指标的整体情况。若数据普遍偏低，您需要优化游戏的整体性能。若出现较大波动、或某一点波动较大，您需要复现、分析、解决问题。
  * 观察jank/big_jank的整体情况。若数据普遍偏高，您需要优化游戏的整体性能。
* Frame Time ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/iO5XsD61T021uDbiTTtziQ/zh-cn_image_0000002348453860.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8A7928DD08E95CF5E5FF53CEDD77EE68A3E987AB819D276D4BCF1C5011AE0B9)

  Frame Time指帧时间，平均帧时间越短，流畅度越高。观察Frame Time的整体数据，您需在花费帧时间较长的游戏场景处优化代码，或调整游戏画面质量。

## CPU数据

衡量游戏占用CPU资源的情况。程序占用过多的CPU资源会出现芯片发烫的现象，手机因此会强制控温降频，这会导致操作游戏画面十分卡顿。

### 总览

在"测试总览"栏查看CPU总览数据。

* CPU信息 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/WZDS2q83RpCua5C7fkiRQw/zh-cn_image_0000002348453832.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6265610857C7B1A9B9CF0408F525500AD9B151AFDD89C2EFAF60C06582E3B0D)

  |数据指标|单位|含义|
  |:----------|:--|:----------------------|
  |Cluster频率范围|MHz|各CPU能达到的实际频率范围。|
  |Cluster平均频率|MHz|各CPU实际工作频率的平均值。|
  |Cluster使用率|-|各Cluster内所有CPU核使用率的平均值。|

* CPU使用率 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/R44IpZumRR-7Xh7G8vX0Qw/zh-cn_image_0000002382174245.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AF23E2482551B917A51DD59A3A9A524EC783A0A72FD11B5AD8F2188867B774B)

  |数据指标|单位|含义|说明|
  |:------------|:-|:-------------------|:------|
  |平均App CPU使用率|-|CPU执行应用程序时所占用的平均时间。|数值越低越好。|
  |平均整机CPU归一化使用率|-|CPU的使用率进行归一化处理后的平均值。|数值越低越好。|

  图表中的CL0表示Cluster0，以此类推。
  * 观察各CPU平均使用率，若存在平均使用率超过70%的CPU，建议有针对性地优化该CPU的调用程序。
  * CPU平均归一化使用率数值越低功耗越低，CPU综合负载越低。
  * CPU高负载占比是指CPU使用率超过70%的时间占比。观察各CPU的高负载占比，若存在高负载占比较大的CPU，建议有针对性地优化该CPU的调用程序。

### 详情

在"测试详情"栏查看CPU详细数据。

* CPU频率 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/SjN8vbu-R6afB276YEm9DA/zh-cn_image_0000002382174249.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=7295C367E5EF30EDA3E3EE492FF10AA8F25C7945FD0FC1B766C306A3F4C84E97)

  CPU频率表示CPU运行时的繁忙程度，频率越高越繁忙，需观察各CPU频率的波动情况。若出现长时间频率波动较大的现象，建议按照时间点去复现问题，再排查各CPU问题。
* CPU使用率 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/zdfPWgpyRM6TWc9RkgmC5w/zh-cn_image_0000002382174265.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=10CC9DB384BF410933F88B2D8F899AD17EA2324C50A68F3B154D4781CBA9A5FB)

  观察当前被测试应用的CPU使用率，以及手机设备中所有程序在各CPU的工作负载情况。若有使用率长时间超过70%的CPU，建议优化该CPU的调用程序。
* CPU归一化使用率 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/_6adrEjJRBiaZM2kAfm1vw/zh-cn_image_0000002382054553.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=B84D273DDF271F415686703FD9CC13F0F9935D97AD63D985C985398DB60C7BCF)

  CPU归一化处理是为了获取不同CPU的核心使用率。按照如下计算公式归一化处理即可获取单核/整个CPU的核心使用率，以便对比和分析CPU的核心使用率：
  * 单核CPU归一化使用率= ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/m8F8pfcnTi-0rlTNKPR4gQ/zh-cn_formulaimage_0000002348294076.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2FCDD56707871CA78F474EF04AB403AB4D6C724193A169E5E8A0FDDA6E48AA1)（i表示CPU核数）
  * CPU整体归一化使用率= ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/tjd3a35QTEW_74KbDQ6T8g/zh-cn_formulaimage_0000002382054557.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8F2A07FDCDC97054515F4A15B6CC76E2AD6FDD2A828E19858CDCCE2E9DC9343)（n表示CPU总核数，i表示CPU某核）

  若CPU的核心使用率长时间超过70%，建议优化该CPU的调用程序。

## GPU数据

衡量游戏占用GPU资源的情况。程序占用过多的GPU会出现芯片发烫的现象，此时手机会强制控温降频，这会导致操作游戏画面十分卡顿。

### 总览

在"测试总览"栏查看GPU总览数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/qsFzjwz7Svy05D4IQAH5jA/zh-cn_image_0000002348294092.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D900B3E39C893D1486DD45C93FB5593EDB1B682212AF663727190367C875430)

|数据指标|单位|含义|说明|
|:----|:--|:------------------------|:-------------------|
|频率范围|MHz|GPU能达到的实际频率范围。|-|
|平均频率|MHz|GPU实际工作频率的平均值。|-|
|平均使用率|-|采集过程中GPU的平均使用率。|建议GPU的使用率不要长时间超过70%。|
|最高频占比|-|采集过程中频率达到GPU可达到的最高频的时间占比。|占比越低越好。|

### 详情

在"测试详情"栏查看GPU详细数据。

* GPU频率&使用率 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/bkp-AjeRTzOR-C8D8pGiKQ/zh-cn_image_0000002382054545.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=809DAADE36D9E563F6AD04C2A371F4990E9F8A2AE9994235733970ADB419FD8A)

  * 观察GPU频率波动。若存在长时间接近最大频率的现象，建议复现、分析、优化该区间的游戏问题。
  * 观察GPU的使用率。若存在使用率超过70%的时间段，建议调整该区间内的GPU使用情况。

## 内存数据

衡量游戏的内存占比情况。建议分别测试程序空闲时、操作时间较短时、操作时间较长时的内存开销。

### 总览

在"测试总览"栏查看内存总览数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/P5iRS83cT6-MA8vt8HDtbw/zh-cn_image_0000002348453864.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE8819BA490C198CE86B2F04B5480D172CD38136DDA35D7C48124E3F1EBC13B7)

|数据指标|单位|说明|
|:------|:--|:---------------|
|平均DDR频率|MHz|采集过程中内存工作频率的平均值。|
|平均内存|MB|采集过程中使用的平均内存空间。|
|峰值内存|MB|采集过程中使用的最大的内存空间。|

### 详情

在"测试详情"栏查看内存详细数据。

* DDR频率 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/MjUHVBC0TZ6g_yVTkNoZrA/zh-cn_image_0000002348294080.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FA44BA868672CCE24F1E969C591BDDBA1E399392A6D37ED13EEAD3E7BC0DA90)

  观察内存的频率波动。若出现长时间高频率的工作，认为程序的内存消耗存在隐患，应优化内存的调用情况。
* 内存使用 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/TGPlt1egSXqD6roYHPKSzg/zh-cn_image_0000002382054549.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=47A49CCE7D1A9A91D45324AD673A821D144D33F220490A5EC7FF7D1CDA358558)

  > 说明
  > * HarmonyOS 5.0及以上游戏不支持采集**JavaHeap**数据项。
  > * 图表中的Memory是指游戏的PSS内存。
  * 游戏体量应与内存开销成正比。先了解同类型程序的内存开销情况，若当前偏离正常使用范围，需重新审视程序。
  * 观察内存数据波动。允许刚进入游戏时，出现大幅度上升，但若内存使用总量长时间只升不降，可能出现内存泄露的问题，您需要检查内存的申请、释放情况。

## 温度数据

监测游戏运行过程中的设备温度，异常的温度不仅带来不好的用户体验，还会存在其它安全隐患。若整机温度持续发烫超过**42℃**（不同设备可能略有差异），设备会强制进行控温降频。

### 总览

在"测试总览"栏查看温度总览数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/4wiM-N09TlaemlGOFN-05Q/zh-cn_image_0000002348294088.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=23913A2DF154FF851B9A01B679CAD7A44205AC484009D9A3CF600588612FF880)

|数据指标|单位|含义|说明|
|:------|:-|:--------------|:-------|
|整机温度范围|℃|采集过程中设备温度的波动情况。|建议低于42℃。|
|平均整机温度|℃|采集过程中设备温度的平均值。|越低越好。|
|平均CPU温度|℃|采集过程中CPU温度的平均值。|越低越好。|
|平均GPU温度|℃|采集过程中GPU温度的平均值。|越低越好。|
|平均NPU温度|℃|采集过程中NPU温度的平均值。|越低越好。|
|平均电池温度|℃|采集过程中电池温度的平均值。|越低越好。|
|高温占比|-|设备超过42℃的时间占比。|占比越低越好。|

### 详情

在"测试详情"栏查看温度详细数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/vseI2qreQ0GtHudanLUO5g/zh-cn_image_0000002348453852.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EC7004EAD9274DE605EC44F5D356D02E1E12F795C34FE4D6F7E47083F43F538)

* 观察整机温度。若整机温度长时间超过42℃，需复现之前采集过程中的游戏操作，分析并解决问题。
* 观察其它部件温度，若长时间处在高温下，需结合同时间段内CPU、GPU的频率、使用率共同定位问题。

## 功耗数据

监测游戏运行中的功耗。

### 总览

在"测试总览"栏查看功耗总览数据。

* 功耗数据

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/UArWFxZxRw-mWVFZgpfdHg/zh-cn_image_0000002382174253.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=766C8BD0CE552D03C2CD3F85382638F155ACC1D0F4C53689D38416476E26CBA5)

  |数据指标|单位|含义|说明|
  |:----|:-|:------------------------|:---------------|
  |功耗范围|mW|实际功耗的范围|电量消耗越低越好|
  |平均功耗|mW|实际功耗的平均值|-|
  |单帧功耗|mW|单帧的实际功耗，公式：平均功耗/平均帧率=单帧功耗|-|
  |平均电压|V|实时电压平均值。|越稳定越好。|
  |平均电流|mA|实时电流平均值。|越小越好。|
  |归一化电流|mA|3.8V电压下电流的使用情况。|-|
  |电量使用|-|手机消耗的电量|负值表示电量提升（例如正在充电）|

* 功耗拆解-拟合 监测整机功耗状况，同时展示器件耗电排名，耗电占比前30的应用。若出现较耗电的器件，建议优化对应的进程。除当前测试游戏外，若出现耗电超过50%的应用，建议下次采集数据前先终止运行该应用。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/dU2YKfz1SDe6_U_QbWyxKg/zh-cn_image_0000002382054581.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7255A43C74B34075943E8E900AC490C3D3B6C4132CD65FF036F22653004A312)

### 详情

在"测试详情"栏查看功耗详细数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/s62vaBVQRJaSU0osheY_AA/zh-cn_image_0000002382174281.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B8E23C639B2A1997D477C7278C4F7FD9CD8D65675003C64B8930A9C950D8C31)

* 观察功耗波动。若功耗明显偏低或出现负值，有可能正在充电，若长时间电量消耗较多，建议优化耗电量较大的线程。
* 观察电压/电流数据。若电压数值不稳定，建议检查设备或换手机设备重新采集数据。若电流数据偏大，建议优化游戏程序。

## 网络数据

监测游戏运行过程中的网络带宽。

### 总览

在"测试总览"栏查看带宽总览数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/qTBhRx23RxK11iyg4c241g/zh-cn_image_0000002382174257.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8E9C749BE50AE7DE1A4A6078EF12BD1BDB886DBC982D483AE0E61FDBBC0767D)

|数据指标|单位|说明|
|:-------|:-------|:-----------|
|累计上行|KB|上传带宽累计之和。|
|累计下行|KB|下载带宽累计之和。|
|平均上行|kbps|游戏上传带宽。|
|平均下行|kbps|游戏下载带宽。|
|上行/10min|KB/10min|10分钟内上传带宽之和。|
|下行/10min|KB/10min|10分钟内下载带宽之和。|

### 详情

在"测试详情"栏查看带宽详细数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/m9VUNW9wS6Cw6HZTvIya1g/zh-cn_image_0000002382054561.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=35F117C7B7A2838BDDBC0A70570A99AC14E171A7C212B19A6008ADDE8364FF73)

观察带宽波动，若出现较大幅度的波动，即发生了突发的大流量，建议复现、分析、解决游戏问题。

