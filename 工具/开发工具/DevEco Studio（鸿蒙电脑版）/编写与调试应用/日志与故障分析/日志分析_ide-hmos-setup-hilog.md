# 日志分析

鸿蒙电脑DevEco Studio提供了"**日志** **>** **HiLog** "窗口来查看设备当前所有应用实时打印的日志信息。点击DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/w4KrOdLdT9aNi2XZap-XnQ/zh-cn_image_0000002827191147.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=54C434BE3853656978FCE74696A5833A9DC1DC9D68E1E7B79695CC8C2C37B184 "单击放大")图标打开日志面板并点击**HiLog**，进入HiLog日志面板。

HiLog默认显示的日志为以下6个部分：

|第一列|第二列|第三列|第四列|第五列|第六列|
|:--|:--------|:---|:---|:---|:---|
|时间戳|进程ID和线程ID|日志标签|应用包名|日志级别|日志内容|

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/kmbzo8G9TImRoLWmWKWepQ/zh-cn_image_0000002798591300.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=82815622F357C3C8C799C5F93FDD794A235E02C204E1FC21101EEE8DE4E15B4E)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/a4C6fNvHTEaZCew3ynaxAw/zh-cn_image_0000002827191157.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A458377183F50923D4591503EAEFE29CAC2CC452DE53CDDA1970B520C4F15EB)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/26w_ztg8R-WerYeDC_zKlg/zh-cn_image_0000002798751226.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=A742EF7F27D49D480DA6B3C9BE40FFA547E93E1C4157F6489B13C9430E0BFBC4)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/RDOp43rpTAW3p1whzM51xA/zh-cn_image_0000002827031199.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=14DCCB77760C8802484FD1660F286480DD41551D55F3A9059799AC4017D7C8FB)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/O-fIqqaQRg-WBoEGEBa_QQ/zh-cn_image_0000002798751218.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=83DDEEDD9B0250B2197554DEEE040EC85D468CCD8798C2F6E409C5F87BA5BE14)：单击该按钮可以保存日志缓存到指定文件。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入需要过滤的信息，即可过滤所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/kjAEiaknTC-bWS9WIUUQnw/zh-cn_image_0000002827031193.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF7227CA8FA5E19F6468FDD4ADF016CBD1DF205FB5F435F284D36FBB6112FF04)按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/tIiuiUzpTE6hj0Li30nIQw/zh-cn_image_0000002798751220.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EE41108D2692EFB09E372BEFF80EB449E8619E4DB660DFEA7821081F495628B)按钮表示是否按照正则表达式匹配过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/ICaM47XvRP6zE8CTaQj9Cg/zh-cn_image_0000002798751222.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAA0DA9D3354A7E4C0FF17C897043C9AA4413E4B4515AB4801B3D1D1507E4F82)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，无需反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/B7ipobhbTZWyEk1iMk9DRA/zh-cn_image_0000002798591318.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B047810A575D46BED5C13EC256B2174494CA62D19A83312BD3593A60E2C5698)

* 选中应用的所有日志：按照应用进程过滤日志。
* 选中应用的用户日志：按照应用进程过滤用户输出的日志。

当使用**选中应用的所有日志** 或**选中应用的用户日志**时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/TiRd1uVfRISDc1KAE-ZcmQ/zh-cn_image_0000002798591302.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C46743A85182D008BFB3C6C5956785E15B9BC02DA3745C049009A26B03A42E6)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤一个或多个级别的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/oBWPE2uETdy7phzRO8ADYg/zh-cn_image_0000002798591304.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B62995C8A491BAC68E0AB7511810FF07C629817AD007DB69DF9E7449916290B)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**新建自定义过滤配置**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/s6bJcw1cShe6dbGpoUdW_g/zh-cn_image_0000002827031197.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=2687A0D511F6C97BA6048F18ED4935B553C42FB262F35439F08EC09420AB1398)

先前介绍的过滤选项此处均可配置，同时增加了**应用包名** 和**同步至所有工程**配置项。

* 同步至所有工程：此配置当前工程及其他所有工程均可用。
* 应用包名：按应用包名过滤日志。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/SoBNPGGGQ7KMKB7ILFC9YQ/zh-cn_image_0000002827191153.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=F89F4221CB076533458BAA9992312C00EB00F7E7020FF40141C9CCF852644BFA)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/F6_WwabvTciMJXBgY4Mozw/zh-cn_image_0000002798751232.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=63381E2605A1A8194F31AFAC907B192037AFF5192ECDF3DA071C0D98A1D4CC40)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 修改日志显示格式

