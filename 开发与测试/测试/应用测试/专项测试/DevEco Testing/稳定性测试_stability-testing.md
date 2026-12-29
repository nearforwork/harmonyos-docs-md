# 稳定性测试

## 稳定性基础质量测试

**稳定性基础质量测试：**根据应用稳定性建议，检测应用运行过程中是否存在应用崩溃、资源过载、内存泄漏等异常情况。

**创建任务**

进入DevEco Testing客户端，在左侧菜单栏选择"测试服务"找到"稳定性测试"，点击"稳定性基础质量测试"服务卡片，即进入任务创建界面。用户按需配置任务参数，点击创建任务即开始测试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/Tx7BkhRzQJeCh_72UuAeIQ/zh-cn_image_0000002663932205.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B77E67F9EB7BAAC83B00274BDDF636BF21622281E9877E9FDAE89B6EA6AD681 "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/HVqkMSMoSAaUK35HPS1RGg/zh-cn_image_0000002633693040.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C205434D6B26167FD58F98DB9AA39969A847F52751063DD599C2D4D149877F57 "点击放大")

控件黑名单通过指定控件的关键字（控件感知语义或layout中控件text属性值）和控件Xpath进行正则匹配识别黑名单控件；黑名单控件在遍历中不会进行操作；屏蔽的黑名单控件在遍历过程中会在应用页面中置灰。

1、关键字：可以填写页面内可交互控件选框中的关键字，例如"购物车"、"我的订单"等。

2、XPath：可通过UIViewer工具或已有的遍历图谱文件获取控件的XPath，将展示对应XPath图片；XPath最大支持30个。
> 说明
>
> **1、关于控件黑名单中"XPath"信息也可以通过探索测试报告中的遍历地图获取**：
>
> ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/iybThReCRqyTHejEopiQuQ/zh-cn_image_0000002664012247.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AB71A0E751BD036133EDBB981C4FD5A7ED0663AC1532CB7419487AB464CFAE9 "点击放大")
>
> 点击遍历地图中的关联线条；即可在右侧查看该跳转事件详情。

**指定入口（非必选项）：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/xfqEX4KXSPSZis692j2ptQ/zh-cn_image_0000002633693046.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=60324084E3BB403E879052A179AB1BD3AF798538B85DA71F697776385FBDEE90 "点击放大")

1、DeepLink：可以选择DeepLink链接跳转至应用特定页面作为入口页。DeepLink可支持多个，每次触发随机跳转其中一个DeepLink。

2、入口切换策略：

按固定概率切换：根据设定的概率来决定是否切换入口，每次操作以指定的概率随机选择执行一个DeepLink跳转。

按固定周期切换：根据设定的周期来切换入口，固定时间周期随机选择执行一个DeepLink跳转。

**测试执行**

创建任务后，将会跳转到执行页，进入测试环境初始化阶段。待测试环境初始化完成，待测应用被启动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/frYbZ6HdSI-vT_SuUWWdjg/zh-cn_image_0000002663932193.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9145FF12463BD0E2E8197B030FC9316A33EE9822671DAFCB05670255A8B8F63 "点击放大")

测试过程中，在测试页面可以看到测试进度、检测状态、实时投屏及执行日志。

**查看报告**

测试完成后，自动生成测试报告。报告包含任务信息、结果统计、检测规则。

任务信息中，可查看当前应用信息、任务执行时长及详细的环境参数（配置信息及环境信息），点击打开目录按钮支持导出 html 的报告文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/zOzpjugdStal9g0WKmAWEw/zh-cn_image_0000002633693020.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ADDFF536D20D66B13E7C6D3AE55D949884A1B41F2877E3788976998B755F8C4 "点击放大")

测试概览中，包含结果统计及检测规则，可直观查看本次任务中，测试项检测结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/LPYfJwdXTT-ZrRiY23vb8Q/zh-cn_image_0000002663932217.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0BAE902F867AFAB85C99467361F16D7B0329CD587013BD1BCF2638A2B07E85D "点击放大")

