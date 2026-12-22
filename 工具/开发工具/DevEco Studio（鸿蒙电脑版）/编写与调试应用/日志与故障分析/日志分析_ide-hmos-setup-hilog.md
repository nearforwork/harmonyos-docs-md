# 日志分析

鸿蒙电脑DevEco Studio提供了"**日志** **>** **HiLog** "窗口来查看设备当前所有应用实时打印的日志信息。点击DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/drUWKfkZRDWVPAsUJt12EA/zh-cn_image_0000002838447149.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F77DC1FD03260D6EF79F44D16C28377B9466E612EB99E2D22A95B9ADD4D2146 "单击放大")图标打开日志面板并点击**HiLog**，进入HiLog日志面板。

HiLog默认显示的日志为以下6个部分：

|第一列|第二列|第三列|第四列|第五列|第六列|
|:--|:--------|:---|:---|:---|:---|
|时间戳|进程ID和线程ID|日志标签|应用包名|日志级别|日志内容|

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/CIoIrBkTQDO5zoQGcMz2tA/zh-cn_image_0000002838367163.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F40F21E1C75A021095E044C9BD6B09783130BE46785F50AA1B24775B6B7B8CC)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/jQILUSpARVaJ_grygBm3bA/zh-cn_image_0000002810167238.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BB8C710939725B60BD7A6BE362BD64D538BDB1F2BC261C6908B23E0AB22EADA)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/vjEAwByET_KrhEL_5xCNkg/zh-cn_image_0000002838367161.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E395A3C5853581CCD51B08099E9943DFFEDDE2E6CFE65FA6DC40A7E9C15769ED)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/EVu5LooMR2KVT2yjpMGAhA/zh-cn_image_0000002810167224.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B193D162B3588C3B2AFE6390D373926D1D384738035866D8C32EFF586EFF512)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/sN47YygwSRehzq_jaFHxOw/zh-cn_image_0000002838367157.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=1501089CC8AA0638CB6B6C3D54E139CA72471F84D8CE3B90AE141B5F796FA41E)：单击该按钮可以保存日志缓存到指定文件。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入需要过滤的信息，即可过滤所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/ZmYqM4OgTtW4fnxalB_ykQ/zh-cn_image_0000002810327200.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=617FB475263DF8BBB02DCE437AA146860ED44C6AF1584DB8FE6B506171757DEB)按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/mgg5pk5RRlSKi-_kXNus_A/zh-cn_image_0000002810327224.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A50E1833A5619FB5E09BF595931D48828759D62581A0A527E09473050E57565)按钮表示是否按照正则表达式匹配过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/pI4zEXCoQwyxGOf1ey44kA/zh-cn_image_0000002810327208.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=89950090CF0F58E6FB1E1A50FEF6237F62D4CD935BE3DAE974495F71D31024AE)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，无需反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/rr7W2VaLSZax2lb7tHGyrw/zh-cn_image_0000002838447169.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=496C60F751482762BC2C992DDDA70028DADFEBCA962DB5A1172723CE35EF141F)

* 选中应用的所有日志：按照应用进程过滤日志。
* 选中应用的用户日志：按照应用进程过滤用户输出的日志。

当使用**选中应用的所有日志** 或**选中应用的用户日志**时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/sd0uJJc8S2GyphMgwW-g0w/zh-cn_image_0000002810327212.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E383F294F8BE4D197232330665837C1D936120B094FEEA02087830CD61C3D87)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤一个或多个级别的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/AKuyOqbKSb2ryyFm668Qnw/zh-cn_image_0000002810167216.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=4451B3D62C5A9657E935512264AC9F02064B856CF90701DC17957F93C95A09BC)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**新建自定义过滤配置**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/QBLgv3AKTx-6wf78GhDgJA/zh-cn_image_0000002838447159.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A384841D57ED449A3EFD37B7894842AEBE8DA2641DCF1B74DD35045DF1593C7)

先前介绍的过滤选项此处均可配置，同时增加了**应用包名** 和**同步至所有工程**配置项。

* 同步至所有工程：此配置当前工程及其他所有工程均可用。
* 应用包名：按应用包名过滤日志。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/2AsZw7JkS8KK5GFJ7Ll_Dw/zh-cn_image_0000002838367139.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=3609FB16678ED17AF9B32866304D91A73A7BED8E2A24E0ADE3211D2838A1F1BA)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/cEOF44ZYQ_2VXGcGtpTRYQ/zh-cn_image_0000002838447165.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F52B9C9F57386648F1C677780E7A32D9A5BA78D5F578A1B3265241B509E4727)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 修改日志显示格式

