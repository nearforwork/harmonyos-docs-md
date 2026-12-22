# Snapshot模板基本操作

## 功能介绍

针对方舟虚拟机，DevEco Profiler提供了内存快照分析能力，结合Memory实时占用情况，分析不同时刻的方舟虚拟机内存对象占用情况及差异。

Snapshot模板支持的泳道包括：Memory、ArkTS Snapshot。本文介绍ArkTS Snapshot泳道，Memory泳道的详细信息请参考[Allocation分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations-memory#li6600547121414)。

## 约束与限制

由于隐私安全政策，已上架应用市场的应用不支持使用Snapshot分析模板。
> 说明
>
> 任务分析前，需创建Snapshot分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)，或在[会话区](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-session)选择**Open File**，导入历史数据。

## 查看快照详情

1. 单击**ArkTS Snapshot** 泳道的**options**下拉列表，可以设置是否需要抓取基础类型number的数据。默认不抓取。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/bsZz_lNrRBea966S8h-CPQ/zh-cn_image_0000002810590978.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=14FE7D8A94D6928B8A53E7B2123F99122EA930AFBBD9389D446B9E795F69C957)

2. 开始录制后观察**Memory** 泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/MOMyojWuSnGxg_K0QUbrpw/zh-cn_image_0000002838710861.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5513490D6039D4C3C71D8EC19FE178062F542B2B23342C9C6ABF9F98045AA917 "单击放大")启动一次快照，一次快照完成后会在**ArkTS Snapshot**泳道出现紫色区块。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/_kx0lOiFRn6O7hrYQPTh0g/zh-cn_image_0000002838590877.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=A63BCD4167E89A0C295B56A2E439DA21FB22BDF7FD7AC0B3A36EC72DA8CB6819 "单击放大")

   点选ArkTS Snapshot泳道的紫色区块，**Statistics**区域显示当前快照的详细信息：
   * Constructor：构造器。
   * Count：该对象的数量。
   * Distance：从GC Root到这个对象的距离。
   * Shallow Size：该对象的实际大小。
   * Retained Size：当前对象释放时，总共可以释放的内存大小。
   * Native Size：该对象所引用的Native内存大小。
   * Retained Native Size：当前对象释放时，总共可以释放的Native内存大小。
   * 带![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/hEGAeaMzQF2SFGGTlr2GcQ/zh-cn_image_0000002810430916.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=41F952A2C7D5E1D4FF6A578C7B20BC31E0D77A3EB1DCDF48BF20058100D14878 "单击放大")标识的对象，表示其为全局对象，可以通过全局window对象直接访问。

   > 说明
   > * 在任务录制过程中，单击分析窗口左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/YvfthGNuS82r-hShJoJv2g/zh-cn_image_0000002838590871.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=521DB07719020DF0D7C8929FAD84AB42B3EBB8D29D7503C23F29D7DD5A28F416 "单击放大")可启动内存回收机制。
   > * 当方舟虚拟机的调优对象的某个程序/进程占用的部分内存空间在后续操作中不再被该对象访问时，内存回收机制会自动将这部分空间归还给系统，降低程序错误概率，减少不必要的内存损耗。

## 比较快照差异

在**ArkTS Snapshot** 泳道的**Comparison** 区域，点击任一快照作为base，在**CompareTo**下拉框选择的快照作为Target，即可得到两次快照信息的比较结果。比较内容包括新增数、删除数、个数增量、分配大小、释放大小、大小增量等等。通过不断对比，可快速分析和定位内存问题的具体位置。

从26.0.1版本开始，**Comparison** 区域中**Size Delta(Allocate/Free)** 列名称变更为**Shallow Size Delta(Allocate/Free)** ，以及新增**Retained Size Delta(Allocate/Free)**列，用于分析持有内存的大小增量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/y-chk_i3RhyxffgpKnCXNQ/zh-cn_image_0000002838590865.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=245FF0B65178E3E22CC0595A77496EBFB9AFDEB0D892818ED906B84CC3C39041 "单击放大")

## 应用对象名称解析

