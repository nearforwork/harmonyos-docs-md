# 如何解决Windows系统使用DevEco Studio时SDK卸载失败，报"Unable to rename the file. Cause:Unable to delete D:\xxx\default"错误

**问题描述**

Windows系统使用DevEco Studio时，SDK卸载失败，提示错误信息。

Unable to rename the file. Cause: Unable to delete D:\\xxx\\default.

**解决方案**

1、启动任务管理器。

2、切换到"性能"选项卡。

3、点击下方"打开资源监视器"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/UxYDZZ1BSVaOogGQG7nHew/zh-cn_image_0000002624638340.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=37F0241AD71D0B7E14A4F9C85302E0FB0BF395347295607FC0D253172D446828)

4、将路径 D:\xxx\default 粘贴到关联句柄窗口右侧的搜索栏中，按回车键搜索占用的进程，然后结束该进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/VvN4o-pBTOO4X2cbS4Iceg/zh-cn_image_0000002654837745.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=291A82752434DA00A1D1C0D51A0A4B0D363FE83DADC2065E4F1B1498BE6ABE6E)

