# 稳定性测试

## 稳定性基础质量测试

**稳定性基础质量测试：**根据应用稳定性建议，检测应用运行过程中是否存在应用崩溃、资源过载、内存泄漏等异常情况。

**创建任务**

进入DevEco Testing客户端，在左侧菜单栏选择"测试服务"找到"稳定性测试"，点击"稳定性基础质量测试"服务卡片，即进入任务创建界面。用户按需配置任务参数，点击创建任务即开始测试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/Tx7BkhRzQJeCh_72UuAeIQ/zh-cn_image_0000002663932205.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E00519AC26FDFAD3F989E2796B97AD50F57F81E8338A1233E3BD98A7384A0DCD "点击放大")

任务名称：用于标识任务，工具会根据时间生成默认任务名，支持自定义修改。

备注信息：按需填写任务备注信息，便于快速筛选报告。

测试设备：选择一个待测设备和待测应用，系统版本支持 HarmonyOS 5.0及以上版本。

选择应用：可选择测试设备上已安装的应用；或安装新的应用，即在测试设备上安装新的应用包。

是否卸载应用：选择卸载应用后，测试时会进行卸载无残留检测，测试任务结束后将自动卸载被测应用。

是否开启多线程检测：打开后，系统支持检测应用多线程安全问题（例如：多个线程并发写入操作）。

是否开启[MemDebug](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-hwasan-detection#section10791454125320)模式：打开开关以后，会打开被测应用的内存越界检测开关，可以辅助发现和定位内存越界类问题。
> 说明
>
> **稳定性基础质量测试最佳测试时长建议设置为8** **小时**。

**控件黑名单**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/HVqkMSMoSAaUK35HPS1RGg/zh-cn_image_0000002633693040.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFC9AF5A6D6323EDB7C36AE5AFEE8B2239BF6AC8ADA6C47EE9B8B25AF1D03EF7 "点击放大")

控件黑名单通过指定控件的关键字（控件感知语义或layout中控件text属性值）和控件Xpath进行正则匹配识别黑名单控件；黑名单控件在遍历中不会进行操作；屏蔽的黑名单控件在遍历过程中会在应用页面中置灰。

1、关键字：可以填写页面内可交互控件选框中的关键字，例如"购物车"、"我的订单"等。

2、XPath：可通过UIViewer工具或已有的遍历图谱文件获取控件的XPath，将展示对应XPath图片；XPath最大支持30个。
> 说明
>
> **1、关于控件黑名单中"XPath"信息也可以通过探索测试报告中的遍历地图获取**：
>
> ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/iybThReCRqyTHejEopiQuQ/zh-cn_image_0000002664012247.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC4E7988F272B3A6CE08FB39B5D9D17456DD89B7C0D4948FB0C1E473CFD82F72 "点击放大")
>
> 点击遍历地图中的关联线条；即可在右侧查看该跳转事件详情。

**指定入口（非必选项）：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/xfqEX4KXSPSZis692j2ptQ/zh-cn_image_0000002633693046.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F97154FC2F1EEA42D686EC9541410E8858F05F727F9D0E0A29712EDD0AC2309 "点击放大")

1、DeepLink：可以选择DeepLink链接跳转至应用特定页面作为入口页。DeepLink可支持多个，每次触发随机跳转其中一个DeepLink。

2、入口切换策略：

按固定概率切换：根据设定的概率来决定是否切换入口，每次操作以指定的概率随机选择执行一个DeepLink跳转。

按固定周期切换：根据设定的周期来切换入口，固定时间周期随机选择执行一个DeepLink跳转。

**测试执行**

创建任务后，将会跳转到执行页，进入测试环境初始化阶段。待测试环境初始化完成，待测应用被启动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/frYbZ6HdSI-vT_SuUWWdjg/zh-cn_image_0000002663932193.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B30CF066442948AAF5C08361A85F8A49C33857F537E605169521A841DC7EC4CD "点击放大")

测试过程中，在测试页面可以看到测试进度、检测状态、实时投屏及执行日志。

**查看报告**

测试完成后，自动生成测试报告。报告包含任务信息、结果统计、检测规则。

