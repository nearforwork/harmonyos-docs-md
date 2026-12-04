# JS内存泄漏问题检测方法

## 使用Snapshot检测虚拟机内存泄漏

### 查看快照详情

1. 创建Snapshot场景调优分析任务，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)。 说明
   > * 在任务分析窗口，可以通过"Ctrl+鼠标滚轮"缩放时间轴，通过"Shift+鼠标滚轮"左右移动时间轴。或使用快捷键W/S放大或缩小时间轴，使用A键/D键可以左右移动时间轴。
   > * 将鼠标悬停在泳道任意位置，可以通过M键添加单点时间标签。
   > * 鼠标框选要关注的时间段，可以通过"Shift+M"添加时间段标签。
   > * 在任务分析窗口，可以通过"Ctrl+,"向前选中单点时间标签，通过"Ctrl+."向后选中单点时间标签。
   > * 在任务分析窗口，可以通过"Ctrl+["向前选中时间段标签，通过"Ctrl+]"向后选中时间段标签。
2. 设置Snapshot泳道。 单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/t-wnFVyzRbSkrbCDLxtRyw/zh-cn_image_0000002370405552.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=228DD2299603E1F28E633DD8CA4540140B7575DE53AF617369DD0EE826D25862)进行泳道的新增和删除，再次单击此按钮可关闭设置并生效。

3. 开始录制后可观察Memory泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/dpADRPMtQli92-Bn8jIStg/zh-cn_image_0000002404045265.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2A3CA3D2850861558F2F4AF181E4D4ED0CDA6D6D52EC141A0EEBA6299D2A9E6)启动一次快照。

   "ArkTS Snapshot"泳道的紫色区块表示一次快照完成。
   > 说明
   > * 在任务录制过程中，单击分析窗口左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/2jst5RQeQK-c6e3oTxaPfw/zh-cn_image_0000002370565436.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FEE88F13FA4C7EDEEB5B5282AC521ECFC7EC6479E0EC0C97862676C74B6F6B1)可启动内存回收机制。
   > * 当方舟虚拟机的调优对象的某个程序/进程占用的部分内存空间在后续的操作中不再被该对象访问时，内存回收机制会自动将这部分空间归还给系统，降低程序错误概率，减少不必要的内存损耗。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/4BRkEU5dSQKvUuP6MM4f1w/zh-cn_image_0000002404125105.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF27F1450EAF9B178434C0DA177D09B1757F09E5A1419825BDD2FC6B22D1BFEB)

在"Statistics"页签中显示当前快照的详细信息：

* Constructor：构造器。
* Distance：从GC Root到这个对象的距离。
* Shallow Size：该对象的实际大小。
* Retained Size：当前对象释放时，总共可以释放的内存大小。
* Native Size：该对象所引用的Native内存大小。
* Retained Native Size：当前对象释放时，总共可以释放的Native内存大小。
* 构造函数名称后的"x数字"，表示该类型对象的数量，可单击折叠按钮展开。
* 单击列表中任一对象，右侧区域会显示从GC roots到这个对象的路径，通过这些路径可以看到该对象的句柄被谁持有，从而方便定位问题产生的原因。
* 带![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/D5Iy5VEGQSaOwKK3-Ckvrw/zh-cn_image_0000002370405556.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=879DD66764F2D9EAA0E2F931F6D8C593FF06B2C4484E5C6EC5B684CAC544C7AF)标识的对象，表示其为全局对象，可以通过全局window对象直接访问。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/EeyKuz9SQAi_W7typtNxDg/zh-cn_image_0000002404045269.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=E87DA73AC38D4DD3F1BA81F972BDEB84F01FBFE1F33CE1C350F78FD677CC4C94)

### 节点属性与引用链

在"Snapshot"的"Statistics"页签和"Comparison"页签中，所有实例对象节点展开后会显示"<fields>"以及"<references>"，这两项节点分别代表该实例对象的属性以及该实例对象的引用链信息。

在"Snapshot"的More区域则展示"Fields"和"References"两个页签，分别代表Detail区域所选择对象的属性以及引用链信息，方便快捷查看所选中对象的属性等详细信息，而不需要跳转至对应对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/5VVT8kmHQjqMinE8WXotwg/zh-cn_image_0000002370565440.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=105496C07C17655D509EC1D5BF56BBAB62B0BFC1D44BEE41F0BF0CE81E20AC77)

### 节点跳转

在"Snapshot"的"Comparison"页签中，查看内存对象、对象属性及其引用链时，若要查看某一对象的详细信息，可以单击该对象所在行行尾的跳转图标跳转至该对象所在的"Statistics"页签并定位至该对象所在的位置，以查看该对象的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/hsFy6kV0Tz-D15ECEbIAGg/zh-cn_image_0000002404125109.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=B673ED5C2030A4F062E4898F46719C0ACC92E7BBF0C659C37D8D1943E9334943)

