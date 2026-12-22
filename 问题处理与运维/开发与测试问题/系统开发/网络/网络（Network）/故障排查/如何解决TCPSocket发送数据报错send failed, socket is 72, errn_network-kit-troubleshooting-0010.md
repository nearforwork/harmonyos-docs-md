# 如何解决TCPSocket发送数据报错"send failed, socket is 72, errno is 32"

## 问题现象

使用TCPSocket给打印机循环发送文件数据时中途报错：[socket_exec.cpp:2654] send failed, socket is 72, errno is 32，但是使用Debug方式一步一步的执行可以发送成功，如何解决？

## 定位过程

* 通过TCPDump日志分析是否对端主动关闭连接。
* 检查是否循环发送数据量过大导致服务端处理不过来。

## 分析结论

通过抓取TCPDump日志进行分析，关键日志如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/NhXuFCG4RuK3mGCiH0P6Eg/zh-cn_image_0000002828410479.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F612C8C58A660F33CAAE9E3B7EDD2F301F6446DF58AABE4C722A87AEBD5003 "单击放大")

结论如下：

* 在非Debug方式下，打印机主动发了一个RST，服务端主动关闭连接。
* 客户端已经发了大量的包，打印机还在应答前面的包，服务端处理不过来了。

## 修改建议

* 减小每次发送的数据大小。
* 在每次发送完添加Sleep延时50毫秒避免数据堆积。

