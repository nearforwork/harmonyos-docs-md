# JS内存泄漏问题检测方法

## 使用Snapshot检测虚拟机内存泄漏

### 查看快照详情

1. 创建Snapshot场景调优分析任务，操作方法可参考[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)。 说明
   > * 在任务分析窗口，可以通过"Ctrl+鼠标滚轮"缩放时间轴，通过"Shift+鼠标滚轮"左右移动时间轴。或使用快捷键W/S放大或缩小时间轴，使用A键/D键可以左右移动时间轴。
   > * 将鼠标悬停在泳道任意位置，可以通过M键添加单点时间标签。
   > * 鼠标框选要关注的时间段，可以通过"Shift+M"添加时间段标签。
   > * 在任务分析窗口，可以通过"Ctrl+,"向前选中单点时间标签，通过"Ctrl+."向后选中单点时间标签。
   > * 在任务分析窗口，可以通过"Ctrl+["向前选中时间段标签，通过"Ctrl+]"向后选中时间段标签。
2. 设置Snapshot泳道。 单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/SQuzG2hjSnOFhzN-gQmy3Q/zh-cn_image_0000002829084835.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=95CDE0DDAE9D606A120760F6EEE7E0E354207AB3024AB1D7F4B8435A2976286A)进行泳道的新增和删除，再次单击此按钮可关闭设置并生效。

3. 开始录制后可观察Memory泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/NrgyID_GRLqFD6bTKpL64Q/zh-cn_image_0000002829084831.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA5F3F1CC4EFA8DDCAB6022AC7D2C46F39A1E0775EFBDEE3B1C1A611D6F705E0)启动一次快照。

   "ArkTS Snapshot"泳道的紫色区块表示一次快照完成。
   > 说明
   > * 在任务录制过程中，单击分析窗口左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/xBAoLwhBR1iu_1aIvbaiRg/zh-cn_image_0000002829084829.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=9594C3590C9A21873931DC4D8274FB7334F6B8C5BD8254AE5531E1446BC4A976)可启动内存回收机制。
   > * 当方舟虚拟机的调优对象的某个程序/进程占用的部分内存空间在后续的操作中不再被该对象访问时，内存回收机制会自动将这部分空间归还给系统，降低程序错误概率，减少不必要的内存损耗。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/T1b25Nd4RLSWFvGBFy74_A/zh-cn_image_0000002829084833.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3D32A18D4BE4911F83E81AAB96AAAB604556233FDC788F7930069DBE5530524)

在"Statistics"页签中显示当前快照的详细信息：

* Constructor：构造器。
* Distance：从GC Root到这个对象的距离。
* Shallow Size：该对象的实际大小。
* Retained Size：当前对象释放时，总共可以释放的内存大小。
* Native Size：该对象所引用的Native内存大小。
* Retained Native Size：当前对象释放时，总共可以释放的Native内存大小。
* 构造函数名称后的"x数字"，表示该类型对象的数量，可单击折叠按钮展开。
* 单击列表中任一对象，右侧区域会显示从GC roots到这个对象的路径，通过这些路径可以看到该对象的句柄被谁持有，从而方便定位问题产生的原因。
* 带![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/-TWxIfDDQb2EifK7NIu7Lg/zh-cn_image_0000002829084849.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=3283BAD77E53679C17423D3B711BFDF5ECB6367E754FDDAD90D1F91B952AFEEA)标识的对象，表示其为全局对象，可以通过全局window对象直接访问。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/kehQ7MxdQLySCje00rR99g/zh-cn_image_0000002800524972.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=346F2616DA1DA8BDFCBEA0CEE87DD7BFF877176A0429CDD0A23AD32555AD152A)

### 节点属性与引用链

在"Snapshot"的"Statistics"页签和"Comparison"页签中，所有实例对象节点展开后会显示"<fields>"以及"<references>"，这两项节点分别代表该实例对象的属性以及该实例对象的引用链信息。

在"Snapshot"的More区域则展示"Fields"和"References"两个页签，分别代表Detail区域所选择对象的属性以及引用链信息，方便快捷查看所选中对象的属性等详细信息，而不需要跳转至对应对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/1tlWzrx4QkqmM9VlZPeGJw/zh-cn_image_0000002800524978.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=796B30B63CE777AA5F899F0EA0F06F60A5E6CA7C140B6BE0F48DCC3ECAFEC911)

### 节点跳转

在"Snapshot"的"Comparison"页签中，查看内存对象、对象属性及其引用链时，若要查看某一对象的详细信息，可以单击该对象所在行行尾的跳转图标跳转至该对象所在的"Statistics"页签并定位至该对象所在的位置，以查看该对象的详细信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/r4YOZV6YTvaDEPDQAvCJCA/zh-cn_image_0000002829204783.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EE3CF77DDDEF35D6DB685F328B9A5566D77F738C6D1BE6501563678A8C8BCCF)