### 历史节点前进/后退

当在"Comparison"和"Statistics"之间进行节点跳转后，单击详情区域左下角的左右箭头可以前进或者后退至下一个或上一个历史节点，以便快速在多个历史节点之间跳转查看。当箭头为激活状态时，表示前进/后退功能可用，当箭头为灰色状态时则代表无法使用该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/qg2PNDP9Ryi1OiQZj2hg6g/zh-cn_image_0000002370405560.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2F1CB872EB896739968A8C223C11E6FFA78AA86627140CBC4444D20A12BB922)

### 比较快照差异

在"Snapshot"的"Comparison"页签中，以当前选择的快照为base，下拉框选择的快照为Target，即可得到两次快照信息的比较结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/ji5CzLtHQrWxqvhf5NUgNA/zh-cn_image_0000002404045273.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=443709A8624B5B8644102641147ABB00DB72F904B2EA04C589E524F023BE0C6A)在"Snapshot"的"Comparison"页签中，可进行两次快照的差异比较，比较内容包括新增数、删除数、个数增量、分配大小、释放大小、大小增量等等。通过不断对比，可快速分析和定位内存问题的具体位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/14QF7SG_SOGx_iRe7oA4MQ/zh-cn_image_0000002370565444.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=575477104C7891CF8373683F964BD620FEC194AA52699B61F5D6715786FD414A)

### Heap Snapshot离线导入

DevEco Profiler提供Heap Snapshot离线导入能力，可导入一个或多个.heapsnapshot文件。

您可以在DevEco Profiler主界面的"Create Session"区域中，单击"Open File"，导入.heapsnapshot文件。
> 说明
>
> * .heapsnapshot文件为方舟虚拟机堆内存dump生成的原始文件。
> * 导入的单个文件大小不超过150M。
> * 批量导入的文件数量不超过10个。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/1S8xnNboQP2VhD5a_JzQpQ/zh-cn_image_0000002404125113.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B7A2F70EEEE57801C95E5FBA2D65FE939A6FA3F7ACF207B7168EE301A0D1F6A)可以导入与heapsnapshot文件匹配的.jsleaklist文件，展示jsleakwatcher监控采集到的内存泄漏对象。
> 说明
>
> * .jsleaklist文件由JSLeakWatcher内存泄漏检测框架生成。
> * 导入的单个jsleaklist文件大小不超过30M。
> * 导入的jsleaklist文件通过文件中的hash值与已导入的heapsnapshot文件匹配。
> * 可多次导入不同的jsleaklist文件，也可同时导入多个不同的jsleaklist文件，重复导入不会覆盖已导入的匹配上的jsleaklist文件。总的导入匹配成功的文件数量不超过导入的heapsnapshot文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/bvA_rU88RQmYGNsLNry6XQ/zh-cn_image_0000002370405564.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7A7801E87379F9FAD4E0BCCB548620E6668F9D34DBC0142B055E06C0EECFC8A)

## 使用IDE工具检测虚拟机内存泄漏的详细步骤

### 检测步骤

检测内存泄漏问题步骤如下：

1. 在内存泄漏前拍摄快照；
2. 触发内存泄漏操作后，再次拍摄快照；
3. 对比两次快照的数据，可快速找到泄漏对象并做进一步分析；
4. 当有多个对象在比较视图都存在时，可以重复多次步骤2的操作，分别和未进行操作时对比，观察是否有对象出现明显的线性变化趋势，进一步缩小泄漏对象的范围。

### 录制Snapshot模板数据

1. 连接好设备后启动应用，点击应用选择框(下图中①处)选择需要录制的应用，选择Snapshot模板(下图中②处)，点击Create Session或双击Snapshot图标即可创建一个Snapshot的录制模板。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/txS8UQlHRoCloo3tjlna0Q/zh-cn_image_0000002404045277.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6EADC5168017275D05A1038093596D6A2615154EA9CBC02A18252244E3940A3)

2. 创建好模板后，点击三角按钮即开始录制。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/o-UXNnzbQTa7I_VF1pwf3A/zh-cn_image_0000002370565448.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=40BD084BF62244E01B8401A3D94550E65C944D12E7F928D4625E9056144035F1)

3. 待右侧泳道全部显示recording后则表明正在录制中，此时点击下图中方块按钮或者左侧暂停按钮都可结束录制。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/8CysiWlBQaiGSDzAhQZUSA/zh-cn_image_0000002404125117.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=456FF1905422472531640793925262485421FD4C786A1F6B593A3E9286139C6F "点击放大")

4. 拍摄快照：开始录制后，待右侧泳道全部显示recording后点击图中①处拍摄按钮，待②处显示出紫色条块表示快照拍摄完成。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/UD4O0-Q8SAeUCn0vdSW-ZQ/zh-cn_image_0000002370405568.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BEEED9F964CD3953BE0951F6C6B26645F77EEA51F689058F23525B967A2A8CF)