任务信息中，可查看当前应用信息、任务执行时长及详细的环境参数（配置信息及环境信息），点击打开目录按钮支持导出 html 的报告文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/zOzpjugdStal9g0WKmAWEw/zh-cn_image_0000002633693020.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6695D95BEF5DB5D26A02B853DF9284DA2A204C7CC5F04DA969F9E400D82E3E57 "点击放大")

测试概览中，包含结果统计及检测规则，可直观查看本次任务中，测试项检测结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/LPYfJwdXTT-ZrRiY23vb8Q/zh-cn_image_0000002663932217.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=67212778DF3B06A4070C479B5A945BAB98E5507CFB06E731A7F95CB3534FB96A "点击放大")

检测不通过或检测异常的规则项，点击查看详情即可查看异常问题详情，包含检测项概览、测试截图、问题列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/8wOE2_tUS-GbVfDSTM5J_w/zh-cn_image_0000002633533124.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7F85E91708D4B88B0B9612A9BA267013E024DDFCC181FA3FA9141E30020A580 "点击放大")

点击查看按钮，支持查看测试过程中的日志，用户可结合问题描述及日志详情进一步分析。
> 说明
>
> 更多测试服务详情，请前往DevEco Testing客户端->测试服务->稳定性测试->稳定性基础质量测试->任务创建页->测试指南中查询。
>
> 更多应用稳定性体验优化建议及问题定位，请查阅：[应用稳定性体验建议](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/experience-suggestions-stability) 及 [CppCrash故障定位指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faq-stability-10)

## 内存泄漏测试

### 被测设备准备

* 系统版本支持 HarmonyOS 7.0及以上版本。
* 确保手机性能状态正常，包括网络连接通畅、非高温、非低电量（推荐>80%），以及其他可能对性能表现产生影响的变量。
* 取消各类锁屏密码，确保自动化能完成上滑解锁。
* 应用图标在桌面可见（自动化会翻页查找不同桌面，但不会打开文件夹）。
* 对待测应用进行必要的预置操作，包括权限授予、用户协议确认、账号登录等等，以保障自动化遍历可顺利进行。

### 任务创建

**选择应用**

应用支持情况说明：

* 目前主要支持以下应用类型：
* ArkUI控件（含React Native框架开发）应用。
* 使用Flutter 3.7.12及之后版本开发的应用。
* 除以上支持的应用类型，浏览器类应用、纯 Web 开发的应用及其他三方自研框架的自定义控件暂不支持。
* 待测试应用包需要调试证书签名。

> 注意
>
> 若应用具备监听截图并展示功能，建议在测试前关闭该功能模块，以避免干扰测试流程及影响测试数据准确性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/J4LXoBseQ8ewvaDNHhS2Gg/zh-cn_image_0000002664012253.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BEFFB60FED85AAB9DC78521FDC3B070FB06E3EF9AE0F74DFB3518BE886D998D "点击放大")

**a.**选择已安装的应用

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/ePdKDmQnQMWq_LntDShzUQ/zh-cn_image_0000002633533118.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=316F7F67D6587BF5B41F6D7FB6463F4203B638E4975C2E620342C2E780F62E18 "点击放大")

**b.**安装新的应用

点击按钮，在弹窗中选择应用安装包，支持.hap、.zip格式安装包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/cSBUMk60TyaRkYxipmVPpw/zh-cn_image_0000002663932187.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=47F7B571B944CF69936714277D141FF85FC1E97460B714655EE73101E6B7ACE1)

**模式选择：**

* 自主遍历：服务可自主探索遍历应用。
* 自定义场景：需自行操作应用进行测试。

**是否录屏**：自定义场景模式下可选择是否录屏。开启录屏将保存全部场景录屏，关闭录屏则不保存录屏文件

**测试时长**：

自主遍历模式：应用内点击、滑动等操作的总执行时长，用户可根据需求自定义测试时长，默认为10小时，最小支持10分钟，最大10080分钟。预估每小时任务需要2G磁盘空间，磁盘空间不足时会给出提示信息。