方舟系统目前有方舟应用对象、系统内部框架对象、其他JS对象三类对象，从DevEco Studio 6.0.0 Beta1版本开始， **ArkTS Snapshot**泳道支持对应用对象类的名称进行解析，帮助开发者快速定位问题所在的源码位置，从而提升问题定位效率。

1. 系统内部框架对象：用于描述HarmonyOS操作系统底层框架的核心对象，提供基础系统能力。为方便开发者查看，当前在Statistics中此类对象均归类到（framework）构造器节点下。此类对象均以_GLOBAL开头。
2. 方舟应用对象：用于表示HarmonyOS应用中的具体组件、模块或资源。方舟应用对象需按照以下格式命名展示：

   ```screen
   com.example.app/MainModule@1.0.0/src/main/ets/MainPage.ets#MainPage(line: 10)[MainModule] //格式为BundleName/SelfModule@Version/FilePath/File#Class(line: xx)[RefModule]
   ```

3. 其他JS对象：用于描述方舟运行时中与JavaScript引擎相关的对象，提供JS语言层面的基础能力。例如：JSArray、JSSharedObject等。

在 Snapshot分析模板中，支持在Attributes页签点击方舟应用对象名称查看当前所选方舟应用对象的解析结果，便于确认问题出现的位置。各参数含义如下：

* Module：模块信息。
* Class：属性名称。
* Path：编译后的源码路径。支持通过点击属性名称旁边的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/WrhjdFLpSwWqxisWg-umgA/zh-cn_image_0000002810430970.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=4740FC300C794C00F49BDD8D7C2A68C0F8F0BEDF2EB3E205D5F3EE387A181E61)图标直接跳转至工程中的代码位置，方便开发者快速调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/-ChEqfGmR5CteS6GPZXjrg/zh-cn_image_0000002810590924.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=34D96ADECE80C71DB886C3A28E4F2294F7081BABE9656D7E77AEF64E6FCF4411 "单击放大")

若应用编译模式是release，且启用了源码混淆，方舟应用对象将展示混淆后的数据。支持在Attributes页签查看当前所选应用对象的源码信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/QpSkf1PhQLSvB5cMCTtrjA/zh-cn_image_0000002838590885.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0B020C4CD4BD5517C3A9B254403D3BCF351A094B107DBA691A53D956FA42007 "单击放大")
> 说明
>
> * 确保工程代码路径与解析信息匹配，否则跳转可能失败。
> * 系统内部框架对象（framework）仅提供基本信息，不支持跳转。
> * 对象名称后的line=0时表示无效行号，不支持跳转。

## 查看节点属性和引用链

在**ArkTS Snapshot** 泳道的**Statistics** 区域和**Comparison** 区域中，展开所有实例对象节点，可看到**fields** 和**references** ，分别表示该实例对象的属性和该实例对象的引用链信息，或者点击实例对象，在右侧**More**区域中查找Fields和References。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/ovlwC3uBSQKtlBlWLX3reg/zh-cn_image_0000002810430990.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=A31B71E2CEB7289162F02CDF1F57B524E9FB43E4DB24CE5D886081EAC9F4B363 "单击放大")

## 节点跳转

在**ArkTS Snapshot** 泳道的**Comparison** 区域中，查看内存对象、对象属性及其引用链时，若要查看某一对象的详细信息，可以单击该对象所在行行尾的跳转图标跳转至该对象所在的**Statistics**区域并定位至该对象所在的位置，以查看该对象的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/yiswBlFaTJWmGwwN_H4CCA/zh-cn_image_0000002838710855.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=519D971F068B3BAEB05E1FE5DFA67E5DCAC9A75E4A1F0C3C45C87F2A1DFA6E9C "单击放大")

## 历史节点前进和后退

当在ArkTS Snapshot泳道的**Comparison** 和**Statistics**之间进行节点跳转后，单击详情区域左下角的左右箭头可以前进或者后退至下一个或上一个历史节点，以便快速在多个历史节点之间跳转查看。当箭头为激活状态时，表示前进/后退功能可用，当箭头为灰色状态时则代表无法使用该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/PnysoFPSSKeX0xqkAef-LQ/zh-cn_image_0000002838590823.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=885960307FBE18B8E4A67A923F618F7003D9BF6433364645F42B2DC2F6BF3542 "单击放大")

