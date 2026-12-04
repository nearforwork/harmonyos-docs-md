# 日志分析

鸿蒙电脑DevEco Studio提供了"**日志** **>** **HiLog** "窗口来查看设备当前所有应用实时打印的日志信息。点击DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/h353JlAvQSClAMH0fxMg_A/zh-cn_image_0000002820720897.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=05160A0AEB6C49E3170F78CBD9A6DDC995EF94C8E15C3BCD5FF69590329DA3DA "点击放大")图标打开日志面板并点击**HiLog**，进入HiLog日志面板。

HiLog默认显示的日志为以下6个部分：

|第一列|第二列|第三列|第四列|第五列|第六列|
|:--|:--------|:---|:---|:---|:---|
|时间戳|进程ID和线程ID|日志标签|应用包名|日志级别|日志内容|

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/4UIjzxKIQi-VUezm1MloSA/zh-cn_image_0000002792000928.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=413C26E3BEF178300F119982E1C1D3A750936BDA321066FAB65F56F75645A845)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/zA4RTVWgQDyj7J5ZVrXOrg/zh-cn_image_0000002820720903.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=6038E2965AEDCE04FC363BCF284BC4FB77982AA90BFF2C167D12834B038F2F52)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/BmmDmfA-Spm7a1a1DvzLBg/zh-cn_image_0000002820680887.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2CE06EEA8E00E5EE27C48D909FD9DEC522FF34A478C3725C48B08B5413B0429)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/yIQ4GmQGSXOqtKckp1nwEw/zh-cn_image_0000002820680889.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=990B62CABA7752AF29017E182183BDC9925B2572950D116A9EE3E108600A65A8)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/qxce-M70TxW5mUB_DVMNYg/zh-cn_image_0000002792000920.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=449301DDAC3AABDB6D4DAD6126B17AB58786289A0C2BC6A9553821475AB72742)：单击该按钮可以保存日志缓存到指定文件。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入需要过滤的信息，即可过滤所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/AINM-LbpQvuwF6T7Is9Wrw/zh-cn_image_0000002820720891.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=66104CCC6B54C437AC88A88B38F4733AEDE0FEBD60BD60255A5986197409D789)按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/mr5ilwlQTkmt83xT4U69qA/zh-cn_image_0000002820720895.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=41DE8BD5B4172B614FCAE02F95A687EFBB26B66EA3CCC3084FE235B89A9BE469)按钮表示是否按照正则表达式匹配过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/azDdhDnYSrC6gZxnmP7RmA/zh-cn_image_0000002791840954.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAA448184079B90CB1FC0BE27D19B1E9196EB81CE870EE2275EE174FF8D572E5)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，无需反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/NQVqBs5dThmv56NcxnlxJg/zh-cn_image_0000002791840970.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=730457E62CA91A7096CD1FB4ACDF26B3596EB090E540362043382893032F243D)

* 选中应用的所有日志：按照应用进程过滤日志。
* 选中应用的用户日志：按照应用进程过滤用户输出的日志。

当使用**选中应用的所有日志** 或**选中应用的用户日志**时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/ahXLIEU6SduVQacAJN5oPg/zh-cn_image_0000002792000922.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=5477F3087B2A761E72DAFCB2A0B2D76DABA6960FAE6DBC87898A7042B67AA767)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤一个或多个级别的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/y0fmVlcdSr6oSUis25q7qA/zh-cn_image_0000002820720889.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE87AA1CB97B1D7F9F23787D7A3036F58E9D76EE1FF467F8E14CD1B43FE1A046)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**新建自定义过滤配置**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/9wbqg83KS_u_VFhTrjt5Sw/zh-cn_image_0000002792000924.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=13822F90BCC58CC498D0E41349B27A34B8AA5D47517700C348FD6106CBD99E68)

先前介绍的过滤选项此处均可配置，同时增加了**应用包名** 和**同步至所有工程**配置项。

* 同步至所有工程：此配置当前工程及其他所有工程均可用。
* 应用包名：按应用包名过滤日志。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/6FH-Fr68TvSoSgxp2vLXBw/zh-cn_image_0000002791840942.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A96F0AEB83CE5DD55ECD019D28D0ADDFF4A06AAA7B881B9CE585BFF9D0EC0835)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/rVWbjvtOThCoTjy3wFn1qg/zh-cn_image_0000002792000938.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=990BF178D279BDF5912DD53FBF6E73C6FE72AE74BAC8491ABA483A6435564EEC)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 修改日志显示格式

支持开发者修改日志显示的格式。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/FkZ9RigLQIaY77GfWzqZAA/zh-cn_image_0000002792000916.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=101C4F03507E38FB8AA2D27613CCA38C36BCBB89D888AC76F2FE4D3EB3CD44FA "点击放大")图标。

