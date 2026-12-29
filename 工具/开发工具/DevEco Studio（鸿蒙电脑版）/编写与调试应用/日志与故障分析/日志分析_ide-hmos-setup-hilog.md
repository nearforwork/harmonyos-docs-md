# 日志分析

鸿蒙电脑DevEco Studio提供了"**日志** **>** **HiLog** "窗口来查看设备当前所有应用实时打印的日志信息。点击DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/kgjVTpcIQ_eF4GINh8DPUQ/zh-cn_image_0000002838447149.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=75281A081C3C68629C29509A64AF2224C98F9625530C84074E47CEF4E240293D "单击放大")图标打开日志面板并点击**HiLog**，进入HiLog日志面板。

HiLog默认显示的日志为以下6个部分：

|第一列|第二列|第三列|第四列|第五列|第六列|
|:--|:--------|:---|:---|:---|:---|
|时间戳|进程ID和线程ID|日志标签|应用包名|日志级别|日志内容|

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/8va14C-VTk2LMM-d-t2zxQ/zh-cn_image_0000002838367163.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=74823888990CDDCA9400B5D431235DC3BAE3573EDDEE1C203FA264C2EA9BDD2C)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/HXK_gLvjTJaP7iCpp75nFA/zh-cn_image_0000002810167238.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6768AF9030CF2F8462B1F522C40919A20878ED5F259CEB5E117AD98D71C32CA7)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/bKS2NQpDQCGNAVPT1kfZfA/zh-cn_image_0000002838367161.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C45B46267E0B4AB3D0422D98D59E5C455F096BB9646CE6D6517C36053E764DB9)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/pRQS2slNTjCplCJ5pHYpoQ/zh-cn_image_0000002810167224.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=168A3E031D93B5C0135C71DCD9B29425F0B74531E521E1DB4DDE6D7C744AD449)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/dgTuqHV0SjGuRnetFzTomA/zh-cn_image_0000002838367157.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A35512D6D298D5ADFF7F3EA4AF414091E3EA51FE678FAEDDA5A2EBBE74215A2)：单击该按钮可以保存日志缓存到指定文件。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入需要过滤的信息，即可过滤所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/cR7m8CQSShK3i1LCJ7NL9w/zh-cn_image_0000002810327200.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=56607D800B22F6DFCE9A60D7B092129C70F7C2E85C92CA6DC5656C6510BDF34F)按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/U6LjQBCJSzaFWm5VIhQVfA/zh-cn_image_0000002810327224.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8E4455906ED9BDD5D6917A53815117360A2090BE074782E8A8DF646CACD9049)按钮表示是否按照正则表达式匹配过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/RXj-hpPYSgykIKMXGUyQcg/zh-cn_image_0000002810327208.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ADA9F6A5BE7114A2E33D5841FB72E6EEF71116C0FA857503A0240D44C3ADCB3)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，无需反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/TmcQomZvTpKudJg0mC6X_Q/zh-cn_image_0000002838447169.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=29B92BD5FB4B3B3C6F504CB37C0112C0E33B087E34C1E0A142EDB1F836BE32C5)

* 选中应用的所有日志：按照应用进程过滤日志。
* 选中应用的用户日志：按照应用进程过滤用户输出的日志。

当使用**选中应用的所有日志** 或**选中应用的用户日志**时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/xJ3jaIlVSQqImlNFuiTLLA/zh-cn_image_0000002810327212.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4955BD1A99A53DE0D3A84FF0D1F9166F1AA19646ED5265F8DF97497AA0A82AC)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤一个或多个级别的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/z9tE5VzARNKoEB6vNZWVEQ/zh-cn_image_0000002810167216.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=10EE68A85AF24E2284792F7B276969DAD65331AF260B217A84DFA6F3608CDB27)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**新建自定义过滤配置**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Q5hyr-6JTYS7UYAZk0otgQ/zh-cn_image_0000002838447159.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=83A1B103E63E9712A8CBA71997DC306B7F29F357B3D156538C0A5CB5896B69B4)

先前介绍的过滤选项此处均可配置，同时增加了**应用包名** 和**同步至所有工程**配置项。

* 同步至所有工程：此配置当前工程及其他所有工程均可用。
* 应用包名：按应用包名过滤日志。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/x4A7Gh2AQVmCmVxZFxR7zw/zh-cn_image_0000002838367139.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7F8253AB0194DBA1B3BD0DDD939671851F7F9572F349B9A3BA5C2014DE46B01)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/NayYxmFKTq2MZ0zSj6G7CA/zh-cn_image_0000002838447165.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1318E6F5FCE78EFBAEED453649FF3E4BFA642E9C2A7B57CE95A695C3749F241C)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 修改日志显示格式

