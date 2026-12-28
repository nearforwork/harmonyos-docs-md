# 开发态性能检测

> 说明
>
> 本文章依赖的AppAnalyzer工具仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 简介

调优是通过优化应用程序提高运行速度、资源利用效率和响应时间的过程。通过对应用程序进行细致的调优，可以使应用程序更高效、更稳定。在当今数字化时代，随着应用程序变得越来越复杂和庞大，调优变得尤为重要。一个经过有效调优的应用程序不仅可以更高效地运行，还能提高应用的稳定性，提升程序的效率，减少资源的浪费，从而为用户带来更好的体验。因此，了解调优的方法和常用工具对于开发人员至关重要。

调优的过程通常包括现场复现、问题分析、确定解决方案和性能测试这几个关键步骤。现场复现是指在具体环境中复现问题，以便更好地分析和解决。问题分析阶段则是深入分析应用程序的性能瓶颈和问题根源，为后续优化提供指导。确定解决方案是根据问题分析的结果，制定具体的优化方案和措施。最后，性能测试是验证调优效果的关键步骤，通过对优化后的应用程序进行性能测试，评估改进效果。

为了有效进行调优工作，需要借助一些常用的工具。例如，性能分析工具DevEco Profiler可以监测应用的性能指标、录制trace记录，开发者可以通过分析trace数据，发现代码中的性能瓶颈，进而优化性能。

本文将介绍调优的方法和常用工具，帮助开发者更好地分析和解决应用程序中的性能问题，提升用户体验，实现应用程序的高效稳定运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/eEKhwr-NQ6-Myat30B8sQA/en-us_image_0000003600141955.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF4C39C71B705D9740505CB7D1CA8B0F0C0D8C516CCDD0233C5CFB33A019B997)

性能调优贯穿于HarmonyOS应用开发的整个生命周期中，开发前有性能最佳实践和指南等赋能套件让开发者快速上手学习，开发过程中有性能工具开发套件覆盖应用开发各阶段，应用开发完成上架后有专业的性能测试工具检查测试应用性能指标。目前DevEco Studio主要集成了四种性能工具，在不同的开发阶段各有侧重，主要分为性能问题检测类工具和性能问题分析类工具。本文重点介绍使用**性能问题检测类工具**来检测应用性能问题。

## 静态扫描工具检测应用性能问题

### Code Linter

**介绍**

静态检测工具，白盒检查代码性能问题。可配置开发者关注的性能规则，扫描结果支持跳转到代码，性能规则详情或者官网的最佳性能实践指导。

**使用方法**

在已打开的代码编辑器窗口单击右键点击Code Linter，或在工程管理窗口中鼠标选中单个或多个工程文件/目录，右键选择Code Linter > Full Linter执行代码全量检查。如图所示输入@performance，过滤性能检查结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/SriSrkzGSTaEkoH0r8uN0A/en-us_image_0000003600201497.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=B39AB7D2F224A3A8DB36E290A919936A8A2F21C1911C6FFAABE340909DBE11E0)

详细使用指导见：

[Code Linter代码检查（ArkTS/TS）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-linter)

静态性能规则全集见：

[性能规则@performance](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-performance)
> 说明
>
> * 若未配置代码检查规则文件，直接执行Code Linter，将按照默认的编程规范规则对.ets文件进行检查。
>
> * 注意[规则变更说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-codelinter-rules-change)。

## 动态运行工具检测应用性能问题

### AppAnalyzer

**介绍**

应用与元服务体检工具用于对应用和元服务进行本地测试体检，并给出体检报告、分析指导以及修改建议，帮助开发者提升应用与元服务质量。在体检过程中，工具会收集应用或元服务的trace信息、代码栈、内存快照以及应用或元服务页面的截屏，并保存在本地工程目录.appanalyzer下，帮助开发者快速进行问题分析定位。

**使用方法**