检测不通过或检测异常的规则项，点击查看详情即可查看异常问题详情，包含检测项概览、测试截图、问题列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/8wOE2_tUS-GbVfDSTM5J_w/zh-cn_image_0000002633533124.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=30563F8C5E0EBE64993191F353AC47E24797827E60A6C84C2D9FF346BAB86199 "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/J4LXoBseQ8ewvaDNHhS2Gg/zh-cn_image_0000002664012253.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9928441B8E6BFA24668C3DDC38D2A2E34E8ED2A1F1125B10C1F56CE4342E508B "点击放大")

**a.**选择已安装的应用

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/ePdKDmQnQMWq_LntDShzUQ/zh-cn_image_0000002633533118.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=230EF3A3814AD6C4E3CFAB8963E8A0B8B2B9728DE39280D105AD529A5363B007 "点击放大")

**b.**安装新的应用

点击按钮，在弹窗中选择应用安装包，支持.hap、.zip格式安装包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/cSBUMk60TyaRkYxipmVPpw/zh-cn_image_0000002663932187.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=29C9D95D9B9DCCE01368CB143602BBF8616E7C2B66282F47B80D9D3C82F52786)

**模式选择：**

* 自主遍历：服务可自主探索遍历应用。
* 自定义场景：需自行操作应用进行测试。

**是否录屏**：自定义场景模式下可选择是否录屏。开启录屏将保存全部场景录屏，关闭录屏则不保存录屏文件

**测试时长**：

自主遍历模式：应用内点击、滑动等操作的总执行时长，用户可根据需求自定义测试时长，默认为10小时，最小支持10分钟，最大10080分钟。预估每小时任务需要2G磁盘空间，磁盘空间不足时会给出提示信息。

自定义场景模式：应用场景执行总执行时长，用户可根据需求自定义测试时长，默认为1小时，最小支持10分钟，最大10080分钟。预估每小时任务需要2 GB磁盘空间，磁盘空间不足时会给出提示信息（同上）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/2SznRmYSRpur_EjpwnyMyQ/zh-cn_image_0000002633693050.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAC468D0F292FB0189FE908ACFDCAB7A9C0E0F9BB46781A76212892BCE1EA37A)

**高级配置**

仅自主遍历模式支持高级配置，默认关闭。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/gfhXPBnMSUWGBUcreVz8ZQ/zh-cn_image_0000002664012259.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AAC6870D8EDDF6AEEDD0905C4036E1F2015F883F01658811419EA035D9CE5F4 "点击放大")

**控件黑名单：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/g85jhWTiRlaF5XdSJ7Pisw/zh-cn_image_0000002663932199.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=643CA03DE389731B74720FB11AD1CAC2FC836F2CA224D5A437B6F20897A794CA "点击放大")

通过指定控件的关键字（layout中控件text属性值）和控件XPath进行匹配，识别黑名单控件。黑名单控件在遍历过程中不会被操作。

图谱选择：根据所选应用选择在图谱管理工具中定义的图谱。

黑名单选择：根据所选图谱选择在图谱管理工具中定义的黑名单控件。

1、关键字：可以填写页面内可交互控件选框中的关键字，会有对应关键字图片展示。例如"购物车"、"影音娱乐"等；关键字最大支持30个。

2、XPath：可通过UIViewer工具或已有的遍历图谱文件获取控件的XPath，将展示对应XPath图片；XPath最大支持30个。

**指定入口：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/gGW4HCQ0S1O5U1t8BOlrhw/zh-cn_image_0000002633533142.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A3AF42F4F5F720CCAD7E26402393CC43C54A6BAC22EAAB05C312547870FD684)