## 获取节点支配树

从26.0.0版本开始**，ArkTS** **Snapshot** 泳道支持一键获取节点支配树，系统会以GC Roots为根节点构建内存对象的支配树。选中一个实例结点后，在右侧**Dominator Path** **s**页签查看支配树。

在支配树结构中，若到达目标对象的任何路径都必须经过某节点，则该节点即为其支配者。通过展示从GC Roots到目标实例在支配树上的支配链，系统能够剥离错综复杂的冗余与交叉引用，直接定位到内存泄漏的支配者。断开路径上的支配者即可释放关联内存，从而更精准、高效地解决内存泄漏问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/6ej3WcLuSIqyJRkiPmJ15Q/zh-cn_image_0000002838590853.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F038B7033A054C0206624DD24306DE6EFB573EB6039D22C7751DF01F5E47FFA4 "单击放大")

## 引用链向最小引用距离展开

**ArkTS** **Snapshot**泳道支持一键向引用链最小的引用距离方向展开。系统会计算从GC Roots垃圾收集器根到选定实例对象的最短路径（最短路径是指Distance逐渐-1的路径，最终抵达Distance = 1的节点），通过最短路径，能够清晰地看到该对象的句柄被哪些对象持有，快速定位问题产生的根源。

### DevEco Studio 6.1.0 Beta2及以上版本

选择一个实例节点，系统会计算从GC Roots到选定对象的最短路径，并在右侧**Shortest Paths**页签展示。

从26.0.0版本开始，点击**Shortest Paths** 页签左侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/l7G_w5A_ShqKHKAJ0KqOyg/zh-cn_image_0000002810430946.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF6D9BCD970223575378F68ABEAAFF85F21D09A6B51391A686BD4201871AAD32 "单击放大")按钮，可将页签中的数据导出到本地进行保存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/5WKEfBs0TJy_ZTRAs1gfzw/zh-cn_image_0000002810590968.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E85E2EADEE8506D0768E9195B048A9421218486A76E3F7DC0BB5F6AB635EF60 "单击放大")

从26.0.0版本开始，若应用编译模式为release，且启用了源码混淆，**Constructor** 将展示混淆后的源码路径。若调试应用工程存在对应的nameCache文件，点击**Show SourceClassName**按钮，即可显示混淆前的源码路径，否则需要导入调试应用对应的nameCache文件后再点击按钮。

此外，若调试应用工程存在对应的SourceMap文件，点击源码路径旁边的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/MYZrFBwFQOmaVmHM8Q_UGA/zh-cn_image_0000002838590819.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=99DF74DE0A2962D4019009A846569E90E7D72F838D184C325041BEB05E75A747)图标，可直接跳转至工程中的代码位置，方便开发者快速调试，否则需要导入调试应用对应的SourceMap文件后再点击按钮跳转到源码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/oZKNw4IPRT-qVktklQkHkQ/zh-cn_image_0000002810590930.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C033C925E99696189E036BA15C49F6445782A343B2B7BEC8B769E743A6311BE "单击放大")

### DevEco Studio 6.1.0 Beta2以下版本

选择一个实例节点，底部搜索栏的Path to GC Root按钮呈可点击状态。点击该按钮选择搜索模式并确认，系统会计算从GC Roots到选定对象的最短路径，并在右侧Shortest Paths页签展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/REyJ76ifQZql1kwuSX3dbA/zh-cn_image_0000002838710901.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=16A9E5412FCF9F7738321E035A9EBB435D79D287F12654722E2A96E8B1387DEF "单击放大")

目前支持单根路径搜索、指定数量的根路径搜索和展示所有根路径三种搜索模式，默认为单根搜索。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/ySmc1CTDR2echm6684F52Q/zh-cn_image_0000002838710843.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=B421DC5926675E687F1ADAF98F1C7636C20CF9AF4670F10237A336476F2F3EA0 "单击放大")