启动DevEco Studio，连接设备，打开应用，依次执行以下操作：
> 说明
>
> 在使用AppAnalyzer工具前，请确保完成以下准备工作：
>
> 1、应用已配置签名[signingConfigs](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile-app#section153288223224)。
>
> 2、确认模块Product配置正确。
>
> 3、关闭代码混淆：在模块级build-profile.json5配置文件中关闭代码混淆，详见：[字段说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-build-obfuscation#section88021016154414)。
>
> 4、将编译模式Build Mode设置为release。
>
> ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/oQE4F5u9RgegNxICR_2YEA/en-us_image_0000003600082009.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=62B30EBBDD362605BDC4A76B7F32CE8F5914B34B868138D203543B6D5486A82D)

1. 点击菜单栏Tools，选择AppAnalyzer进入AppAnalyzer页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/ZPnl2CjSS-KchWDiSihQ1g/en-us_image_0000003600141956.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=F19F4E81792C8FCA0385B14299D7D410C7383F106D3A8CE138A0BB66B0C356EB)
2. 在AppAnalyzer页面，默认选择场景化体检。以页面间转场场景为例，点击"手动性能页面间转场体检"即可进入体检界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/54Li3o6YQkKIqr9F4JDKMA/en-us_image_0000003600201498.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=B60D16C56880863D9A8B2A4621CF683A8BF78697FE3F9967B198A61D8358E41F)
3. 在准备体检时，开发者需要保持手机解锁状态，待被检测应用自动安装并运行后，即表示准备完成。然后操作手机至检测页面，点击开始按钮开始体检。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/1UprEIi0QiawdguzJGqY5w/en-us_image_0000003600082010.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=A82B37A852C18C5F9BD3CF8105CFFF757921F6E207B4BA36D03ECC612D99C160)
4. 等待界面出现"体检中，请操作手机"时，开始操作手机，等待体检工具录制和分析。操作完成后，可以点击结束按钮结束体检。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/gooCZSeVTlyHm-2U3PhT0A/en-us_image_0000003600141957.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0C156745B47AB41C3003AC48508BAF35C02B804FC2AF88FDD749D8443B41199)
5. 等待体检工具生成报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/9uFmm9XQSfSCDNYOR6Q6Dg/en-us_image_0000003600201499.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AC752C6125EFB308F0F67A8C52FF7C90A664D607BDC1181737A185708DD6BB1)
6. 查看检测结果报告，点击展开检测报告中的"页面间转场"，如果体检不为满分100，点击展开体检检测结果，若显示诊断异常（如下图中出现黄色、红色警告），则表示存在页面间转场的性能问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/UiYRSupzSpKhnaSPQ3nj3w/en-us_image_0000003600082011.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D54C03E0718CB28E4ED0BFEC3E6987858A80E0A51C4430D2F9D987AA81AE0E3)
7. 检测存在故障时，开发者可通过点击"可能故障原因"，查看详细测试结果及优化建议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/7cdy4Nt-RW24qEyoUSpTpw/en-us_image_0000003600141958.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=D34E8FD962548138C18FEA3BCF4D6DFE8C289BF3A61E184A45F0C2AB229CB175)

详细使用指导见：

[应用与元服务体检](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer)

应用体检工具集成性能规则见：

[规则体检](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-rules)

## Testing测试报告导入体检工具分析

[DevEco Testing](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deveco-testing)为开发者提供了稳定性、性能、应用基础质量等专项测试服务。通过DevEco Testing进行场景化性能测试，可检测出应用相关场景的性能问题，生成测试报告。为进一步分析定位应用问题，可将Testing测试报告导入至体检工具AppAnalyzer，从而对应用进行本地测试体检与优化。

**图1** Testing测试报告导入体检工具分析流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/1Q5I3mqXQR6x20yJtg13iw/en-us_image_0000003600201500.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=52BA57550DA7FF457A48C93A0ED429FE9F5B0DBFADE4742958655A526070318C)

Testing测试报告导入体检工具分析的过程主要包括以下步骤。

