# 日志分析

鸿蒙电脑DevEco Studio提供了"**日志** **>** **HiLog** "窗口来查看设备当前所有应用实时打印的日志信息。点击DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/glaaxrTTTMKPm8gmj7q1hA/zh-cn_image_0000002838447149.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=49806A1276014D0F04301885DAB6D2877407061FADEFDF49B18A3261A4A52B6F "单击放大")图标打开日志面板并点击**HiLog**，进入HiLog日志面板。

HiLog默认显示的日志为以下6个部分：

|第一列|第二列|第三列|第四列|第五列|第六列|
|:--|:--------|:---|:---|:---|:---|
|时间戳|进程ID和线程ID|日志标签|应用包名|日志级别|日志内容|

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/mZUJS6E_RMi603SsSAWu5A/zh-cn_image_0000002838367163.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=424FD1772E58A6B1625615806220178B06A0FBB6DEA356C3C03625353F84BA5D)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/CA_dFUgDRtGqzNhxrJdsbQ/zh-cn_image_0000002810167238.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AE65C9408FAECC7A3979F92E4E288D5CB327FB340F5AC591FAF18760E69CCA3)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/TENCXSAuT_KXPc1F7KnzDw/zh-cn_image_0000002838367161.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=2647E6A04C1630A6660DD595FF7EE287D1323011F206D2DB34961339B7D104D7)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/U253mOGJTA6ekBLZ-gYt2A/zh-cn_image_0000002810167224.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3011343C463A100D48EC33714804764E83C5BED8842436338F170BA15471DE12)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/yMcidurRQNG1XSoliajCMQ/zh-cn_image_0000002838367157.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A7154B4229D50383EF46EC4526F6F3D8A9CA0A733969D66EBB8E98F2EBE55B8)：单击该按钮可以保存日志缓存到指定文件。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入需要过滤的信息，即可过滤所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/eARM55dpSrO8jzFfahF6EA/zh-cn_image_0000002810327200.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AE67B31D3E02BDA823852D24EC134EFAFDF1BE3C61CD81D9FE0444D69C2384D)按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/pGc_BtnhQS6ZR9cWgEXJMQ/zh-cn_image_0000002810327224.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4AE6EDE02785E2723D5E9861B86F96A5C1DB255D0896F2CD23B0FD68B134F97)按钮表示是否按照正则表达式匹配过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/IyVZIRd8QdCGQvQD-u7ZFA/zh-cn_image_0000002810327208.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=4038FED1B5B052A33334CD26BEBC71653C9BDE143445C3076A2CBD02BE012916)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，无需反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/O5y8JzRUS1WKzJpwPCRm1w/zh-cn_image_0000002838447169.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=376A95FD73ACEE3F56684A096931AFCF7124B11685E23B49C251BFC187B61679)

* 选中应用的所有日志：按照应用进程过滤日志。
* 选中应用的用户日志：按照应用进程过滤用户输出的日志。

当使用**选中应用的所有日志** 或**选中应用的用户日志**时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/Gv6sb41VTdun4V_VARd5Cg/zh-cn_image_0000002810327212.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=E013F571EE2CAC4659FE537B1AB2B74694E30D53B9C467CA0D93A152AE067AAC)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤一个或多个级别的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/hsGrKTtESseGvaMFdtM_zA/zh-cn_image_0000002810167216.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=5330D48D4D8C2810E91EBCF37CDCD12C0CE4EFA2D55083628612859A481088FB)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**新建自定义过滤配置**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/vn8TP_O3TPS1f_rfUOtZ7g/zh-cn_image_0000002838447159.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D9FA4DA2037924880A9552411A15B3D82D38E47463F32F85DFD002F04EDA111)

先前介绍的过滤选项此处均可配置，同时增加了**应用包名** 和**同步至所有工程**配置项。

* 同步至所有工程：此配置当前工程及其他所有工程均可用。
* 应用包名：按应用包名过滤日志。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/rUZ0oXNoSD-Nr4OLJ7ZqKg/zh-cn_image_0000002838367139.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=465ACEEACA6473058BCE258095D739A56499631D6DE7854DBBF995468203961B)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/x-9CRymaTCWudGypKoX5OA/zh-cn_image_0000002838447165.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A8707CEE39D18791A8207D895B0C285EA9A891DEC6170B43A58E72A99BB2A8D)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 修改日志显示格式

支持开发者修改日志显示的格式。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/bD1mwU_MSk6kZ-t16yFwaQ/zh-cn_image_0000002838447153.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BAEFDCF1C9720CA0D42F5BF6967E848F6CC8B7E0E15C33DF137583C7A55D895 "单击放大")图标。