设置完搜索模式后点击OK，右侧more区域会自动跳转至Shortest Paths页面展示搜索结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/1BYzyx_SR_GBcVC7-KiTAA/zh-cn_image_0000002838590895.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F5E9A8EE1B7E1AAB41EDA171736C60A3F9A57D0B1F2DB97BEFC61595605C81 "单击放大")

## 合并展示最小引用距离

从DevEco Studio 6.1.1 Beta1版本开始，在**ArkTS Snapshot** 泳道的**Statistics** 区域中，选中一个构造器或实例结点，点击底部搜索栏的**References** 按钮并确认，在右侧**Merged Incoming References**页签可查看该节点构造器下的所有实例到GC Roots的最短路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/aJWwepCeQuO0JG5t3d0bxA/zh-cn_image_0000002810430922.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EBE4A2F344A55608AB9D6D7E2F40741712276641DFB72B2C4DC9E442636008F "单击放大")

从26.0.1版本开始，在**ArkTS Snapshot** 泳道的**Statistics** 区域中，选择一个构造器或者按住鼠标左键拖选（或使用快捷键Ctrl+Click，macOS中为Command+Click）多个构造器后，点击底部搜索栏的**References** 按钮并确认，在右侧**Merged Shortest Paths**页签可查看构造器下的所有实例到GC Roots的最短路径，或者切换方向查看GC Roots到构造器下所有实例的最短路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/j5U8wk3bTO-LpPeASDamDQ/zh-cn_image_0000002810430912.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A9F9E9E1D0C014623623E55D38B81CCF093313DCB6D88F6E28DDCDAF1A5BFE "单击放大")

## 聚类展示构造器或对象

### 26.0.1及以上版本

**ArkTS Snapshot** 泳道的**Statistics** 区域和**Comparison**区域支持的聚类规则、构造器或对象如下。

**当前支持的构造器类型包括**：所有构造器节点（GlobalEnv、GlobalObject、HiddenClass(NonMovable)、SourceTextModule、Promise、PromiseRecord、PromiseCapability、(handle)除外）。其中，(handle)中的LocalHandleRoot、GlobalHandleRoot对象支持聚类展示。

**当前支持的聚类规则包括**：Merge Shortest Paths、Merge Same Property、Merge Same Property and Shortest Paths、Merge Same Name、Merge Native List、Merge Same Name and Native List。

* Merge Shortest Paths：最短引用链聚类。以对象到GC Roots的最短引用链进行聚类展示，用"->"拼接。
* Merge Same Property：属性聚类。
  * JSArray：以"属性名"进行聚类展示，用","拼接。
  * Proxy：以属性"target"的值进行聚类展示，用","拼接。
  * PromiseReaction：以属性"handler"的值进行聚类展示，用","拼接。
  * 其他支持该聚类规则的构造器：以"属性名 :: 属性值"进行聚类展示，用","拼接。
* Merge Same Property and Shortest Paths：属性+最短引用链聚类。属性聚类后与最短引用链聚类后，用"|"拼接。
* Merge Same Name：名称聚类。
  * LocalHandleRoot、GlobalHandleRoot：该节点下fields的显示规则为"序号 :: 属性名称"，将fields下相同名称的属性进行聚类展示。
  * 其他支持该聚类规则的构造器：将相同名称的实例进行聚类展示。
* Merge Native List：原生列表聚类。将右侧Native List区域的实例对象Native堆栈信息进行聚类展示。
  * 若无Native List区域或Native List区域无数据，以"NoNativeCallTree"进行聚类展示。
  * 若Native List区域均为系统代码，以"全部调用栈"进行聚类展示，用"->"拼接。
  * 若Native List区域包含开发者自定义代码与系统代码，以"开发者自定义代码"进行聚类展示，用"->"拼接。
* Merge Same Name and Native List：名称+原生列表聚类。名称聚类后与原生列表聚类后用"|"拼接。

构造器或对象适用的聚类规则如下：

|构造器或对象|支持的聚类规则|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------|
|所有构造器节点 （GlobalEnv、GlobalObject、HiddenClass(NonMovable)、SourceTextModule、Promise、PromiseRecord、PromiseCapability、(handle)、(string)、(closure)、(framework)、(array)除外）|Merge Shortest Paths、Merge Same Property、Merge Same Property and Shortest Paths|
|(string)|Merge Shortest Paths|
|(closure)、(framework)、(array)|Merge Shortest Paths、Merge Same Property、Merge Same Property and Shortest Paths、Merge Same Name|
|LocalHandleRoot、GlobalHandleRoot|Merge Same Name、Merge Native List、Merge Same Name and Native List|

