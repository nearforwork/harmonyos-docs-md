# 检查变量

调试时，在"变量"页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/GJnv-iZiR1qFX-2eu91VTw/zh-cn_image_0000002838446995.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D11D04A4A8A5F092FA22CC05B518F35E065705094F20B8EA304F3011C21CF8F "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/wcXsfr9dSXCocDAWNg5BEA/zh-cn_image_0000002810327050.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=83F3579D19657185CD8BF090E26F50715A4F41DB51FCD8DE35B975B6EC8DB766)按钮打开配置界面。在**调试器** 中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Ds3yiCVJRTG2j4Y21EobKw/zh-cn_image_0000002838366981.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9CE4226071A7C3E2FF726A30C554EB78C0D1802DA90382D38736BD7B54D88D1)

## 查看函数返回值

当使用"Step Out"从一个函数内步出后，变量列表中的"ReturnValues"会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/5_3UBqzdRL2qZgYpwuwykA/zh-cn_image_0000002838446993.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAEADF2C922B3F446464840D50F7A1700CFDC3B1D536C2E60FE531DC71131C4B)
> 说明
>
> * 不支持查看长度超过64位的数据结构；
> * 不支持查看引用类型返回值。

