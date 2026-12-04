# 检查变量

调试时，在"变量"页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/aU5bFOMSQjCFTvroqtUbTQ/zh-cn_image_0000002820680871.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=D476A30E5E77BAE5D72B321BE7F7F4B9FEAFB8B01CAE20C531C8FDB4A432E700 "点击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/70mpDZhiSx2OHnTHUKgK9A/zh-cn_image_0000002791840940.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=49AD77CEFEF27EF6F645B545F6A3EBFB5C01600977A55C3E198325CA905D6A6C)按钮打开配置界面。在**调试器** 中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/4Hpz4DVoRBGKbb5r5TyV-Q/zh-cn_image_0000002820680877.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE3CF9B16E0072E46AF8BEA1985C9BC854A785A94957F96599F8902BA1715942)

## 查看函数返回值

当使用"Step Out"从一个函数内步出后，变量列表中的"ReturnValues"会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/1_9LkFCfT7Gf58qnVqF4uA/zh-cn_image_0000002792000912.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=070884F107466D499840F87A2D6E4EFD0F71819C88132FBD024DE4189B978FEF)
> 说明
>
> * 不支持查看长度超过64位的数据结构；
> * 不支持查看引用类型返回值。