对于不支持聚类的构造器节点，具体原因如下：

|构造器节点|不支持聚类的原因|
|:--------------------------------------|:------------------------------------------------|
|GlobalEnv、GlobalObject|虚拟机唯一对象，无需聚类。|
|HiddenClass(NonMovable)|虚拟机内部创建，与对象存放地址有关，开发者无需关注，无需聚类。|
|SourceTextModule|系统侧创建用于管理模块级对象的，每个SourceTextModule对应一个ts文件，已自动聚类。|
|Promise、PromiseRecord、PromiseCapability|异步任务创建时的内部使用对象，开发者无需关注，请参考PromiseReaction聚类结果。|
|(handle)|节点中的对象固定有四个，无需再做聚类。|

> 说明
>
> 对于LocalHandleRoot和GlobalHandleRoot对象，不同模板支持的聚类规则有所差异，具体为：
>
> * [Allocation模板](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations)支持Merge Same Name、Merge Native List、Merge Same Name and Native List三种聚类规则。
> * Snapshot模板和[Commemory模板](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-commemory)仅支持Merge Same Name一种聚类规则。

在Statistics区域或Comparison区域选择构造器或对象后，底部搜索栏按钮呈可点击状态。点击该按钮并配置聚类规则，展开构造器时将按规则展示，以Statistics区域为例。
> 说明
>
> Comparison区域进行聚类时，不单独区分New和Delete对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/tsfZYwZuSrCwkq84TUO96g/zh-cn_image_0000002838710911.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=78BB7ED3BF6ACAB8CA39602EF25ADDC58F37DF0BDE1BBD26CC15E53228DB177D "单击放大")

选择不支持聚类的构造器节点时，鼠标放在底部按钮旁的问号图标上，会有提示词弹出，提示不支持聚类的原因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/ucn--0mITJ2Z7Cxk2tocvg/zh-cn_image_0000002838590821.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A242C5C317DCADE19D711473262CF3C2FC9572DAF8BB8EEDBC45294D4027559 "单击放大")

### 26.0.0版本

从26.0.0版本开始，**ArkTS Snapshot** 泳道的**Statistics**区域支持按不同聚类规则展示构造器或对象。

当前支持的构造器类型包括：JSObject、JSSharedObject、JSArray、Proxy和 (string)，对象类型包括：LocalHandleRoot、GlobalHandleRoot。

当前支持的聚类规则包括：Merge Shortest Paths、Merge Same Property、Merge Same Property and Shortest Paths、ClassName、NativeList、Merge ClassName and NativeList。

* Merge Shortest Paths：最短引用链聚类。以对象到GC Roots的最短引用链进行聚类展示，用"->"拼接。
* Merge Same Property：属性聚类。
  * JSObject、JSSharedObject：以"属性名 :: 属性值"进行聚类展示，用","拼接。
  * JSArray：以"属性名"进行聚类展示，用","拼接。
  * Proxy：以属性"target"的值进行聚类展示，用","拼接。
* Merge Same Property and Shortest Paths：属性+最短引用链聚类。属性聚类后与最短引用链聚类后，用"|"拼接。
* ClassName：类名聚类。将fields下相同的属性名进行聚类展示。
* NativeList：原生列表聚类。将右侧Native List区域的实例对象Native堆栈信息进行聚类展示。
  * 若无Native List区域或Native List区域无数据，以"NoNativeCallTree"进行聚类展示。
  * 若Native List区域均为系统代码，以"全部调用栈"进行聚类展示，用"->"拼接。
  * 若Native List区域包含开发者自定义代码与系统代码，以"开发者自定义代码"进行聚类展示，用"->"拼接。
* Merge ClassName and NativeList：类名+原生列表聚类。类名聚类后与原生列表聚类后用"|"拼接。

构造器或对象适用的聚类规则如下：

