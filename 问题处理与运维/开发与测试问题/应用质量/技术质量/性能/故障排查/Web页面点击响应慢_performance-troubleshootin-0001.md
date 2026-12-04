# Web页面点击响应慢

## 问题现象

点击应用页面按钮或其他内容，等待一段时间后界面才有变化，响应慢。

## 定位过程

1. 使用DevEco Studio Profiler的ArkWeb分析模板抓取该网页加载过程的Trace。响应时延类问题需要确定响应起止点。起点是应用收到手指离开屏幕事件时，可以通过查看UserEvents泳道或者应用主线程Trace点DispatchTouchEvent xxx type=1来确定。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/fXy0V0YgRj6C8TjBbeNtQg/zh-cn_image_0000002762129716.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=277E8CA91B4FC76CACA8E013C1BC804D3D0A7D9133E009463A1F0636901BBD88 "点击放大")

   点击响应时延的终点为应用界面开始变化的时候，由于非连续不稳定的vsync信号不一定导致界面上的渲染行为，取终点为渲染服务render_service连续稳定渲染的第一帧vsync信号，如下图所示，可看到响应时间为875.9ms左右。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/_5lHLA9_RMKRpB2OnaUdgw/zh-cn_image_0000002762289636.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=82441EAAB2F09F8029CF1CBB1016787770806EB8896DBB685B732FA77FBE21B3 "点击放大")

   查看应用主线程运行状态，应用大部分时间处于Sleeping状态，未有持续长时间Running的情况。同时在上图render_service连续稳定渲染的第一帧vsync信号之前仅发现几帧vsync信号，UI绘制过程并没有高负载情况。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/MzeM9zS8Tw-MRPDfU3tXOQ/zh-cn_image_0000002762129742.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B4D6C2A781FF9B58C1D33BAA836F95A506ACE860AB59E67C0675E4026B97B2D "点击放大")

   查看该过程CPU上运行的进程信息，发现运行时间较长的为lication:render、NetworkService、Chrome_IOThread，属于Web渲染、网络请求相关的线程，推测加载耗时主要在Web端。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/k-bI2rs7Ti27yzrOpltHWQ/zh-cn_image_0000002762129748.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8EC7FD954D983D542493332C693E0549C597858410542B838E83B146D01FE76 "点击放大")
2. 使用DevTools工具抓取、分析该加载过程的性能，起点为点击操作，终点为界面发生变化的第一帧，如下图中可以看到从点击到页面变化的时间间隔为813ms左右。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/Cpogcds9TOiseZu9CKIKvQ/zh-cn_image_0000002791648545.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABC8E441DA96BD717DADD7DC28655858B409D7C9C03E55E81A57157CAB7048C0 "点击放大")

   该过程耗时可能包含以下情况：
   * 网络请求、网络资源下载耗时长：如上图例中，点击操作后应用首先进行安全认证的网络请求，该部分主要耗时集中在发送请求到收到响应部分（106ms）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/8EUSDoNeQNCJrywO3Z3Y6A/zh-cn_image_0000002762289670.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D275DF914A38D906057BC761B59AE9B16B73D5CB2BC33CA16E539C441AB21FE "点击放大")

     然后应用请求loginActivity页面，下载该页面的相关资源，该部分耗时380ms左右，主要耗时为与该页面的连接（134ms）、发送请求到收到响应（96ms），以及页面资源下载（147ms）。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/j4vteUQDTjCKqbJ84Hq8NA/zh-cn_image_0000002791528333.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=24ED7DE79F58D6DD8FB2C9B6B4DB9FD657BEDD5DA1B724E485BD1D919F9F9BC3 "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/iMlYZlK9QcSbSgs0vt3Tsw/zh-cn_image_0000002791648557.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE8FD2CDFE1A73C9B40336B0D79B8B6C5C4F11B522E4D37ADE5725DFCA90D985 "点击放大")

     最后应用请求loading.gif加载中图标资源并显示，该部分耗时169ms。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/z7xDGqEcRT6ZJHbexfcEsw/zh-cn_image_0000002791528353.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=F157919155CC8F74FE43FA1E84A03C94717D6A4F27E8E5007379F3B9EF734682 "点击放大")
   * JS代码运行耗时长：如下图中，网页处理点击事件时，JS代码get函数执行耗时较多（337.34ms），导致响应时间长。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/Nw5KCdsQQHC-0McQGQe6-w/zh-cn_image_0000002791528357.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA19C8D56C45C6593EF17B855031F40696331ACFD8376C0E21810971907EC4CD "点击放大")

## 分析结论

导致Web页面点击响应慢的原因可能有：

* 网络请求、页面下载资源耗时较长。
* JS代码运行耗时长。

## 修改建议

* [预下载优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-web-develop-optimization#section11708113212514)。
* 优化JS代码逻辑。