1. **DevEco Testing测试**

   使用DevEco Testing进行场景化性能测试，支持编写测试脚本和自定义测试场景对应用性能进行评估。具体使用方法和指导请见：[场景化性能测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V13/perf-testing-V13#section12324184817324)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/QcW-Ay6PT0yfzTYZfo0b3g/en-us_image_0000003600082012.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4CF6ACE27A0693E6D464DF35FFBA0A3C978548169B846D224E5382F0A1F3559)

   **查看测试结果**

   根据DevEco Testing检测结果，查看是否存在页面间转场等场景不达标的问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/rtZ-olojQbW0zCgORZbZKA/en-us_image_0000003600141959.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=58815D0090C3CD4B23C2A7B6C2F4C0C618410CDE428959BEB9EEE9E41B4D21BC)

   **获取测试报告**

   点击导出IDE体检文件按钮，跳转至报告文件本地路径，获取DevEco Testing体检测试报告。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/xCFIFjWuTm27_HN-oKg4eA/en-us_image_0000003600201501.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=207C3A462D44A9B653A2CE1D4FC8839BD39484713E8828CB08CCAB48A3E8B43C)
2. **体检报告导入AppAnalyzer**

   通过DevEco Testing发现问题后，为深入分析问题，可将获取的体检报告导入体检工具AppAnalyzer进行具体定位和优化。打开DevEco Studio，点击AppAnalyzer图标进入AppAnalyzer页面，随后点击"体检历史"按钮，跳转至历史记录页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/2HCzNLpWRhW4NcsW_R81nQ/en-us_image_0000003600082013.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F8E812B1D97C47C0E8227CFEB4A682DA85B20D23B4F6B019A4A8019B2D9A208)

   点击"导入报告"，即可将Testing测试诊断出的体检文件导入体检工具进行解析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/l6wVTH3YQxSZfFsNh2cHPw/en-us_image_0000003600141960.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0E175AE3A092904B5CB89DB5A608527F7E928D3534AA2F957275390DA6D9AC2)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/7fk2vAqRSqix83R8BkMzAg/en-us_image_0000003600201502.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C141071BD986AAA7C91BF2B3EC7B4DE6923BE658FA6AF8C1A085D13262061FE)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/mWr5xSBYTgy_qC2BLc477w/en-us_image_0000003600082014.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=267411684A7CFB71C72F56C6EC37FEEF8ECE7E466191B81A260080C794F013C8)
   > 说明
   >
   > 检测报告导入前注意事项：
   >
   > 1、请导入和当前工程包名一致的检测报告文件。
   >
   > 2、请确认当前工程代码和被检测应用的版本是否一致。如果不一致，会导致诊断报告源码跳转代码行功能不准确。
   >
   > 3、如果被检测应用为应用市场上架版本，无法获取应用堆栈，会导致某些诊断规则无法执行。
3. **问题分析和修复**

   解析完成后，会生成测试报告和详情报告。通过测试报告，可以定位出性能问题的页面截图、检测指标和检测结果等。

## 附录：工具检查规则项汇总表

静态检测工具

[**表1**]

