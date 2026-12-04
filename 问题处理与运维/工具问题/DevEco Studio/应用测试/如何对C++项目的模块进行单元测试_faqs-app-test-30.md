# 如何对C++项目的模块进行单元测试

## 问题现象

创建一个Native C++项目，新建一个HSP模块，如何对此模块进行单元测试呢？

## 解决方案

从DevEco Studio 6.0.0 Beta5版本开始，支持[测试C++代码](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-instrument-test#section1617524564017)，由于C++的测试so无法直接在设备上运行，需要通过[Node-API](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/napi-introduction)的方式拉起，即通过ArkTS/JS语言拉起C/C++测试用例。

* [创建Native C++工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-napi-process#创建native-c工程)：在DevEco Studio中New > Create Project，选择Native C++模板，点击Next，选择API版本，设置好工程名称，点击Finish，创建得到新工程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/qADZuNK8SYuPIpO1tIcfuQ/zh-cn_image_0000002628569516.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5BC9A1DD76EA259C99F4022CAB889E653DFF0183B2817DEDAE36E80C1AFEF4B "点击放大")
* [创建](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp#创建)HSP模块：鼠标移到工程目录顶部，单击鼠标右键，选择New > Module，选择Shared Library，并在"Configure New Module"页面中输入模块名，图中为library，启用"Enable native"选项。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/bf9KlmFRTYKGmZPNHLpDDA/zh-cn_image_0000002658928839.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=71DFCB246F42B492D3B7FF248D258FA94380534FA9EFF1EAB17561AC661EB795 "点击放大")
* 在HSP模块library中进行C++测试，参考测试C++代码，鼠标右键单击工程目录"\library\src\ohosTest"目录，选择New > C/C++ File(Napi)，在ohosTest下生成cpp测试目录，在工程目录"\library\src\ohosTest\ets\test"下实现单元测试代码。

