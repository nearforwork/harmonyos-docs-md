# 预览报错"Node service error detected.Reinstall DevEco Studio to fix the error. "

**问题现象**

预览启动失败，PreviewerLog窗口显示错误信息："Node service error detected.Reinstall DevEco Studio to fix the error."。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/GhjjLZx5SS6QP97LNb4pQw/zh-cn_image_0000002654797823.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=60B4F58B991E796AF295D1D356A97EA30B4619E3480FC88B923C433E84D545E0 "点击放大")

**解决措施**

* 方案一：DevEco Studio的内置文件已损坏，请重新安装DevEco Studio。
* 方案二：hosts中关于127.0.0.1的配置项有误，请检查hosts配置是否存在127.0.0.1 localhost的配置项。
  * Windows平台配置文件：C:\Windows\System32\drivers\etc\hosts。
  * Mac平台配置文件：/private/etc/hosts。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/kcvdBSbISCSjTA7ojyC9YQ/zh-cn_image_0000002624638364.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=A459B937AC5435E6A1DDB57C725B16A1F9D5B01E60E8E304691FB079D865E68F "点击放大")
* 方案三：尝试重启winnat服务（Windows平台）。 以管理员身份打开命令提示符或PowerShell，执行以下命令：

  1. 停止winnat。

     ```screen
     net stop winnat
     ```

  2. 启动winnat。

     ```powershell
     net start winnat
     ```