支持开发者修改日志显示的格式。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/Z5jHO8PqQB2tCt4Fe1U_KA/zh-cn_image_0000002838447153.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=118ED30AA1AA8B2DC599EFDDD0CAB59B250DB0AEE056567086E1921032A58491 "单击放大")图标。

* 标准视图：默认显示所有信息。
* 紧凑视图：默认显示日志级别与日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/dd4MLbFTQG6wS2oqIEZgDA/zh-cn_image_0000002838367147.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF5639BA2824CB2A48C47B608966E4F4115E20CBEF8A6AAABA19A1C1B5569E10)

## 超长日志自动换行

当单行日志过长时，用户可点击自动换行来使日志信息自适应当前窗口宽度，在末尾自动换行，在当前窗口中完整显示。

当日志消息过长时，日志窗口可能不能完整显示，需要拖动滚动条查看信息。此时开发者可以点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/XA9zKrRdRwm2AGzhXPHX_w/zh-cn_image_0000002810167232.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=003B4BB779E0FA666F54D4AAFF68421DE29CCA0F6CB597BD145A77BBBB8D3E56)控制日志消息自动换行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/T45oeAPER56CoYqn76W3zw/zh-cn_image_0000002810327222.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=344CF6364263FE673D918E383C76104B1E610025E1D77BEBA89D43C3A7051938)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/bo4JVjVISky64jT_Yi9UQQ/zh-cn_image_0000002810327206.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=91884339EC40BE33F9C68730A7EC55CC435F5E30D2B80F5A15E27DA85998022D)按钮使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/9um45eXkT86t77e21a2NGw/zh-cn_image_0000002838367159.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=17C7347FAB7014F67DFBD3500A1FC618B13D2FCC1151DE5303FE87702E386451)

## 导出日志信息

开发者可将经过过滤后的关键日志信息保存到本地，以便进一步分析。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/qsSbZFicSQ2owR7QS9HWZA/zh-cn_image_0000002838367137.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=083993D7BF57101C676E294A0A94274B7C7E7BD0B974CDD3DCCE9F18D2216C7A "单击放大")按钮，在弹出的窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/31MP7ofJTPKsyDShUaffgg/zh-cn_image_0000002838367143.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E34552F76D52DB9EBA2C73D124680537725EEE31A2BC9BBD391BAB05A2E87011)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. 日志组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/wl0ToyxKSuisaIRNetBODQ/zh-cn_image_0000002838447171.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCDF31BCC3804B3D7F4EDED1F7A23261F110D483DD2FE9A3A309C4660ED2B2D2)按钮，将弹出两个选项**：清除控制台日志** 、**清除设备日志**。

* **清除控制台日志** ：清除HiLog窗口日志缓存。日志组件将重新从设备端日志缓存读取日志消息，因而执行清除操作前已保存在设备端日志缓存的日志消息会显示到HiLog窗口中。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/2C2Q0vaOTqqVgMRvz4j62Q/zh-cn_image_0000002810327218.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=F55F8C156C5D3FF6E15C35546F63FD64E5528A9646C0B4C0C0401DCCF00CB320)
* **清除设备日志** ：清除设备端日志缓存。此操作将清除设备端日志缓存和HiLog窗口缓存。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/HkdZzMW0Touw1JY0TWTowA/zh-cn_image_0000002810167218.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4A98FB05AD3CF1E1352777819D5B86D57A5329DE66EBF611683FC3674A2197F)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

进入**文件 > 设置 > 扩展 > HiLog Console** 面板，或点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/pnwg7gtJRtesF3DzvtOMng/zh-cn_image_0000002838367153.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E171A1ABC92438C8EA418128A58BC4EA335C1D0A0CAD368048D455A16B2BFF46 "单击放大")图标，选择控制台设置 > 缓冲区，默认缓存大小为4096KB，变更缓存大小后实时生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/pe35s9fsSt6J1PYb6tY83A/zh-cn_image_0000002838447147.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=B447C756BE541736271DF8021547F148A31DCDED8F1DA4BBF4497F9429F6FCBB)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/VuVg0T0LSGezFSz-Orzlsg/zh-cn_image_0000002810167240.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8B135715B501E45CEB9B1456F6E997B7DBB321C6895DB319879E57F4F9BAD58)

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/LJ8t--rSQLGq-jAGUma_AA/zh-cn_image_0000002810167222.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=06C1038B7E3F2240CC8823AF7855389B6866340FEC24310F652FE33784A53C8B)

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/d224M0f5TFyWsnyJ8JGe7g/zh-cn_image_0000002838447145.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=00799E08D990596BC0D1DAFD98417E073D366778C6BDB382ECF9CB46E617BC10)

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