自定义场景模式：应用场景执行总执行时长，用户可根据需求自定义测试时长，默认为1小时，最小支持10分钟，最大10080分钟。预估每小时任务需要2 GB磁盘空间，磁盘空间不足时会给出提示信息（同上）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/2SznRmYSRpur_EjpwnyMyQ/zh-cn_image_0000002633693050.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF33C981EBEC6752583DDDE230C1EDBA88C2B85DF583A54C6EFFA2F15BEDD0BB)

**高级配置**

仅自主遍历模式支持高级配置，默认关闭。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/gfhXPBnMSUWGBUcreVz8ZQ/zh-cn_image_0000002664012259.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=71FF7024777A8939C8CA40F10B98F831381FA8D3CAE07A1EDF769402C8F07813 "点击放大")

**控件黑名单：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/g85jhWTiRlaF5XdSJ7Pisw/zh-cn_image_0000002663932199.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EB67EE8C83AAAF8C0B9893B0D05270905DFBA77D9DC4EDC605DBA6B00884779 "点击放大")

通过指定控件的关键字（layout中控件text属性值）和控件XPath进行匹配，识别黑名单控件。黑名单控件在遍历过程中不会被操作。

图谱选择：根据所选应用选择在图谱管理工具中定义的图谱。

黑名单选择：根据所选图谱选择在图谱管理工具中定义的黑名单控件。

1、关键字：可以填写页面内可交互控件选框中的关键字，会有对应关键字图片展示。例如"购物车"、"影音娱乐"等；关键字最大支持30个。

2、XPath：可通过UIViewer工具或已有的遍历图谱文件获取控件的XPath，将展示对应XPath图片；XPath最大支持30个。

**指定入口：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/gGW4HCQ0S1O5U1t8BOlrhw/zh-cn_image_0000002633533142.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=94DE8653D7BBC33ED05B0C80590DE024D7FF40439370BEB2AC5E11EEA118F50C)

* DeepLink：可以选择DeepLink链接跳转至应用特定页面作为入口页。DeepLink可支持多个，每次触发随机跳转其中一个DeepLink。
* 入口切换策略：
  * 按固定概率切换：根据设定的概率来决定是否切换入口，每次操作以指定的概率随机选择执行一个DeepLink跳转。
  * 按固定周期切换：根据设定的周期来切换入口，固定时间周期按输入DeepLink顺序选择执行一个DeepLink跳转。

### 任务执行

**自主遍历**：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/rvMMI0vBS9-r-9Q_3zWmlQ/zh-cn_image_0000002633533106.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B81614F0D5BB6A0F9ED42E0EB8F826D4B1AECA63EF2A2392FFC13D3D050146B3 "点击放大")

进度：实时显示任务的整体进度。

测试场景：实时显示当前操作的场景名称。

检测结果统计：实时统计测试过程中发现的内存泄漏问题。

日志：实时打印测试过程日志。

**自定义场景**：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/Og3LbiqZToWOqsAnTDWwRA/zh-cn_image_0000002633693056.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=593F983DDF3EF0EDAFEEB0070387B8A7D84EE45F0FB1CC550E62A0810844C547 "点击放大")

进度：实时显示任务的整体进度。

应用内存占用：实时监控并可视化应用内存的动态变化。

场景开始：定义监控场景名称和执行时长，点击场景开始按钮后，工具才会启动内存数据的抓取，在场景到达执行时间结束或手动结束场景后，分析内存问题。

调用信息：实时呈现各场景下的内存泄漏问题及其对应的代码调用栈。

日志：实时记录任务执行过程中的系统日志与操作反馈。

**操作详情**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/Fr3FiXaCSSisz8FIakWtyA/zh-cn_image_0000002633693048.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB6FCC3F7FB5DC701D826ACBBF14C1CBB7424D27C9D9319075BA0B3BED456F82 "点击放大")

场景开始：待环境初始化完成，用户可添加场景以启动测试流程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/7gRZdlNMRKKasfVnVMvd-A/zh-cn_image_0000002633533112.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD59314AE054112DC642B6AD67D5221BC6AF448F6D5E9DBCAD62579B5DF55549 "点击放大")