* 标准视图：默认显示所有信息。
* 紧凑视图：默认显示日志级别与日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/YtEsMmnSSBa5kPO6pGrg4g/zh-cn_image_0000002820720901.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=20F592DA3E2F62E2D6291610C3A36479B2CF97696608B724A0305B27A23AD6E8)

## 超长日志自动换行

当单行日志过长时，用户可点击自动换行来使日志信息自适应当前窗口宽度，在末尾自动换行，在当前窗口中完整显示。

当日志消息过长时，日志窗口可能不能完整显示，需要拖动滚动条查看信息。此时开发者可以点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/9FZzBkxxRgSOOLWKGuKhhA/zh-cn_image_0000002791840956.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F2AE3369D9DD4E4F71B33826448A7D38DFD4C4DFA9B69B81EC49C19AFF4E30B)控制日志消息自动换行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/elCuiFQzRIqCy2pYW69NoQ/zh-cn_image_0000002820680879.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EDEDA4969B3630C70AF4EE5D293EF2752DAD9F9FF2B0F09F3171274B0985CBC)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/dkuZAfcJQdC6DyvNC8vDzw/zh-cn_image_0000002820680903.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CA3A2542BAF3ED97A0841B4E39F736E3B06D5C7B92A32001BA63A9466B3935F)按钮使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/VmhueYyDR92LpDmZkWfhWA/zh-cn_image_0000002820720907.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=140C3BC01E871081F0BF5574FE5E4F5C3CDACB2512D9857A7B4E74671FA524A0)

## 导出日志信息

开发者可将经过过滤后的关键日志信息保存到本地，以便进一步分析。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/wEgK6s1_RHu03KCvxko_AA/zh-cn_image_0000002820720885.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=409D1C02C83EDC10857259F8EDBAED5170E00BA5E42BADA9FD96018B48B452AF "点击放大")按钮，在弹出的窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/zQhdZPDFSL6cAdW7W4hjJg/zh-cn_image_0000002792000940.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=099635F9D88306F0AA005F006CACB9EBA8337E1BDB52DE77BEF2CB3F1A759D07)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. 日志组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/XwdSy8tJREOsZnz81WlsVg/zh-cn_image_0000002820720883.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=286A0ACF9013892C9383B75224A50EEB486A9AA3247C6CD6AA5D1DBA9711C37B)按钮，将弹出两个选项**：清除控制台日志** 、**清除设备日志**。

* **清除控制台日志** ：清除HiLog窗口日志缓存。日志组件将重新从设备端日志缓存读取日志消息，因而执行清除操作前已保存在设备端日志缓存的日志消息会显示到HiLog窗口中。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/RH9SPl34RpKS2NxhWbac6w/zh-cn_image_0000002791840948.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=363CF92BC12287F99FA735483F0C91617ADB4D0F1E552F4FDC73E8B178D7B0C9)
* **清除设备日志** ：清除设备端日志缓存。此操作将清除设备端日志缓存和HiLog窗口缓存。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/T2amZPsWTaK75vcRUnefTg/zh-cn_image_0000002820720899.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE80C6C418FF85724A461682F3088BBE11FEE4D4B5DA9F4A5189DA7E41B1FBFA)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

进入**文件 > 设置 > 扩展 > HiLog Console** 面板，或点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/f7Psk3WfRLyDTlLE5HHUng/zh-cn_image_0000002820680905.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C9BCFF85E78074B69679209AD8CCF3C5E02BBBBFA7C151CA0072511A0178A2A "点击放大")图标，选择控制台设置 > 缓冲区，默认缓存大小为4096KB，变更缓存大小后实时生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/h_LEligaSH-SxVsT6w6h3w/zh-cn_image_0000002820680881.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=28DAA2BF99EF9F641E3CBB990459A9B6A679FCCF3BBBE60DB6CB2F0612C974DE)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/X9R0ANE9TZKTS3HLVOx85g/zh-cn_image_0000002792000934.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=47553FA52D46BDE927ACF4403CDE3C7962E8952FD2AC1CA44CE4CAFB5E30F815)

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/3gCP_7BVTRm1Tn40ovkw0Q/zh-cn_image_0000002792000930.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BB3D7E9A1264E1EA49CE3CBC93AC4F643673B25B331AB6131E4DEFD6300AEAE)

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/6R38fQy-TW6jTtIo1N-TIA/zh-cn_image_0000002792000936.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AD718A7884277B0FB50C335BA8A2C21905F1E3C0CCFAB34AE3EB94E0CF5760F)

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

