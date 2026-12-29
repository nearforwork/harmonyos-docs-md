# 启动调试

支持debug模式启动调试，启动调试前选择对应的设备进行调试，可参考[debug启动调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-debug)。

在启动调试前，点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/CklgqYaWRkqfDNgCg2MUOw/zh-cn_image_0000002810327202.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=47873FD170635AB28275BF02EE48B642D85CFA75137A4FF94516EB27F3F01ABE "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/EXWvQtxoTv-cCN0__1YSgQ/zh-cn_image_0000002810167220.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=17F2592ACD07D7EEC438851F4A3C003DE786EFD4B53FDF48BB31F26EB6AA34B6)按钮打开配置界面。在**调试器** 中选择**调试类型**为Dual (ArkTS/JS + Native) 、Native 或Detect Automatically，设置调试代码类型为C/C++。
> 说明
>
> Detect Automatically类型会根据当前工程是否为Native工程判断是否启动Native调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/2J_OV_oIRYe5so8NpxbfJQ/zh-cn_image_0000002810327204.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=05B7C516A9DC9F97A15CAD2CC34F85615A7120DAB61A9588A26A3285F68098CF)

**调试器**中还支持自定义以下配置：

* **查看静态/全局变量：** 勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。
* **符号表路径：** 在**符号目录** 页签，点击**+**，可以添加符号表路径，即带有调试信息的so库。例如，您可以先编译带有调试信息的so库，然后将其调试信息裁剪掉，在设备侧运行无调试信息的so库，调试时将带有调试信息的so库路径添加在这里，可以实现对该so库的调试。
* **预设调试器命令：** 在**LLDB启动命令** 页签和**LLDB附加命令** 页签中预设lldb命令。在**LLDB启动命令** 页签中的命令会在LLDB调试器启动之后立即执行，在**LLDB附加命令**页签中的命令会在LLDB调试器成功attach到进程之后执行。

* **日志通道** ：在**日志目标通道**中设置LLDB日志输出格式，以冒号分隔的条目列表，每个条目都以一个通道开头，后跟一个以空格分隔的类别列表。