场景结束：场景可按设定时间自动结束，或手动终止；结束后进入分析模式，允许用户继续添加后续场景。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/a9qBiXugSQGDUQv-Fu_3sQ/zh-cn_image_0000002633693026.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=89F6680E195E67CF03D20073A9EA513F3E63358331EB81D62AC5D940BC3538EB "点击放大")

任务分析完成后可查看当前场景是否存在问题，不通过的场景将显示场景下内存增长最大的调用栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/sY5iFWBlRvutltCSoQ645Q/zh-cn_image_0000002664012241.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8796FD0EB08067C31F0102FF85F4B4A6D1961F3EA57F8D517F89703F0CE56003 "点击放大")

点击场景名称，可以看到场景下的所有问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/_3zeSz3HQkKigC3FsUuRdw/zh-cn_image_0000002664012269.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5FBDC173EC264791E5E0692E04015C5E895C8E5C357A93B605200946B638647 "点击放大")

GC：按钮点击后，会执行hidumper --mem-jsheap pid --gc命令触发指定应用进程GC。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/0qluSUV5QqadHnQsqTQaBw/zh-cn_image_0000002633693032.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=869B38E42618B8F8A965FC6228B0BAD64E6B31058DE5A43444BC9D33FA688B7D "点击放大")

结束采集：点击按钮终止监控任务。系统将等待所有剩余场景的分析完成后，自动停止任务并生成最终报告。

### 查看报告

基础信息

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/wjjllyDnR0CSstmO32se-A/zh-cn_image_0000002825190963.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E255D2227E21723F346F87605864B6112AC480F53F4973ECF183074C1503EEA "点击放大")

* 任务数据：任务名称、开始时间、持续时间、执行人。
* 应用数据：应用包名、应用版本、API版本。
* 备注：备注信息支持自定义修改。
* 环境参数：支持查看任务下发的参数。
* 执行日志：支持查看任务执行过程中的日志，支持日志级别的筛选。
* 打开目录：点击打开任务数据文件夹。

**根据创建任务时的选择，自主遍历和自定义场景生成的报告有所区别。**

（1）自主遍历

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/DR3hkQ20Qf-yX82XlIXRIw/zh-cn_image_0000002796830942.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0F72D03E8BCE1AA23DDC4AFDBADD2E1EA25F4ACB6E23575BB71CAC922BFB5C0 "点击放大")

概览部分会展示本次的测试结论，包括如下部分：

* 遍历执行时长：本次测试遍历操作所使用的时长。
* 覆盖场景数：本次测试遍历过程中触发的场景数量。
* 问题场景数：存在内存泄漏问题的场景数量。
* 内存泄漏问题总数：内存泄漏问题总数。

（2）自定义场景

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/NfT5tqAWQH2Ea1HnFeAYjA/zh-cn_image_0000002796685574.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE43B38A59FB1DE3E981B3FB3F336327BE6E1214928FBEB63420ED0B006D78F4 "点击放大")

概览部分会展示本次的测试结论，包括如下部分：

* 场景监控时长：本次测试所有场景使用时长。
* 覆盖场景数：本次测试监控过程中触发的场景数量。
* 问题场景数：存在内存泄漏问题的场景数量。
* 内存泄漏问题总数：内存泄漏问题总数。

点击覆盖场景数可查看所有场景详情，如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/RYl4L-LOQ0C0FJ-gvej2wQ/zh-cn_image_0000002825205551.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A9471E0C878E72CD59D5BD1F86895427CF3F9239C6AC16CDD5217496944EAEA "点击放大")

**测试截图**

在测试报告中可查看遍历过程中的各个场景的截图信息，自定义场景模式无截图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/APTrJf1zSWqsZpXLV9SW0g/zh-cn_image_0000002825270951.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAE4962340BBB56E23AE9A8B2AE982C9DF8D41937A7EBD3CB7DAA8CE9856042D "点击放大")

**资源数据**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/uy-ZsOLYSKqgrqFcpWEHbw/zh-cn_image_0000002796671002.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7048C67B664637E63ABF7BB6D4CF1954FE35EC351BBC956B52442C38024B349 "点击放大")