|规则ID（@规则集/规则）|针对的性能场景|级别|规则描述与参考优化方案链接|
|:-------------------------------------------------------------------|:---------------|:---------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|@performance/sparse-array-check|通用性能场景-ArkTs编程规范|suggestion|建议[避免造成稀疏数组](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-arkts-high-performance#避免造成稀疏数组)。|
|@performance/number-init-check|通用性能场景-ArkTs编程规范|suggestion|该规则将检查[number类型变量避免整型和浮点型混用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-high-performance-programming#number类型变量避免整型和浮点型混用)。|
|@performance/typed-array-check|通用性能场景-ArkTs编程规范|suggestion|[数值数组推荐使用TypedArray](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-high-performance-programming#数值数组推荐使用typedarray)。|
|@performance/hp-arkui-image-async-load|丢帧-通用丢帧|suggestion|建议[并发优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-click-to-click-response-optimization#并发优化)。|
|@performance/hp-arkui-load-on-demand|丢帧-滑动丢帧|warn|建议使用[LazyForEach](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-best-practices-long-list#lazyforeach)。|
|@performance/hp-arkui-remove-container-without-property|丢帧-通用丢帧|suggestion|建议尽量[布局优化指导](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-layout-optimization-guidance)。|
|@performance/hp-performance-no-closures|通用性能场景-ArkTs编程规范|suggestion|建议[函数内部变量尽量使用参数传递](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-arkts-high-performance#函数内部变量尽量使用参数传递)。|
|@performance/hp-arkui-avoid-empty-callback|通用性能场景-ArkUI编程规范|suggestion|[常见冗余操作](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-time-optimization-of-the-main-thread#常见冗余操作)。|
|@performance/hp-arkui-no-state-var-access-in-loop|丢帧-通用丢帧|warn|[在for、while等循环逻辑中频繁读取状态变量导致性能下降](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-state-management-faq-inner-component#在forwhile等循环逻辑中频繁读取状态变量导致性能下降)。|
|@performance/hp-arkui-use-local-var-to-replace-state-var|丢帧-通用丢帧|warn|建议查看[状态管理常见问题](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-state-management-faq)。|
|@performance/hp-arkui-use-row-column-to-replace-flex|丢帧-通用丢帧|suggestion|建议[合理使用布局组件](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-layout-optimization-guidance#合理使用布局组件)。|
|@performance/hp-arkui-combine-same-arg-animateto|丢帧-动效丢帧|warn|建议[参数相同时使用同一个animateTo](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-animation-usage-guide#参数相同时使用同一个animateto)。|
|@performance/hp-arkui-no-func-as-arg-for-reusable-component|丢帧-滑动丢帧|warn|[避免使用函数方法作为复用组件的入参](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-component_reuse#避免使用函数方法作为复用组件的入参)。|
|@performance/hp-arkui-set-cache-count-for-lazyforeach-grid|丢帧-滑动丢帧|suggestion|建议在Grid下使用LazyForEach时[缓存列表项](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-best-practices-long-list#缓存列表项)。|
|@performance/hp-arkui-use-object-link-to-replace-prop|丢帧-通用丢帧|warn|建议[使用@Link/@ObjectLink替代@Prop以减少深拷贝](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-component_reuse#使用linkobjectlink替代prop以减少深拷贝)。|
|@performance/hp-arkui-use-reusable-component|丢帧-滑动丢帧|warn|建议复杂组件的定义，尽量使用[自定义组件复用开发实践](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-component_reuse)。|
|@performance/hp-arkui-use-scale-to-replace-attr-animateto|丢帧-动效丢帧|warn|建议[使用图形变换属性变化组件](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-animation-usage-guide#使用图形变换属性变化组件)。|
|@performance/hp-arkui-use-word-break-to-replace-zero-width-space|通用性能场景-ArkUI编程规范|suggestion|建议[避免使用耗时接口](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-time-optimization-of-the-main-thread#避免使用耗时接口)。|
|@performance/hp-arkui-remove-redundant-nest-container|丢帧-通用丢帧|suggestion|[组件嵌套优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-component-nesting-optimization)。|
|@performance/high-frequency-log-check|通用性能场景-高耗时函数处理|warn|[高频回调场景](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-time-optimization-of-the-main-thread#高频回调场景)。|
|@performance/hp-arkui-use-grid-layout-options|丢帧-通用丢帧|warn|建议[Grid组件加载丢帧优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-improve-grid-performance)。|
|@performance/hp-arkui-avoid-update-auto-state-var-in-aboutToReuse|丢帧-通用丢帧|suggestion|[避免对@Link/@ObjectLink/@Prop等自动更新的状态变量，在aboutToReuse()中重复赋值](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-component_reuse#避免对linkobjectlinkprop等自动更新的状态变量在abouttoreuse中重复赋值)。|
|@performance/hp-arkui-replace-nested-reusable-component-by-builder|丢帧-通用丢帧|warn|建议[优先使用@Builder方法代替自定义组件](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-component-nesting-optimization#优先使用builder方法代替自定义组件)。|
|@performance/hp-arkui-suggest-reuseid-for-if-else-reusable-component|丢帧-滑动丢帧|warn|建议[使用reuseId标记布局发生变化的组件](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-component_reuse#使用reuseid标记布局发生变化的组件)。|
|@performance/hp-arkui-use-onAnimationStart-for-swiper-preload|丢帧-滑动丢帧|warn|建议[提前加载数据](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-swiper-high-performance-development-guide#提前加载数据)。|
|@performance/hp-arkui-no-stringify-in-lazyforeach-key-generator|丢帧-滑动丢帧|warn|[键值生成规则和组件创建规则](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-lazyforeach-optimization#键值生成规则和组件创建规则)。|
|@performance/start-window-icon-check|响应时延-冷启动响应时延|suggestion|[缩短应用进程创建和初始化阶段耗时](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-application-cold-start-optimization#缩短应用进程创建和初始化阶段耗时)。|
|@performance/waterflow-data-preload-check|丢帧-滑动丢帧|suggestion|建议使用[无限滑动](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-waterflow-performance-optimization#无限滑动)。|
|@performance/hp-arkui-use-attributeUpdater-control-refresh-scope|丢帧-通用丢帧|suggestion|建议[使用attributeUpdater实现组件属性的部分刷新](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-component_reuse#使用attributeupdater实现组件属性的部分刷新)。|
|@performance/hp-arkui-use-id-in-get-resource-sync-api|通用性能场景-高耗时函数处理|suggestion|建议[避免使用耗时接口](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-time-optimization-of-the-main-thread#避免使用耗时接口)。|
|@performance/hp-arkui-use-transition-to-replace-animateto|丢帧-动效丢帧|warn|建议[转场动画](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-animation-transition)。|
|@performance/hp-arkui-remove-redundant-state-var|丢帧-通用丢帧|suggestion|建议[学习UI范式状态管理](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-state-management)。|
|@performance/hp-arkui-use-taskpool-for-web-request|完成时延-应用内点击完成时延|warn|建议[使用多线程能力](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-time-optimization-of-the-main-thread#使用多线程能力)。|
|@performance/hp-arkui-remove-unchanged-state-var|丢帧-通用丢帧|suggestion|建议[学习UI范式状态管理](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-state-management)。|
|@performance/hp-arkts-no-use-any-export-current|完成时延-冷启动完成时延|warn|[缩短Application和Ability初始化阶段耗时](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-application-cold-start-optimization#缩短application和ability初始化阶段耗时)。|
|@performance/hp-arkts-no-use-any-export-other|完成时延-冷启动完成时延|warn|[缩短Application和Ability初始化阶段耗时](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-application-cold-start-optimization#缩短application和ability初始化阶段耗时)。|
|@performance/hp-arkui-suggest-cache-avplayer|音视频播放-启播速度|warn|建议[在线短视频流畅切换](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-smooth-switching)。|
|@performance/hp-arkui-suggest-use-effectkit-blur|丢帧-通用丢帧|suggestion|建议[对比动态模糊与静态模糊](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/ui-dynamic-vs-static-blur-examples)。|
|@performance/multiple-associations-state-var-check|丢帧-通用丢帧|suggestion|多个组件关联同一数据时，建议在组件中使用[@Watch装饰器：状态变量更改通知](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-watch)。|
|@performance/foreach-args-check|丢帧-滑动丢帧|warn|建议[渲染性能降低](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-foreach#渲染性能降低)。|
|@performance/constant-property-referencing-check-in-loops|通用性能场景-ArkTs编程规范|suggestion|在循环如需频繁访问某个常量，且该属性引用常量在循环中不会改变，建议提[循环中常量提取，减少属性访问次数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-high-performance-programming#循环中常量提取减少属性访问次数)。|
|@performance/hp-arkui-reduce-pangesture-distance|响应时延-应用内点击响应时延|suggestion|建议[减小拖动识别距离](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-application-latency-optimization-cases#减小拖动识别距离)。|

动态运行工具规则请参阅[规则总览](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-app-analyzer-all-rules)。