* 标准视图：默认显示所有信息。
* 紧凑视图：默认显示日志级别与日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/yTjBfusrRcm-nojw2MyDvw/zh-cn_image_0000002838367147.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B444147739F92C9BA0860A4D60203CA2B138E0D3D77CE70F00F59485CBF304D)

## 超长日志自动换行

当单行日志过长时，用户可点击自动换行来使日志信息自适应当前窗口宽度，在末尾自动换行，在当前窗口中完整显示。

当日志消息过长时，日志窗口可能不能完整显示，需要拖动滚动条查看信息。此时开发者可以点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/zSZZ-joVQxuDzG8zlYYS-w/zh-cn_image_0000002810167232.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FD41DF3194197F72DB9B4235D1B003D6A2A2306BF70C56394A4C95C239B2501)控制日志消息自动换行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/vwCxyrizQ0GbneZ4GpXf1A/zh-cn_image_0000002810327222.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4B1573B927EF3A981933E7CCC8446AA50F9834B4BD52F32CF414F2871D10E6D)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/OvVDy2afQViMynaWsWj3Xw/zh-cn_image_0000002810327206.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BA0F885334FCFEA4A2AE9863CC063557E0F231184065B89016606C29BE1FCCB)按钮使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/mnWZXl-5RjiAY_NOqu1gDg/zh-cn_image_0000002838367159.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE876D4C40B3FF8B6790EC83D4BA9DC1A91A0D4FC7E17BE99AFCD73EC799AA78)

## 导出日志信息

开发者可将经过过滤后的关键日志信息保存到本地，以便进一步分析。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/AsMdO3PSQUiErdz8cFNG-A/zh-cn_image_0000002838367137.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A42A184D2B2E0293FB7DD21C2E8187394D3B240F187E0B24490FC173EB021EF "单击放大")按钮，在弹出的窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/eW4Kf-pxS_iwp6fVs3hkUQ/zh-cn_image_0000002838367143.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=630A2BC6101FBF892D2057F5AE018161FC41B5A2A4D90A3BF2418F100696DBD0)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. 日志组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/NdcgXevgThWRzRktivqwHA/zh-cn_image_0000002838447171.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3806DE39DB550BB13AB4C318C1379626A0A2631C2F7613C5D2CD3CB80AC0DCB1)按钮，将弹出两个选项**：清除控制台日志** 、**清除设备日志**。

* **清除控制台日志** ：清除HiLog窗口日志缓存。日志组件将重新从设备端日志缓存读取日志消息，因而执行清除操作前已保存在设备端日志缓存的日志消息会显示到HiLog窗口中。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/bmXouXDsQrqlUB_XpJyy4Q/zh-cn_image_0000002810327218.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=F849077C0AEBFA87054E310A66A1D78E85C2718FD6C8023E7D78987CBFCCC818)
* **清除设备日志** ：清除设备端日志缓存。此操作将清除设备端日志缓存和HiLog窗口缓存。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/J73Yr6t9R7eVHfR3t6aaTg/zh-cn_image_0000002810167218.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=74DEF69E81A45C4FFABC5D55D2EDBAC2857528BDB837AC631BD233B5FDB3692F)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

进入**文件 > 设置 > 扩展 > HiLog Console** 面板，或点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/pzimf9hYRE-37UjkBTDJDA/zh-cn_image_0000002838367153.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=719831770E3F4C98D8D02B678FB018B6CD9089367C14693E2201B511BD8BE988 "单击放大")图标，选择控制台设置 > 缓冲区，默认缓存大小为4096KB，变更缓存大小后实时生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/T-1BTtJ_RQ2DPx39iLENlQ/zh-cn_image_0000002838447147.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=15888D28A5BB1C22F5AF03142E33DD5138D0F09CDA3BCAE0E166C0294499A6A2)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/XUjUNgBfTE-WXXp1D4xFhQ/zh-cn_image_0000002810167240.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=71F477545C274A449EF8BC93D739F052BE47F8E4F45B5BD494AEC95B7155875D)

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/wOdgfjiaR9iRkp6pfERUJg/zh-cn_image_0000002810167222.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B009E8900C5232EB4C5C67FF2217EC08A85F250137860B86CFCD6A418AD0414)

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/t-1P-KfaT9qkTw7CJr3hXg/zh-cn_image_0000002838447145.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A5C2A8AF82FB63149019B39497522B8080A1B107677C38F46CDE3908EF76C40)

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