测试过程中内存指标的资源占用情况。

详情见文件： [HiSmartPerf Device-daemon端 - 基础采集](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/smartperf-guidelines#基础采集)

|-----------|-------------|
|指标|说明|
|TotalMem|应用占用的整体物理内存|
|GLMem|应用占用的GPU内存|
|GraphMem|应用占用的图形内存|
|ArkTsMem|应用占用的ArkTs内存|
|NativeMem|应用占用的Native内存|
|AnnoPageMem|应用占用的匿名页内存|
|FilePageMem|应用占用的文件页内存|
|AshMem|应用占用的AshMem|
|StackMem|进程用的栈内存|
|AvailbleMem|整机可用内存|
|FreeMem|整机空闲内存|

### 问题详情与分析指导

**1. 自主遍历**

当前自主遍历的问题详情分为两大类：ArkTS内存泄漏和通用内存泄漏。ArkTS泄漏包含**ArkUI组件/ArkTS对象泄漏** 和**LocalHandle引用ArkTS对象泄漏**问题，通用内存泄漏包含Native，Kotlin和Kernel类型的泄漏检测。

**1.1 ArkTS内存泄漏**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/W42YDeCzTYi4IVnS7eDoyg/zh-cn_image_0000002825190965.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=63ADB4DEF4015FAF3C117CAF9643231E5A37688FAD283B40CACD679FDBEB692F "点击放大")

对于**ArkUI** **组件/ArkTS** **对象泄漏**类型的内存泄漏，可直接查看问题对应的文件-代码行定位信息，点击定位日志可查看对应的rawheap快照，当前按应用过程中遍历的进程号区分rawheap，每个进程会聚类对应的rawheap快照：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/XAWLlRqlRNGl7r3dEV5vdw/zh-cn_image_0000002825425389.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AE259EC4AA626BE9DFA5480327EAC38ABA8990E4819421D962CCA9F049B238E "点击放大")

同时在定位日志下有和快照同名的rawheap快照分析目录，可以看到rawheap快照的分析报告：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/oqQrU1baSGOJBiRUQVd5jw/zh-cn_image_0000002797240442.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0B1A41F96B2B2BA200EC11CDAAD113EE27C004EA1387B82F052717CF9C32C06 "点击放大")

分析报告中可以看到泄漏对象详情，以及引用链分析等信息：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/7zlMPw-TS3K_L6LSfyQswA/zh-cn_image_0000002825345575.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE9442979B08C0C2C73181DC5BAC8FB54F434FF405CC8D56FFF4F08B9F4C272D "点击放大")

对于**LocalHandle** **引用ArkTS** **对象泄漏**类型的内存泄漏，可查看对应的native外部引用的调用栈定位信息，点击定位日志可查看对应的定位日志文件：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/vh36R1WhRiKT1v8KvDNTAw/zh-cn_image_0000002796830950.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=34913DD8C4F4A85D18662474A736E2B48AD080F61F36CCB59BFA877EA5C57DB7 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/4OYONKY4Rz6sB9pjQBER0Q/zh-cn_image_0000002797065922.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD6EB50CA8C3B524B0D75CFE7F6D486C4B2459740C9E1B318847214EB40BFC51 "点击放大")

**1.1.1 ArkTS内存泄漏分析指导**

更多ArkTS内存泄漏分析详情，可查看[ArkTS内存泄漏分析指导](https://developer.huawei.com/consumer/cn/forum/topic/0204228061478797352?fid=0109140870620153026)。

**1.2 通用内存泄漏**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/GmuGK286SUqg6MKAAYiZcg/zh-cn_image_0000002796852040.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8557C5586C5342B2E245CB7EE352BDEC26E808E97060DD444C2C965CA74C8AD "点击放大")

问题详情展示遍历测试过程中的发现的内存泄漏问题信息，整体呈现内容如下：