### 历史节点前进/后退

当在"Comparison"和"Statistics"之间进行节点跳转后，单击详情区域左下角的左右箭头可以前进或者后退至下一个或上一个历史节点，以便快速在多个历史节点之间跳转查看。当箭头为激活状态时，表示前进/后退功能可用，当箭头为灰色状态时则代表无法使用该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/ysMKUfb7TNqj3GmDk3MEJg/zh-cn_image_0000002829204771.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=DADA837B8E14510C4BC7BA096F3182542A0A8F85BEA5BA9511AEF4EE9C69E27D)

### 比较快照差异

在"Snapshot"的"Comparison"页签中，以当前选择的快照为base，下拉框选择的快照为Target，即可得到两次快照信息的比较结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/0pk-TkHSRy2AltBWrNyRPQ/zh-cn_image_0000002829204789.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=735DDC99A05BD062F8A0EE920E7927D49638FCB8A10859BDB9CFED77A3A69EC6)在"Snapshot"的"Comparison"页签中，可进行两次快照的差异比较，比较内容包括新增数、删除数、个数增量、分配大小、释放大小、大小增量等等。通过不断对比，可快速分析和定位内存问题的具体位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/loJLu1EyQl-IXpkmPgAXYA/zh-cn_image_0000002829204787.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5353208AE4B55F7B5065F08019DA184F90F542D4D90D7101DA2FD7F9780E7DF)

### Heap Snapshot离线导入

DevEco Profiler提供Heap Snapshot离线导入能力，可导入一个或多个.heapsnapshot文件。

您可以在DevEco Profiler主界面的"Create Session"区域中，单击"Open File"，导入.heapsnapshot文件。
> 说明
>
> * .heapsnapshot文件为方舟虚拟机堆内存dump生成的原始文件。
> * 导入的单个文件大小不超过150M。
> * 批量导入的文件数量不超过10个。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/9Xw508SaQ5mjMhEUspnBWw/zh-cn_image_0000002800684934.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBEF0818559C96815E4F855B998ED40B2BB614F82B01F43ACEA94EEC67CF973D)可以导入与heapsnapshot文件匹配的.jsleaklist文件，展示jsleakwatcher监控采集到的内存泄漏对象。
> 说明
>
> * .jsleaklist文件由JSLeakWatcher内存泄漏检测框架生成。
> * 导入的单个jsleaklist文件大小不超过30M。
> * 导入的jsleaklist文件通过文件中的hash值与已导入的heapsnapshot文件匹配。
> * 可多次导入不同的jsleaklist文件，也可同时导入多个不同的jsleaklist文件，重复导入不会覆盖已导入的匹配上的jsleaklist文件。总的导入匹配成功的文件数量不超过导入的heapsnapshot文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/aZyoBhYgQhuMMVZH6fLsoA/zh-cn_image_0000002829084823.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC34E5712B5103DD37687089E92DD7660E1109B66B8B6806FFE6E2EB0F7A3B71)

## 使用IDE工具检测虚拟机内存泄漏的详细步骤

### 检测步骤

检测内存泄漏问题步骤如下：

1. 在内存泄漏前拍摄快照；
2. 触发内存泄漏操作后，再次拍摄快照；
3. 对比两次快照的数据，可快速找到泄漏对象并做进一步分析；
4. 当有多个对象在比较视图都存在时，可以重复多次步骤2的操作，分别和未进行操作时对比，观察是否有对象出现明显的线性变化趋势，进一步缩小泄漏对象的范围。

### 录制Snapshot模板数据

1. 连接好设备后启动应用，点击应用选择框(下图中①处)选择需要录制的应用，选择Snapshot模板(下图中②处)，点击Create Session或双击Snapshot图标即可创建一个Snapshot的录制模板。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/kWVBg149SFuz3OYpwyfLIA/zh-cn_image_0000002800684910.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFB59AB18E284AE8D8EA20C7BDCD6DAB7EB672552B63F5A2B135625C5F8FE7D1)

2. 创建好模板后，点击三角按钮即开始录制。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/iu_V71R4S3Wvql4tI_DJAw/zh-cn_image_0000002800524974.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD9FFDAC77DF9E2BB59B5880A4FF67EA7F8659CA6464DF9506FE8E85FF862651)

3. 待右侧泳道全部显示recording后则表明正在录制中，此时点击下图中方块按钮或者左侧暂停按钮都可结束录制。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/3BgBjy0NTcWLRgibc8bQFQ/zh-cn_image_0000002800684908.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=56896829100DF4CB11592E56FAD82DF585E2F710AAAAFDB400B76520B8EC7D41 "单击放大")

