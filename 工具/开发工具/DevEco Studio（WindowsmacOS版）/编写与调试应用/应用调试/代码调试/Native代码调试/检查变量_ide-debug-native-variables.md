# 检查变量

调试时，在"Variables"页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击"Edit Configurations..."打开调试配置，在 native 调试配置界面中勾选"Show static/global variables in the Variables Pane"，调试过程中变量列表会展示全局/静态变量。

## Simplify STL

在菜单栏点击"File > Settings（macOS为DevEco Studio > Preferences/Settings） > Build, Execution, Deployment > Debugger > C++ Debugger"，通过勾选"Display STL variables as visualization in the Variables Pane"在变量列表中展示简化后的 STL 变量值，或去掉勾选以展示其原始结构。

## 变量监视

在"Watches"列表中输入表达式，然后点击Add to Watches 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/t9kuoIfcRJSUO0LBm7WqDQ/zh-cn_image_0000002821823885.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD2D6F76CB52B7E84C567302B119787FAD044F3A378EB8201648402273D4F471)，或在某个变量右键菜单中的"Add to Watches"添加监视的表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/w0j2xgL5SayApYW_1Qfovg/zh-cn_image_0000002793023940.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=399EAA50CA82F67CF8441D4803153E772404E0023E60989ED6B1E8A9F54093A6)

## 表达式求值

通过点击"Evaluate Expression..."按钮，或Watches 页面中的输入行中，输入表达式进行计算。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/Io6oKyXQSC6821bA3dP2qA/zh-cn_image_0000002821743879.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD2075F669FCA95EDFA41E9778F9E04E403E8E0231AE44F68C2329325F5F0C2C)

## 查看十六进制视图

在"Variables"页面点击鼠标右键，弹出框中选择"Show As Hex Values"，此时页面中的整型变量会以十六进制进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/-BzWxz54Tha-WVMp2YgtXQ/zh-cn_image_0000002792863978.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6C16B4C06CAE1C1A979435D1591FB1489C25518FE370D68C97C8017634DF3D0)

## 查看函数返回值

当使用"Step Out"从一个函数内步出后，变量列表中的"ReturnValues"会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/iXYdvMOwQWi_ioCbtRNK6A/zh-cn_image_0000002793023936.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=18C954C0410B48610C60115A810578E2E2525F7A3CE7D74E9AF9296CF8B5B511)
> 说明
>
> * 无法查看长度超过64位的数据结构。
> * 无法查看引用类型返回值。
> * Step Out返回的位置存在断点时，无法查看函数返回值。

## 其他说明

对于特定类型的变量，还支持查看bitmap预览、查看较长的字符串等功能。

* ...View Bitmap：支持在调试时查看bitmap预览。


* ...View：支持展开查看较长的字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/tYH9DbiGSxSICtNwFl_TnQ/zh-cn_image_0000002821743881.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=654D07162FB8E02CD0824DF47BB505EA8E676E000652CCB60D6864D04860201C)