* DeepLink：可以选择DeepLink链接跳转至应用特定页面作为入口页。DeepLink可支持多个，每次触发随机跳转其中一个DeepLink。
* 入口切换策略：
  * 按固定概率切换：根据设定的概率来决定是否切换入口，每次操作以指定的概率随机选择执行一个DeepLink跳转。
  * 按固定周期切换：根据设定的周期来切换入口，固定时间周期按输入DeepLink顺序选择执行一个DeepLink跳转。

### 任务执行

**自主遍历**：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/rvMMI0vBS9-r-9Q_3zWmlQ/zh-cn_image_0000002633533106.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D4720894BA675A9648A57A75A050A97F44364E8A9FEAB453E718CA53A79E820 "点击放大")

进度：实时显示任务的整体进度。

测试场景：实时显示当前操作的场景名称。

检测结果统计：实时统计测试过程中发现的内存泄漏问题。

日志：实时打印测试过程日志。

**自定义场景**：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/Og3LbiqZToWOqsAnTDWwRA/zh-cn_image_0000002633693056.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=00CBC07B8A9BEE68D14D08C4BD9D338E26293A43D839928E73246A150127B6AD "点击放大")

进度：实时显示任务的整体进度。

应用内存占用：实时监控并可视化应用内存的动态变化。

场景开始：定义监控场景名称和执行时长，点击场景开始按钮后，工具才会启动内存数据的抓取，在场景到达执行时间结束或手动结束场景后，分析内存问题。

调用信息：实时呈现各场景下的内存泄漏问题及其对应的代码调用栈。

日志：实时记录任务执行过程中的系统日志与操作反馈。

**操作详情**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/Fr3FiXaCSSisz8FIakWtyA/zh-cn_image_0000002633693048.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=30912BBB26859A0C116A8992287D0038D32573D4015F3B664274BC442DC6E16A "点击放大")

场景开始：待环境初始化完成，用户可添加场景以启动测试流程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/7gRZdlNMRKKasfVnVMvd-A/zh-cn_image_0000002633533112.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FACBB197B135D6D98E0F346CFAC9237E3F48CB04477926FBD49382F40406A38 "点击放大")

场景结束：场景可按设定时间自动结束，或手动终止；结束后进入分析模式，允许用户继续添加后续场景。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/a9qBiXugSQGDUQv-Fu_3sQ/zh-cn_image_0000002633693026.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6A4868236EE6F33375D56D2651E87719C89C0D99E1968C309DCAD7C0E5CDC0D "点击放大")

任务分析完成后可查看当前场景是否存在问题，不通过的场景将显示场景下内存增长最大的调用栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/sY5iFWBlRvutltCSoQ645Q/zh-cn_image_0000002664012241.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=02E8A9CEDDEA305D78784CCC9287A753517D64455B6559DB69019D70895A7BFA "点击放大")

点击场景名称，可以看到场景下的所有问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/_3zeSz3HQkKigC3FsUuRdw/zh-cn_image_0000002664012269.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8741AA1B5254585257BE81E35614426E028F7D40267E6CCAB104C09E6E276842 "点击放大")

GC：按钮点击后，会执行hidumper --mem-jsheap pid --gc命令触发指定应用进程GC。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/0qluSUV5QqadHnQsqTQaBw/zh-cn_image_0000002633693032.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B2DDCD004AB693037A09788704CAB9D7F25E0CD6050AFB04965050C70CE736E "点击放大")

结束采集：点击按钮终止监控任务。系统将等待所有剩余场景的分析完成后，自动停止任务并生成最终报告。

### 查看报告

基础信息

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/wjjllyDnR0CSstmO32se-A/zh-cn_image_0000002825190963.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B6C85D570CC6E91D673E4ADCA6E34CB71F3FA2CE70589646535222EC8485D09 "点击放大")

* 任务数据：任务名称、开始时间、持续时间、执行人。
* 应用数据：应用包名、应用版本、API版本。
* 备注：备注信息支持自定义修改。
* 环境参数：支持查看任务下发的参数。
* 执行日志：支持查看任务执行过程中的日志，支持日志级别的筛选。
* 打开目录：点击打开任务数据文件夹。