|构造器或对象|支持的聚类规则|
|:---------------|:------------------------------------------------------------------------------|
|JSObject|Merge Shortest Paths、Merge Same Property、Merge Same Property and Shortest Paths|
|JSSharedObject|Merge Shortest Paths、Merge Same Property、Merge Same Property and Shortest Paths|
|JSArray|Merge Shortest Paths、Merge Same Property、Merge Same Property and Shortest Paths|
|Proxy|Merge Shortest Paths、Merge Same Property、Merge Same Property and Shortest Paths|
|(string)|Merge Shortest Paths|
|LocalHandleRoot|ClassName、NativeList、Merge ClassName and NativeList|
|GlobalHandleRoot|ClassName、NativeList、Merge ClassName and NativeList|

> 说明
>
> 对于LocalHandleRoot和GlobalHandleRoot对象，不同模板支持的聚类规则有所差异，具体为：
>
> * [Allocation模板](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations)支持ClassName、NativeList、Merge ClassName and NativeList三种聚类规则。
> * Snapshot模板和[Commemory模板](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-commemory)仅支持ClassName一种聚类规则。

选择构造器或对象后，底部搜索栏按钮呈可点击状态。点击该按钮并配置聚类规则，展开构造器时将按规则展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/3SSCYRpXQzWx2MlGBzbYRA/zh-cn_image_0000002838710863.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C5B14D3E9E8BB2AD2C5895852BBF12727D611FB03540EDB9D971563B2141F54 "单击放大")

## 引用链可视化

从DevEco Studio 6.0.0 Beta1版本开始，**ArkTS** **Snapshot**泳道支持将所有引用链以图表形式展示。系统会计算该节点周边的引用节点，并以关系图的形式清晰展示该对象的引用关系，便于定位问题产生的根源。

选择一个实例结点或reference引用关系节点后，底部搜索栏的**Visualization**按钮呈可点击状态。点击该按钮，配置搜索模式后，系统会计算该节点周边的引用节点，并跳转到Graph页签进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/7_eyziiRSSiuxsVf4afovA/zh-cn_image_0000002810590944.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=51C3320C26593136E3F27A591E5B23EB585E1A991A9BE8E53D98D71A2327FE77 "单击放大")

目前支持最多展示30个周边节点，默认展示20个。当前支持以下两种优先级的引用链展开方式：

* Retained Size：按照Retained Size从大到小展示周边节点。
* Distance：按照Distance从小到大展示周边节点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/KlQZlG95RYWGdMdrkqnTjA/zh-cn_image_0000002810430980.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=43C14D914400A3DFFA9A4698CD004E9FC1BACF8F1C6567EBB74E49CE836573AF "单击放大")

设置完搜索模式后点击OK，底部页签会自动跳转至Graph页面展示搜索结果，红色标示的是中心节点，线段展示连接的两个节点之间的引用关系。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/zfqZAAQAQNmEIFczhD3kNw/zh-cn_image_0000002810590938.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF52DECB95BBC6C86EECD3427598BA479FC60A31EF61763DFF88037C4E4DF188 "单击放大")

支持选中节点，右侧的More区域将展示该节点的详细信息，包括Fields、References、Dominator Paths和Shortest Paths页签。当鼠标悬浮在图形上的节点或线段时，悬浮框将展示对应的详细信息。图形区域支持拖动查看，使用Ctrl+鼠标滚轮可对图形进行缩放。

当在节点点击右键，展示的菜单列表包括以下选项：

* **Show More References**：展示当前节点更多的引用链。配置搜索模式后，重新生成以该节点为中心的引用链图形。
* **Show Path to GC Root**：展示当前节点到GC Root的路径。选择搜索模式后，重新生成以该节点为中心到GC Root的引用链图形。
* **Redraw with this node**：以该节点为中心重绘。
* **Reveal in Statistics**：在Statistics页面中显示该节点。
* **Clear Diagram**：清空当前图表中的所有内容。且清空底部栏的激活状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/M08UbxtqQcSGGAI2Hz4Ltg/zh-cn_image_0000002810430952.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D8B56E143B2AA4CF77146E9D975F6DD66ED08A8BB3797FB909865779C1265EF "单击放大")