4. 拍摄快照：开始录制后，待右侧泳道全部显示recording后点击图中①处拍摄按钮，待②处显示出紫色条块表示快照拍摄完成。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/8cUTHvytTSWZqFz6JAhuHQ/zh-cn_image_0000002800524964.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=E19381C3AD4283275AD7AB32D7EF67D576A75CADB1F80C15C7243E9EF2004C4D)

5. 录制完成后可点击下图①处按钮将录制文件导出，而点击下图②处的按钮即可导入之前录制好的导出件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/K3J3knv3SYmVnUvTpC-0Rw/zh-cn_image_0000002800684914.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=46C9532CF63BF6F9464D35C755AF19F885A285228A4AFE580E4CABBF4F7DE3C7)

### 常见虚拟机内存对象介绍

JSObject

JSObject展开后为内部的各个属性如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/t5IuFN8rRvGpZw5JjfczrQ/zh-cn_image_0000002829084827.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21387DD8E2B21667C30852317E528518E56B7916134A61B29BA9FE8290028F9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/-tyZb7rXSPmUbADgvzr9wg/zh-cn_image_0000002829204777.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=2250E778E2D482D07B2FC3D57A7DDED0509008C191F776C27F5B23D28F1F77CC)

92729对象对应的是People，其主要声明了对象的属性和方法。

实例化对象的_proto_属性指向声明时的对象，声明对象里则会有constructor()构造函数。当实例化多个对象时，实例化对象会有多个，但是声明对象和构造函数只有一个。

JSFunction

目前所有JSFunction都在（closure）标签中，展开即可看到所有JSFunction：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/6qaRkZLHS5i--hdV-x7WsQ/zh-cn_image_0000002800524970.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C1F871914379BB601E43D93EFE7076F26EE2A6CDF59E557BB51074BD027E72E)

每个函数展开后为函数内的各个属性：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/_mMGlAGxSt2TakOnJBu9Ug/zh-cn_image_0000002800524962.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=218FC77ED5580A0296D1DA1D0A7DF90FF033A5CF267D15BB8A2B3FD52B1AE51D)

其中HomeObject表示父类对象，即该方法属于哪个对象；_proto_表示原型对象；LexicalEnv表示该函数的闭包上下文；name是内置属性访问器，可获取函数名；FunctionExtraInfo表示额外信息，比如一些napi接口会在这里记录函数地址；ProtoOrHClass表示原型或者隐藏类。

如果函数显示为anonymous()，则表示为匿名函数；如果函数显示为JSFunction()，则表示该函数可能为框架层函数，创建函数的时候未设置函数名。对于这两种函数名不可见的情况，可以通过查看其引用来间接确认其名称：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/SUqT1NYHSmyEkXkj9ETdTw/zh-cn_image_0000002800684912.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=95CF14DE7F61DE9AA6E5DC62FE498E08F38EEFC0BD95D7FC1B77BC4DDD60C024)

LexicalEnv

闭包变量上下文；闭包是一个链状结构，如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/mJGckf9tSISl_PjrmElEOg/zh-cn_image_0000002800524968.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B443C592E4E08299DC9429180DEFE7896806F38F91F8F24C7ECA6B059CED547)

733这个节点本身是一个闭包数组，其中0号元素是调用者（或者再往上的调用者，以此类推）的闭包；1号元素存储的是调试信息；2号及以后的元素存储的就是闭包传递的变量，上例传递了一个变量。

InternalAccessor

内置属性访问器，会有getter和setter方法，通过getter、setter可以获取、设置该属性。

**分析方法**

查看对象名称

对于声明对象，可以通过constructor属性来确定对象名称。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/tFRjaMGnRdaBNzv_LZKd4g/zh-cn_image_0000002829204779.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=F600B847437D6A236CCE4FB4CA2D471728F79C15453BB26E5BB76253EA99C3C4)

对于实例化对象，一般没有constructor，则需要展开_proto_属性后查找constructor；

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/RfN4hHJ2SKCxWOl-qpoA8g/zh-cn_image_0000002800684924.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=9042D91C5FFC24BAF66650E3607C5876040A9D6C5457A7AC4DFCAB7BB8A9E357)

若对象里有一些标志性属性，可以通过在代码里搜索属性名称来找到具体是哪个对象。

如果对象间有继承关系，则可以继续展开_proto_：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/X2WdMh5yTfqQL56wQylAPQ/zh-cn_image_0000002829084845.png?HW-CC-KV=V1&HW-CC-Date=20261207T043210Z&HW-CC-Expire=31536000000&HW-CC-Sign=650CBAA1015D1AE4F0F7C156821EB37866522E2E7BA167655706BFE955FA6141)

如上图则表明Man对象继承自People对象。