**根据创建任务时的选择，自主遍历和自定义场景生成的报告有所区别。**

（1）自主遍历

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/DR3hkQ20Qf-yX82XlIXRIw/zh-cn_image_0000002796830942.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F387650784B3262FBB20E3AE28DA270899649CF46E78FAF49C14F71BAC0EBB6E "点击放大")

概览部分会展示本次的测试结论，包括如下部分：

* 遍历执行时长：本次测试遍历操作所使用的时长。
* 覆盖场景数：本次测试遍历过程中触发的场景数量。
* 问题场景数：存在内存泄漏问题的场景数量。
* 内存泄漏问题总数：内存泄漏问题总数。

（2）自定义场景

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/NfT5tqAWQH2Ea1HnFeAYjA/zh-cn_image_0000002796685574.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=184D302CC040BB45428A3C2C9BDC2BB96E89BF85DEBB9EFDDB92E69C0495B9BC "点击放大")

概览部分会展示本次的测试结论，包括如下部分：

* 场景监控时长：本次测试所有场景使用时长。
* 覆盖场景数：本次测试监控过程中触发的场景数量。
* 问题场景数：存在内存泄漏问题的场景数量。
* 内存泄漏问题总数：内存泄漏问题总数。

点击覆盖场景数可查看所有场景详情，如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/RYl4L-LOQ0C0FJ-gvej2wQ/zh-cn_image_0000002825205551.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCA560D6405EE464FDD88C992A8F4811C3BFF77B1C4F0F4D801A8FCA1307AAAC "点击放大")

**测试截图**

在测试报告中可查看遍历过程中的各个场景的截图信息，自定义场景模式无截图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/APTrJf1zSWqsZpXLV9SW0g/zh-cn_image_0000002825270951.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F449D8D7F748A08E4575A5482A3D7F9B76C41ECE2C0CC5B5148D3A825945A545 "点击放大")

**资源数据**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/uy-ZsOLYSKqgrqFcpWEHbw/zh-cn_image_0000002796671002.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=137B062243AA45960AA7278A7D12B2768BBF01984B3A6ED8421330521794733B "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/W42YDeCzTYi4IVnS7eDoyg/zh-cn_image_0000002825190965.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E64B3B47E82B73EEFB2E91324A157779565000C3C6D56C511A849F714D5E03BC "点击放大")

对于**ArkUI** **组件/ArkTS** **对象泄漏**类型的内存泄漏，可直接查看问题对应的文件-代码行定位信息，点击定位日志可查看对应的rawheap快照，当前按应用过程中遍历的进程号区分rawheap，每个进程会聚类对应的rawheap快照：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/XAWLlRqlRNGl7r3dEV5vdw/zh-cn_image_0000002825425389.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=453C787B1189B433E5E3EF827E8BB1AA5F1E3F795479757118CBB2A62A783A48 "点击放大")

同时在定位日志下有和快照同名的rawheap快照分析目录，可以看到rawheap快照的分析报告：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/oqQrU1baSGOJBiRUQVd5jw/zh-cn_image_0000002797240442.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5F3308ED63AF240C24DE0D33C89C2E819E9708B446D07DEADE8D1065B22BDB7 "点击放大")

分析报告中可以看到泄漏对象详情，以及引用链分析等信息：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/7zlMPw-TS3K_L6LSfyQswA/zh-cn_image_0000002825345575.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E907B8D643F98D3C241095B1E4D5C1FAFF9B0AD82B7ACDA1DA7DE244CD55B9D7 "点击放大")