5. 录制完成后可点击下图①处按钮将录制文件导出，而点击下图②处的按钮即可导入之前录制好的导出件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/HBqOcbcDQCu_2qRHa2fazA/zh-cn_image_0000002404045281.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=58908577095A56F7E340BF29BAD3BBA6148370744C1D2BE6A6AB226CDC57EC1F)

### 常见虚拟机内存对象介绍

JSObject

JSObject展开后为内部的各个属性如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/OvJpxmidSNSzatJu_kaQxg/zh-cn_image_0000002370565452.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=053FF038C437EDC37C57444F9B0FE3B4CB6628CB3C020F8F05C89190506936BD)

以下通过具体代码来介绍下实例化对象、声明对象、构造函数间的关系：

```typescript
class People {
  old: number;
  name: string;
  constructor(old: number, name: string) {
    this.old = old;
    this.name = name;
  }
  printOld() {
    console.log("old = ", this.old);
  }
  printName() {
    console.log("name = ", this.name);
  }
};
let p = new People(20, "Tom");
```

采集到的snapshot数据如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/EBvB2y5DQxOo5CShvZcJuA/zh-cn_image_0000002404125125.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DAE6F1696E592AB324BEAF8F23A30F84AA7694AD65E6F1B42CCE3F8A19A9B7E)

92729对象对应的是People，其主要声明了对象的属性和方法。

实例化对象的_proto_属性指向声明时的对象，声明对象里则会有constructor()构造函数。当实例化多个对象时，实例化对象会有多个，但是声明对象和构造函数只有一个。

JSFunction

目前所有JSFunction都在（closure）标签中，展开即可看到所有JSFunction：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/L42sSNmwSnamjPduuPjCDA/zh-cn_image_0000002370405572.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CA562530C606DECA7612DFB0B9920658EAE2820093FD162D097A74DE3FE8E3F)

每个函数展开后为函数内的各个属性：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/cmnuWhYwT2OQf6cz9MHA-w/zh-cn_image_0000002404045285.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=366A7A7004E46FC28D07E366B33E871B572995C7D346535DD660F169D6D89ACC)

其中HomeObject表示父类对象，即该方法属于哪个对象；_proto_表示原型对象；LexicalEnv表示该函数的闭包上下文；name是内置属性访问器，可获取函数名；FunctionExtraInfo表示额外信息，比如一些napi接口会在这里记录函数地址；ProtoOrHClass表示原型或者隐藏类。

如果函数显示为anonymous()，则表示为匿名函数；如果函数显示为JSFunction()，则表示该函数可能为框架层函数，创建函数的时候未设置函数名。对于这两种函数名不可见的情况，可以通过查看其引用来间接确认其名称：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/2TBGeC_CSHOBEyqePVU3JQ/zh-cn_image_0000002370565456.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=96949B977A5720B00773768BAF6643CE173C290CE7182F8F8A8D87527121B5A6)

LexicalEnv

闭包变量上下文；闭包是一个链状结构，如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/aZI4ycCXRvul5o6lrjHMyg/zh-cn_image_0000002404125129.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=35AC50C3A2AEE5742AE3270760AEFE3FC25E7DE1C2AA854C5E166290A09A1E36)

733这个节点本身是一个闭包数组，其中0号元素是调用者（或者再往上的调用者，以此类推）的闭包；1号元素存储的是调试信息；2号及以后的元素存储的就是闭包传递的变量，上例传递了一个变量。

InternalAccessor

内置属性访问器，会有getter和setter方法，通过getter、setter可以获取、设置该属性。

**分析方法**

查看对象名称

对于声明对象，可以通过constructor属性来确定对象名称。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/vkGAly_LRqWne_3mHA5jow/zh-cn_image_0000002370405576.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB34069A0D24D228772B0BCC6DFD93DB1A1A0EC5B5027178A97C362AF6EF2F30)

对于实例化对象，一般没有constructor，则需要展开_proto_属性后查找constructor；

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/mLegaZetStOgmgZDFy9PjQ/zh-cn_image_0000002404045289.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFFE2B616A8F9DBF4F80714D95F26EE57411D07F9872CB68948DA54A7F0B8E12)

若对象里有一些标志性属性，可以通过在代码里搜索属性名称来找到具体是哪个对象。

如果对象间有继承关系，则可以继续展开_proto_：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/eQB3YsmqT7Onhoa9rDqTxg/zh-cn_image_0000002370565460.png?HW-CC-KV=V1&HW-CC-Date=20261130T080537Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD0781BAD07B9405413B6F65AE6EE5FDC77E2E0FC38054F272E21ADF00D83A5B)

如上图则表明Man对象继承自People对象。

