# 查看AppFreeze（应用冻屏）日志

从DevEco Studio 6.0.0 Beta2版本开始，支持对AppFreeze类型的FaultLog，进行结构化展示和日志过滤。关于AppFreeze日志的检测原理、日志规格等信息请查看[AppFreeze（应用冻屏）检测](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appfreeze-guidelines)。

1. 打开FaultLog窗口，双击appfreeze日志，**Fault Info** 右侧会出现**Fault Analysis** 页签。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/PbfkjZ6QScWmpYPOWaxsbQ/zh-cn_image_0000002821823903.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=537BFE0D78CB672CECD0869A3A2A878A0C2CF74B3D470BBFDE538D5B57C46CCE)
2. 点击**Fault Analysis** 页签，会展示结构化的日志信息。
   * 页面上方的字段对应了FaultLog中的字段，具体对应关系请参考[字段说明](#section6678213185017)。
   * 页面下方包含Stacks、Logs、Binder Communication、System等页签，具体如下。
     * **Stacks** ：展示线程的堆栈信息，具体请参考[查看堆栈信息](#section6334533115019)。
     * **Logs** ：展示FaultLog中的HiLog日志，具体请参考[查看HiLog日志](#section7265205715018)。
     * **Binder Communication：** 从DevEco Studio 6.1.1 Beta1版本开始，新增Binder Communication页签，对应AppFreeze日志中的[对端信息（与当前故障进程通信的进程信息）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appfreeze-guidelines#对端信息与当前故障进程通信的进程信息)，用于展示进程间通信的调用信息、各进程Binder资源信息，具体请参考[查看Binder通信信息](#section61431112125119)。
     * **System** ：从DevEco Studio 6.0.0 Beta3版本开始，新增System页签，用于在高负载场景下，展示设备CPU/内存的日志信息，具体请参考[查看高负载CPU/内存日志信息](#section145027295519)。
     * **Sampling Stack** ：从DevEco Studio 6.1.1 Beta1版本开始，新增Sampling Stack页签，对应[AppFreeze增强日志中的堆栈信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appfreeze-guidelines#appfreeze应用冻屏增强日志信息采样栈)，用于查看采样栈数据，标记可疑问题栈，具体请参考[查看采样栈数据信息](#section1731022185212)。
     * **3s/6s Compare** ：从DevEco Studio 6.0.2 Beta1版本开始，新增3s/6s Compare页签，用于对[THREAD_BLOCK_6S](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appfreeze-guidelines#thread_block_6s应用主线程卡死超时)类型的AppFreeze问题，展示3s和6s时间点的主线程堆栈日志，具体请参考[查看3s/6s堆栈日志](#section699194455215)。
     * **Main Thread Task Queue** ：从DevEco Studio 6.1.1 Beta1版本开始，新增Main Thread Task Queue页签，对应AppFreeze日志中的[EventHandler信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appfreeze-guidelines#日志主干通用信息)，用于展示主线程的任务队列，包括历史任务和待调度任务，具体请参考[查看主线程任务队列信息](#section3149310135314)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/EWmuElOBQ6KHq7hQiUb7aw/zh-cn_image_0000002821743899.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=06D385A124AF2AEBA5DD5A82D3E0AE2D4B5FBC942A83C9E5B78A9626D8B1C902)

## 字段说明

**Fault Analysis**页签中的字段和FaultLog的字段对应关系如下。

|**Fault Analysis**的字段|说明|
|:--------------------|:--------------------------------------------------------------------------------|
|Occurrence time|FaultLog发生的时间，对应FaultLog中的Timestamp字段。|
|Analysis time|触发日志结构化展示的时间，即双击日志文件的时间。|
|Frontend|是否是前台应用，对应FaultLog中的Foreground字段。|
|Bundle name|包名，对应FaultLog中的Module name字段。|
|Device type|设备类型。|
|App build number|应用构建号，对应FaultLog中的VersionCode字段。|
|App version|应用版本，对应FaultLog中的Version字段。|
|Device model|设备信息，对应FaultLog中的Device info字段。|
|System version|系统镜像版本，对应FaultLog中的Build info字段。|
|Freeze type|冻结类型，对应FaultLog中的Reason字段。|
|Note|从DevEco Studio 6.1.1 Beta1版本开始，如果AppFreeze是系统高负载导致的，会显示Note字段，对应FaultLog中的NOTE字段。|
[**表1**]

## 查看堆栈信息

Stacks页签用于查看AppFreeze中的堆栈信息，并以线程为单元进行折叠，点击展开按钮，可以展开对应线程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/_KZUIJ6JR5uG34tA80XSbg/zh-cn_image_0000002821743901.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=310FB31ED0CA37FC99B0D28B4AAC9BFDC90D3DD23267825DE7D6F72315684C94)

图中标注1的勾选框是展开应用堆栈，标注2的勾选框是展开系统堆栈，两个勾选框一共组成了四种状态，具体如下表。

|勾选框勾选状态|说明|
|:------|:----------------|
|1、2都不勾选|展示所有线程，线程处于折叠状态。|
|1、2都勾选|展示所有线程，线程处于展开状态。|
|只勾选1|只展示应用线程，线程处于展开状态。|
|只勾选2|只展示系统线程，线程处于展开状态。|
[**表2**]

## 查看HiLog日志

Logs页签用于查看AppFreeze中的HiLog日志，支持日志级别的过滤和搜索。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/poNiRxb6S_yrwnF1N7_RFw/zh-cn_image_0000002793023956.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F149A81FE33DF7ECA903C0E1EA14C8557FC80BF4A037BD38FB7E51A86F5E61C)

## 查看Binder通信信息

从DevEco Studio 6.1.1 Beta1版本开始，新增Binder Communication页签，对应AppFreeze日志中的[对端信息（与当前故障进程通信的进程信息）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appfreeze-guidelines#对端信息与当前故障进程通信的进程信息)。

Binder Communication页签包含以下内容：

① 查看进程间通信的调用信息及等待时间的情况，包括binder通信方式、发起进程/线程、接收进程/线程等。

② 查看各进程Binder资源信息，包括进程ID/名称、当前IPC请求数、已启动IPC线程数、最大IPC线程数等，当进程资源紧张时会高亮显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/JuNMGPMcTn-wp0F0qrYk-A/zh-cn_image_0000002821743895.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=22CC533F7A26732A0D9426104863378343D85C4A184FF9F777091C3EE04AD633 "单击放大")

## 查看高负载CPU/内存日志信息

从DevEco Studio 6.0.0 Beta3版本开始，新增System页签，用于在高负载场景下，展示设备CPU/内存的日志信息，有助于分析高负载和AppFreeze之间的关联关系。

如下是CPU的相关日志。

①：柱状图表示对应时间点的CPU使用情况（百分比）。

②：鼠标悬浮在柱状图上，会显示CPU总使用率、CPU使用率top5的进程号（Pid）和对应的CPU使用率。

③：选中柱状图后，显示相关的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/ViV6FnCdR52PwsaBF99YnQ/zh-cn_image_0000002793023958.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=F39D7C948CC09823881705540A30D75BD1F6FC5C03F4F55D1DEF680CDD7F6673 "单击放大")

如下是内存的相关日志。

①：柱状图表示对应时间点的内存使用情况（百分比）。

②：鼠标悬浮在柱状图上，会显示内存使用率、内存占用top5的进程和对应的内存大小。

③：选中柱状图后，显示相关的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/2QUt7S-gQCOVIGm5a3rkAg/zh-cn_image_0000002793023950.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC82394CB02F64F7812DC7D74288EBD3723CDB29F35707171AD83001F40D518D "单击放大")

## 查看采样栈数据信息

从DevEco Studio 6.1.1 Beta1版本开始，新增Sampling Stack页签，对应[AppFreeze增强日志中的堆栈信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appfreeze-guidelines#appfreeze应用冻屏增强日志信息采样栈)，用于查看采样栈数据，标记可疑问题栈。

当设备版本低于API 26.0.0时，查看采样栈数据之前，需要在AppScope/app.json5文件中配置如下环境变量，获取AppFreeze增强日志。当设备版本为API 26.0.0及以上时，无需配置环境变量。

```json5
"appEnvironments": [
  {
    "name": "DFX_APPFREEZE_LOG_OPTIONS",
    "value": "mainthread_sampling:enable"
  }
]
```

Sampling Stack页签默认展示堆栈水平条形图，按照堆栈的出现频率从高到低排序，条形图最后的数字是堆栈出现的次数，并通过不同颜色标识应用堆栈和系统堆栈，可通过左上角的勾选框选择查看对应的堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/p0IhrXrzSO2uPP9FwekV7Q/zh-cn_image_0000002792864000.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3414989C136C1055257E345B5797DD2A78A43B6BE7DB42630D4CD35932066DF)

点击切换图表类型按钮，可切换到堆栈火焰图，并通过不同颜色标识堆栈类型，其中红色代表异常堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/DItLQ5FeSvWCkyFaLEpzkg/zh-cn_image_0000002792863992.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7F9620220AB4AD6C47A8C3FDEE476B046A7894780D09680B2202A0226FD4B27)

## 查看3s/6s堆栈日志

从DevEco Studio 6.0.2 Beta1版本开始，新增3s/6s Compare页签，用于对[THREAD_BLOCK_6S](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appfreeze-guidelines#thread_block_6s应用主线程卡死超时)类型的AppFreeze问题，展示3s和6s时间点的主线程堆栈日志，并标识栈帧中可能的故障处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/2AtoCZQITNi38Xhr62iVGQ/zh-cn_image_0000002792863994.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=37B936DDFBE224107BB82ED93127527F005D226B0B529E4FA061D757A663424B)

如果不是THREAD_BLOCK_6S类型的AppFreeze问题，不会展示3s/6s Compare页签。

## 查看主线程任务队列信息

从DevEco Studio 6.1.1 Beta1版本开始，新增Main Thread Task Queue页签，对应AppFreeze日志中的[EventHandler信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appfreeze-guidelines#日志主干通用信息)，用于展示主线程的任务队列，包括历史任务和待调度任务。

① 在历史任务概览中，可查看每个任务的名称、耗时、优先级等信息，并通过不同颜色标识正常耗时任务、长耗时任务和当前调度任务，默认展示无响应的任务。

② 在待调度任务概览中，展示了5种级别的任务占比情况，点击饼图可跳转到对应的任务详情。

③ 在任务详情中，可切换不同页签，查看历史任务和待调度任务的详情，支持对任务进行排序和搜索。

④ 支持切换查看3s和6s时间点的任务信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/otH_hn-CTU-JtaXZjawgeA/zh-cn_image_0000002821823897.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=878E15514677A540BE6CBAA6589397235112EB34488B90C11DA2674D636AE8FE)