* **场景名称**：内存泄漏时的场景名称。
* **场景截图**：展示该场景的操作截图。
* **泄漏类型** ：出现泄漏问题的内存类型，当前支持的类型有：
  * Native Heap：NativeMem
  * Vulkan：GLMem
  * OpenGL ES：GLMem
  * OpenCL：GLMem
  * VM:ASHMem：AshMem，匿名共享内存
  * VM:ION：GraphMem，DMA内存分配数据
  * VM:others : 除ION、ASHMem、.so外的mmap类型数据
  * VM:.so：.so文件内存
  * ArkTS：ArkUI组件/ArkTS对象泄漏和LocalHandle引用ArkTS对象泄漏


* **内存增长大小**：场景操作期间，应用的内存使用量的总增加量。
* **So库文件**：内存泄漏问题相关的调用堆栈信息。
* **文件/函数名**：内存泄漏问题关联的栈顶函数名称。
* **调用方式**：调用栈的调用任务类型，存在非异步栈、EventHandler异步任务、libuv异步任务、FFRT异步任务、TaskPool/Worker异步任务。
* **应用相关**：分为系统调用栈与应用调用栈。
* **开始&结束时间**：操作场景的开始时间点和结束时间点。
* **定位日志**：点击打开按钮，自动打开该操作的数据文件夹，汇总当前操作的视频、截图等维测数据，协助用户进行问题定位。

**1.2.1 调用信息**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/23S1FjtwTriRhScH5lSdWg/zh-cn_image_0000002797451960.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F30FCBBFD4BA275FE4073B325955DED65E7C6FC00F13AA2A4D8ADC3D03A1E55 "点击放大")

点击问题中的"文件/函数名"可展示问题详情：

* 操作序列：发生泄漏场景的操作序列和轮次，自定义场景模式不展示操作序列。
* 调用栈详情：发生泄漏的场景的内存增长信息和调用堆栈信息。
* 资源数据：表示该问题场景的内存资源数据信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/M1e1XEgZSZyoLPezEYuqrQ/zh-cn_image_0000002796696938.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=59BDD831DA3CFB2A2B78737E97164D24B433CC7BC1101E81D1C0ECC35F53EA95 "点击放大")

**1.2.2 问题导出**

点击导出按钮可导出问题详情所有数据，自动打开文件夹，默认导出文件名为"问题列表"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/_ucFpKADRSa_YSe9fRI3hw/zh-cn_image_0000002797451016.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CFABF6A68BF485B251615E0850206ED005A9969124B01AA64602C3E8AC8C148 "点击放大")

**1.2.3 通用内存泄漏分析指导**

更多通用内存泄漏分析详情，可查看[通用内存泄漏分析指导](https://developer.huawei.com/consumer/cn/forum/topic/0204223139430059948?fid=0109140870620153026)。

**2. 自定义场景**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/PmTtMETLTsOwSXOMEXP5wQ/zh-cn_image_0000002796845516.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=01C0D75418285BDACD18157B03BEAB6B83558D06F57D4F0F2ADA2B2DF4C4DAE5 "点击放大")

自定义场景模式下，会按监控的场景维度展示问题，包括每个场景的通过情况，以及内存增长的调用栈信息概览。

自定义场景仅会监控场景下的应用调用栈的内存增长情况，并将存在5MB以上内存增长的调用栈标记为不通过；通过的场景：显示内存增长大小Top5应用调用栈，如果没有应用调用栈，显示"暂无Top5应用调用栈"。

点击场景名称，可以看到场景内部，内存增长的应用调用栈详情，点击定位日志的打开按钮可查看相关维测信息，如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/OEMfYlFIQ4qQkb7RkrOMIQ/zh-cn_image_0000002796685578.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=192390BBB35A1B71CBCAA702D8AD43C9959E5838670F3CD3190D7F3603C546B6 "点击放大")

当场景下没有应用相关的调用栈内存增长问题时，调用栈信息将显示为空：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/SxGuPobTRICvlCukFwwpzA/zh-cn_image_0000002825205553.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3466B81AF61CCA7F255D3CDA2F48982A9168227D1B3C85E31AD8058F1CEAF3D "点击放大")

> 说明
>
> 更多测试服务详情，请前往DevEco Testing客户端->测试服务->稳定性测试->内存泄漏测试->任务创建页->测试指南中查询。

