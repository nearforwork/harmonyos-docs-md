# 检查变量

调试时，在"变量"页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/oRTBKOqARVaHMtek4mJ3vw/zh-cn_image_0000002827031129.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=7371789D0847DDF0FFC6F05354E36F2C16F2FD79EE7B61E271E4C52BF4D0C192 "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/kndifjGvQdijP-Edc2pHmQ/zh-cn_image_0000002798751158.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F257F2F347901069A56EE4D0F7DDA5C5BF88144E0F442AC1B48EF7B270731C7)按钮打开配置界面。在**调试器** 中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/Ie84SQt3Q3-VLICuZBFz9g/zh-cn_image_0000002827191083.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDEF81B8CA90BF789AA5D4CEFA17627ABFCF852E1A3268910BDF1AC91CBB0700)

## 查看函数返回值

当使用"Step Out"从一个函数内步出后，变量列表中的"ReturnValues"会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/Gq5PH2kRTJ6l5Bqom1su7Q/zh-cn_image_0000002798591240.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=8433455B1F596D489E03DD6D988FDDBC41A929AD6BBF100353D3251F6D18C253)
> 说明
>
> * 不支持查看长度超过64位的数据结构；
> * 不支持查看引用类型返回值。

