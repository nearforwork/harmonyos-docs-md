# Profiler窗口无法加载

**问题现象**

Profiler窗口提示"There is already a Profiler running."。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/JKaBmeU3SumNMsaypFe19Q/zh-cn_image_0000002624478812.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB073E54010C734585B206842EB4E60DD365889A07DED1531F1AC87DE241DF99 "点击放大")

**问题原因**

Profiler仅支持单例模式，即同时打开多个DevEco Studio只支持运行一个Profiler。

**解决措施**

* 关闭当前的DevEco Studio，使用能够正常展示Profiler界面的DevEco Studio。

* 关闭其他的DevEco Studio，然后点击当前DevEco Studio中"There is already a Profiler running."提示，等待Profiler界面重新刷新。