支持开发者修改日志显示的格式。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/v1Rta5ErQ8yRipILPW0NBw/zh-cn_image_0000002838447153.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F751395C5305400444E689EF3CFDE5C55B989BBD9783AB524B078845E09ECB37 "单击放大")图标。

* 标准视图：默认显示所有信息。
* 紧凑视图：默认显示日志级别与日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/bGG9l0s9QQylDJfQOMMQqg/zh-cn_image_0000002838367147.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4197354E3F7175EBA988BB41BEB0F7594BF95CE2B48F4CD8BDCA6FFD8D62434F)

## 超长日志自动换行

当单行日志过长时，用户可点击自动换行来使日志信息自适应当前窗口宽度，在末尾自动换行，在当前窗口中完整显示。

当日志消息过长时，日志窗口可能不能完整显示，需要拖动滚动条查看信息。此时开发者可以点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/ee-Gl6yGRw6fLbFA4ew_Ww/zh-cn_image_0000002810167232.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC036EAD9EE2ECF88D374DF566BB06B0B503FEBB59D1B6100807F9D895C159CD)控制日志消息自动换行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/N5ox2IGrTAW2IpC-L9eAbg/zh-cn_image_0000002810327222.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9918AAD9E83484BF2D8ABAAFF35C3BA4B3B646867FC7601CF645100502571506)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/iO1ZHC5uTjax-ro9x3zjkw/zh-cn_image_0000002810327206.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=626AF9D0B5DA96F078D394833E9C871F5E5A178BABCC3833AE53F0ACA65D53B5)按钮使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/ob-HwExfRJmKN-i0APQiKw/zh-cn_image_0000002838367159.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DC592556E69C26D404A2BA45FD17EC491C4DCDFAD3DDAB6CAF5A4B3C7D90B3F)

## 导出日志信息

开发者可将经过过滤后的关键日志信息保存到本地，以便进一步分析。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/bpKmdVmwQM6WvFwBkjWKCw/zh-cn_image_0000002838367137.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2AB6C2A5A3920F664061BC3F7D34FCB42B9B3FDE9AD12B988291FE101489011 "单击放大")按钮，在弹出的窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/zMb_HZ24SDu8se5PN0ImAw/zh-cn_image_0000002838367143.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DF8EE0CB080FB46DB8CC09E84A927A0DF3AD38BD028F2BC4307828C26C7CF0B)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. 日志组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/Wv2Xn87_TSC3U09bJCxBzA/zh-cn_image_0000002838447171.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FC7CDF193F303DD81913EA67559923BBF85B50C7AAE9B745ADF74F2CB86666C)按钮，将弹出两个选项**：清除控制台日志** 、**清除设备日志**。

* **清除控制台日志** ：清除HiLog窗口日志缓存。日志组件将重新从设备端日志缓存读取日志消息，因而执行清除操作前已保存在设备端日志缓存的日志消息会显示到HiLog窗口中。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/02DblhrAR66M04dMMjUGKA/zh-cn_image_0000002810327218.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0470F0F1257D47FB4EC35CE94A42550088EE46FD303D527B9C284AE36FEBA54)
* **清除设备日志** ：清除设备端日志缓存。此操作将清除设备端日志缓存和HiLog窗口缓存。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/CyMVk3rIQnmI5bVmJw-VZQ/zh-cn_image_0000002810167218.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB621D558CC41DD33734D90FE8DA6A46CC87DF6E17042477E0773C12FEADBC99)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

进入**文件 > 设置 > 扩展 > HiLog Console** 面板，或点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/-6En-D5EQIyBTR57uyFRXA/zh-cn_image_0000002838367153.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=64F400012F17B96BA636F381B448809EF752587BFFDD9D0CFD2F0F11790EF7EA "单击放大")图标，选择控制台设置 > 缓冲区，默认缓存大小为4096KB，变更缓存大小后实时生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/og26dzSRQfemJlwDLxSZsA/zh-cn_image_0000002838447147.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEE728319EFD95660DB646E03B3B3F0250AF7F29F0A99F744920242DF3E174E6)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/nLa0paObTP-9wKVAkcDysw/zh-cn_image_0000002810167240.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E038A3A4E12BB4F5BD9C903BED245075C4C3B138A05A2E125798DE441BF8C96)

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/G5OJO-OTTHm0hZjuoclLNQ/zh-cn_image_0000002810167222.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADE4B752D36BB09AA6A2043B87AB3F00CCC3AF41D21791FCD2697AA201E63B81)

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/vGve1u_3T0qU-Ck73_Gtvg/zh-cn_image_0000002838447145.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA7E918F039AF58419CA0AF479D68121867DCA4B0EABED10C422AF8F8F5F86C6)

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