点击**Show More References** 、**Show Path to GC Root** 和**Redraw with this node**选项后，单击详情区域左下角的左右箭头，可以前进或者后退至下一个或上一个历史图形，以便在多个（最多三个）可视化图形之间跳转查看。当箭头为激活状态时，表示可用，当箭头为灰色状态时则代表无法使用该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/XIPp3F0fSxuvoQb-594ikA/zh-cn_image_0000002838590859.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FA8D857DD09B5F9A98C688CABA08DF9DAC491ACD2AABF3AF7A7E8EE9DD6D210 "单击放大")

## 搜索内存对象

**ArkTS** **Snapshot** 泳道的**Statistics** 区域和**Comparison**区域支持按对象名称搜索内存对象，在底部搜索框中输入对象名称即可进行模糊查询。

从26.0.0版本开始，**Statistics**区域底部搜索框支持通过对象id精确定位目标对象，格式为：@id。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/NJ08zv7WQeO3TzOKyXBHbQ/zh-cn_image_0000002838590835.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F32C0B5BBA972E12974828FC43F05B1B7C6ED36A610E8DD93C3AC14C11ABA47B "单击放大")

## 离线导入内存快照文件

26.0.0及以上版本，支持单独导入一个或多个.rawheap文件，同时工具会自动导入匹配的.jsleaklist文件，若匹配的.jsleaklist文件不存在，则导入失败；支持导入一个或多个.jsleaklist文件后，工具自动导入匹配的.rawheap文件；也支持先导入一个或多个.heapsnapshot或.rawheap文件，再手动导入匹配的.jsleaklist文件。

26.0.0以下版本，支持先导入一个或多个.heapsnapshot或.rawheap文件，再手动导入匹配的.jsleaklist文件。
> 说明
>
> * 导入文件时，选择的 .rawheap 文件与匹配的 .jsleaklist 文件需位于同一文件夹下。
> * 单个.heapsnapshot和.rawheap文件大小不超过1.5G，单个.jsleaklist文件大小不超过30M。
> * 批量导入的文件数量不超过10个。
> * 支持同时导入.rawheap和.jsleaklist文件。
> * [JSLeakWatcher](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-js-leak-watcher)生成的文件中，.rawheap文件和.jsleaklist文件的文件名相同，则认为是匹配的。.jsleaklist文件与.heapsnapshot文件通过文件中的hash值匹配。

1. 在DevEco Profiler主界面的Create Session区域中，单击**Open File**，导入.heapsnapshot、.rawheap或.jsleaklist文件。
2. 离线导入文件成功后，在**Leaks**区域展示JSLeakWatcher监控采集到的内存泄漏对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/Te9HiBUPTveslsZ6E8qkvQ/zh-cn_image_0000002810430910.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0403FA6730C445F842919D2F10DC16300DE2F388DC4E9EA86DA7EFDF87DB00AF "单击放大")

## 解析内存对象

从DevEco Studio 6.1.0 Beta2开始，DevEco Profiler支持导入[代码混淆产物nameCache](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-exception-stack-parsing-principle#section19215122372720)文件和[ArkTS调试产物sourceMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-exception-stack-parsing-principle#section666114451518)文件，还原文件名称和文件路径。以nameCache文件为例。

文件导入前，Class为y10。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/RvX6JpssQ_agI0Bc3f9_hQ/zh-cn_image_0000002810430958.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=79F81319C69461554CB2EA7C9E7173B01F5B96C8E6CCA9513FA9B389B8EF47B1 "单击放大")

点击工具栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/ThdIjoLRREKUNfLX586TxQ/zh-cn_image_0000002810430964.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE9A8DD1DEDB9FA56EB31C6FF248480A5FB590A6D8E391E932968D7AAB52F168)按钮，导入nameCache文件，Class显示为文件名称TestLaunchPage。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/jMeIZnu5Q4WnyRf98gcwIA/zh-cn_image_0000002810590934.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=88869E6F0535DA8EAAF68F033C5B364EF297E21882A481E6D44E2EB32ED04039 "单击放大")