对于**LocalHandle** **引用ArkTS** **对象泄漏**类型的内存泄漏，可查看对应的native外部引用的调用栈定位信息，点击定位日志可查看对应的定位日志文件：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/vh36R1WhRiKT1v8KvDNTAw/zh-cn_image_0000002796830950.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5C8DEF22CC6D33B74A10260B49114DD4172C7BBD676AEE3BF32E0F6360E1B71 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/4OYONKY4Rz6sB9pjQBER0Q/zh-cn_image_0000002797065922.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=97646C5F17C905FC541F50E2ED8980D3A6F46C73F77406EEDCD353E9EFB81ABC "点击放大")

**1.1.1 ArkTS内存泄漏分析指导**

更多ArkTS内存泄漏分析详情，可查看[ArkTS内存泄漏分析指导](https://developer.huawei.com/consumer/cn/forum/topic/0204228061478797352?fid=0109140870620153026)。

**1.2 通用内存泄漏**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/GmuGK286SUqg6MKAAYiZcg/zh-cn_image_0000002796852040.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B17DDB90F92D6943062CFB3350811D7B62ED25B1AB1CE80F0888EEEB7E85E3C "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/23S1FjtwTriRhScH5lSdWg/zh-cn_image_0000002797451960.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F5BE3B8D2507930C3365E54E6C7D55CC09AB8EED7D9591FA5F97DA59D94A849 "点击放大")

点击问题中的"文件/函数名"可展示问题详情：

* 操作序列：发生泄漏场景的操作序列和轮次，自定义场景模式不展示操作序列。
* 调用栈详情：发生泄漏的场景的内存增长信息和调用堆栈信息。
* 资源数据：表示该问题场景的内存资源数据信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/M1e1XEgZSZyoLPezEYuqrQ/zh-cn_image_0000002796696938.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D455A4EAD41F2DE5EF254DB83E3A286042C48C6BF82057C6E7CDD384BEBFC20E "点击放大")

**1.2.2 问题导出**

点击导出按钮可导出问题详情所有数据，自动打开文件夹，默认导出文件名为"问题列表"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/_ucFpKADRSa_YSe9fRI3hw/zh-cn_image_0000002797451016.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FF532361A55066695CA40AD2FB9DCB226DB0B59A01A37CFF8D7001CC9559281 "点击放大")

**1.2.3 通用内存泄漏分析指导**

更多通用内存泄漏分析详情，可查看[通用内存泄漏分析指导](https://developer.huawei.com/consumer/cn/forum/topic/0204223139430059948?fid=0109140870620153026)。

**2. 自定义场景**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/PmTtMETLTsOwSXOMEXP5wQ/zh-cn_image_0000002796845516.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=459BD19CCE345CA7909DAE27601C9C7EE80A51905E5A6D9E6048B66F3F352ACB "点击放大")

自定义场景模式下，会按监控的场景维度展示问题，包括每个场景的通过情况，以及内存增长的调用栈信息概览。

自定义场景仅会监控场景下的应用调用栈的内存增长情况，并将存在5MB以上内存增长的调用栈标记为不通过；通过的场景：显示内存增长大小Top5应用调用栈，如果没有应用调用栈，显示"暂无Top5应用调用栈"。

点击场景名称，可以看到场景内部，内存增长的应用调用栈详情，点击定位日志的打开按钮可查看相关维测信息，如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/OEMfYlFIQ4qQkb7RkrOMIQ/zh-cn_image_0000002796685578.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B459DADCD285032D48C98A78A20461BEC7DC4DCA0777DBB3ECF0BDD325F1DF0 "点击放大")

当场景下没有应用相关的调用栈内存增长问题时，调用栈信息将显示为空：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/SxGuPobTRICvlCukFwwpzA/zh-cn_image_0000002825205553.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A1F51E6147839104E62B3247631522C30FC63601042906D92F5D838A42B18B2 "点击放大")

> 说明
>
> 更多测试服务详情，请前往DevEco Testing客户端->测试服务->稳定性测试->内存泄漏测试->任务创建页->测试指南中查询。

