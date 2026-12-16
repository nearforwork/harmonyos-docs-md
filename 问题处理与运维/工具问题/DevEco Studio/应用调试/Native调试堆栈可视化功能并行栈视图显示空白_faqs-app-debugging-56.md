# Native调试堆栈可视化功能并行栈视图显示空白

**问题现象**

使用Native调试堆栈可视化功能时，如果在任意两个页签之间来回切换，可能会遇到并行栈视图界面显示为空白的情况。

**解决措施**

导致该问题的原因可能是电脑GPU不兼容，或在云桌面的场景下使用DevEco Studio。

在DevEco Studio中**双击Shift** ，在弹出的窗口中搜索**Registry** ，**在Registry** 页面中勾选**ide.browser.jcef.gpu.disable**项，关闭窗口并重启DevEco Studio即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/Filq1w2JRxCtBUVE0qXKCg/zh-cn_image_0000002624638710.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=208D84FDF7A73BF63793732C4AAABBE8816B3DC62D5CA6D073ABE5E3BD703714)

