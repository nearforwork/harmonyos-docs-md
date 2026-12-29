# 检查变量

调试时，在"变量"页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/nsdA84iATji6L4jsF8Z1nw/zh-cn_image_0000002838446995.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=245D882A0124252EE9C098995C14556D2E83447F7778E79DB22AFCD881669DAF "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/KbIsiaM-RqGmwYGhRqO7Jg/zh-cn_image_0000002810327050.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0F0F1DB5CDE828D234F6045FE03EDB336D81F304B09DA100C6415207207CA79)按钮打开配置界面。在**调试器** 中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/-8mc4E99QXqGtux9HHYezA/zh-cn_image_0000002838366981.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A9C64F4D45C2DFD4E13BC8B7B72ED453E72F99420D1B7669803E154DC73D8A1)

## 查看函数返回值

当使用"Step Out"从一个函数内步出后，变量列表中的"ReturnValues"会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/J69RQNxGTfmkMl_ZejYPhg/zh-cn_image_0000002838446993.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=771B632CEE6EAEC16394D068267841E69274AAD0BAACFA3BE9EF99C5726114F4)
> 说明
>
> * 不支持查看长度超过64位的数据结构；
> * 不支持查看引用类型返回值。

