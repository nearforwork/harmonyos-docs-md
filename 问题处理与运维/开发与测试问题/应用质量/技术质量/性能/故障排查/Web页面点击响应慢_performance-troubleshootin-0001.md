# Web页面点击响应慢

## 问题现象

点击应用页面按钮或其他内容，等待一段时间后界面才有变化，响应慢。

## 定位过程

1. 使用DevEco Studio Profiler的ArkWeb分析模板抓取该网页加载过程的Trace。响应时延类问题需要确定响应起止点。起点是应用收到手指离开屏幕事件时，可以通过查看UserEvents泳道或者应用主线程Trace点DispatchTouchEvent xxx type=1来确定。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/rUMNFLacRZuKPueQP39P4w/zh-cn_image_0000002762129716.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=A54714311E86CBDE34E9E88197A42EFE49AEDF8FE43F67AEC6E510B68AD5D185 "单击放大")

   点击响应时延的终点为应用界面开始变化的时候，由于非连续不稳定的vsync信号不一定导致界面上的渲染行为，取终点为渲染服务render_service连续稳定渲染的第一帧vsync信号，如下图所示，可看到响应时间为875.9ms左右。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/tleWYVtzQvSNJkJVED9cpw/zh-cn_image_0000002762289636.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=90C1C2BB890D2F5B680152749B1B9FAE2587958E463338104A9DC6568B98F721 "单击放大")

   查看应用主线程运行状态，应用大部分时间处于Sleeping状态，未有持续长时间Running的情况。同时在上图render_service连续稳定渲染的第一帧vsync信号之前仅发现几帧vsync信号，UI绘制过程并没有高负载情况。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/pshbJk5bQxiiq6znQSi6QQ/zh-cn_image_0000002762129742.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=815E0E5F1C5A2930BA9521BC8A13C341E997BE56F07D2035F8ACC871D27BACA5 "单击放大")

   查看该过程CPU上运行的进程信息，发现运行时间较长的为lication:render、NetworkService、Chrome_IOThread，属于Web渲染、网络请求相关的线程，推测加载耗时主要在Web端。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/jly_siBlQcqlOhwvJPrjtQ/zh-cn_image_0000002762129748.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AC40D9B87390724FC2D395F17385A29578F8502126364B77DC993F644FAE54E "单击放大")
2. 使用DevTools工具抓取、分析该加载过程的性能，起点为点击操作，终点为界面发生变化的第一帧，如下图中可以看到从点击到页面变化的时间间隔为813ms左右。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/8bvMSI1qQMKTCj7cY9EQiQ/zh-cn_image_0000002791648545.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE0C6A2371F0032D210A205897144D73D95C5018BC15B35F4F87B341DA8FE736 "单击放大")

   该过程耗时可能包含以下情况：
   * 网络请求、网络资源下载耗时长：如上图例中，点击操作后应用首先进行安全认证的网络请求，该部分主要耗时集中在发送请求到收到响应部分（106ms）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/RLCkQRgmRgqCJckEw7jmtw/zh-cn_image_0000002762289670.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9515D0B8BB923349A0BC80D6AC4A705CB5CBF7455EAA984478031ABA4E29264 "单击放大")

     然后应用请求loginActivity页面，下载该页面的相关资源，该部分耗时380ms左右，主要耗时为与该页面的连接（134ms）、发送请求到收到响应（96ms），以及页面资源下载（147ms）。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/mUYJaL6ESle7iZVQUJaDrg/zh-cn_image_0000002791528333.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=309F1EF9D630E8B178208249D4C0C987248CC9A12458B3BA3772363099ECC58F "单击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/zee8mTDAROe0tYAo8OeCuw/zh-cn_image_0000002791648557.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B6AF1EEA6DD4D2FC383BAED66FDBC9453F0D10943BBB41460CDA4700ED03053 "单击放大")

     最后应用请求loading.gif加载中图标资源并显示，该部分耗时169ms。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/698vj-hZT2if-TC0QI3l4Q/zh-cn_image_0000002791528353.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=B40DA2DCC3FC535A5654286F273DA8632D81DBC1274B723A8EECBB433E64B8D7 "单击放大")
   * JS代码运行耗时长：如下图中，网页处理点击事件时，JS代码get函数执行耗时较多（337.34ms），导致响应时间长。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/RV9YnY1iSB-D7wriCbwqJA/zh-cn_image_0000002791528357.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=D97D8B6C4AC97E7BC35BBBFE9B1EEE65AD76748021C05B0117F572845166B5BB "单击放大")

## 分析结论

导致Web页面点击响应慢的原因可能有：

* 网络请求、页面下载资源耗时较长。
* JS代码运行耗时长。

## 修改建议

* [预下载优化](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-web-develop-optimization#预下载优化)。
* 优化JS代码逻辑。