支持开发者修改日志显示的格式。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/1PZk3b0sSDy9-XL1ESGNuw/zh-cn_image_0000002827031189.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A12366A1D8EF91ED45987DBB56669462D477618F24283892981F63B69597B3B "单击放大")图标。

* 标准视图：默认显示所有信息。
* 紧凑视图：默认显示日志级别与日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/gt1v9_6MSIuYYc6CezUgzg/zh-cn_image_0000002827191155.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B67DA6908E377871644C6C343A63D65BDEA04E4CFC8B036B074F55D6AE80068)

## 超长日志自动换行

当单行日志过长时，用户可点击自动换行来使日志信息自适应当前窗口宽度，在末尾自动换行，在当前窗口中完整显示。

当日志消息过长时，日志窗口可能不能完整显示，需要拖动滚动条查看信息。此时开发者可以点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/Lux6jgD5SF-pFGMD8rVluQ/zh-cn_image_0000002827031201.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9AB7CAC8E59E06B7361C256561EDD6D45DAD85ACAAD28C70C8E5E412E841315)控制日志消息自动换行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/psRM7i-5RDqxAlINfwitwg/zh-cn_image_0000002798591312.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=30E11027460971BC98D3538E3D3240B1BD610EEF92EB43F822D011C0312769CF)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/YDBZqoGATpOhMtcf_zpnWA/zh-cn_image_0000002827191159.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=626CD5D1516639535CBCFE6AD0FBC820C7E81D41F72E695748DBB738C755B67C)按钮使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/WzuP2kkBSYyagY-vOupzSg/zh-cn_image_0000002798751230.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF8F209EA3D40CAA4B57CB520DA7AEC5B2EB44564DBB9798392FFE458BCE39C9)

## 导出日志信息

开发者可将经过过滤后的关键日志信息保存到本地，以便进一步分析。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/OYeeUtTlQgu88P6cmLOeVw/zh-cn_image_0000002798591306.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=472010CFC6648BD9BB26033805CFA1D00B99955AFE50EEFA4E640270A09D347F "单击放大")按钮，在弹出的窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/c698mmHeSu6kELVhD7TrEg/zh-cn_image_0000002827191149.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA5768758C2AF2966788EC5D460D177E50AAA0B461A3E5B88EB7C83EAD06DDB3)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. 日志组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/zWznH6h_TWKN3qd7EMK81A/zh-cn_image_0000002827031203.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F935AFF18BA0A4A68D5D33D0C3A65C616C8485D2D5CC826E335006FBB38311F)按钮，将弹出两个选项**：清除控制台日志** 、**清除设备日志**。

* **清除控制台日志** ：清除HiLog窗口日志缓存。日志组件将重新从设备端日志缓存读取日志消息，因而执行清除操作前已保存在设备端日志缓存的日志消息会显示到HiLog窗口中。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/M55i0DR9TiuZlpyygxlNEw/zh-cn_image_0000002827031207.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ED2B28DDED3E69760234337370AAC2DF545AB37F605003F6F31D17613F23BAA)
* **清除设备日志** ：清除设备端日志缓存。此操作将清除设备端日志缓存和HiLog窗口缓存。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/HOpitPJiRwGA5YVJeBasNQ/zh-cn_image_0000002827031205.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=E36E38E72CAF4697DE9E4992A3EC384229C2F1EEA2D0EA6CAD79CACE0059AE7B)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

进入**文件 > 设置 > 扩展 > HiLog Console** 面板，或点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/nheljcs1QReqkYzJR8vphg/zh-cn_image_0000002827191151.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE3393FC2B5831590E8E9EA669CB251FC8DF4C075B96D560B6AFE4470874EBC5 "单击放大")图标，选择控制台设置 > 缓冲区，默认缓存大小为4096KB，变更缓存大小后实时生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/UhwiAvkCRpCWGnqh1GIbpA/zh-cn_image_0000002798591316.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=A921075D4BD3708A08837B52DF31F3DA8E5131AC830A7B42A0FC8971F259B44D)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/9j5fEJflQG6XGw-6bZ1_gg/zh-cn_image_0000002798591310.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=700EFD1E297AF5295472E3BE1E287F177040C26CAFF89EC4F490F54137C7D9F1)

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/zAm1U0zwQdeq96DWSuC20Q/zh-cn_image_0000002798591314.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9C4657BA06FE0D5284B6904E925F0EB78F0D21C5D9FEFF40FFCB4726432D303)

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/8tbnUo56QWGaacO4wYtjCA/zh-cn_image_0000002798751228.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=353CB426539D9C7D17D462208C0C7F52BD9EF5BAC6B9E3C518DDB76724CA10DB)

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

