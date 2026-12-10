# 检查变量

调试时，在"变量"页面查看变量，支持查看全局/静态变量、寄存器变量和局部变量。

## 查看全局/静态变量

点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/f8hpz6y6Sa604sgYrj8HoA/zh-cn_image_0000002827031129.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=87BEC1635EB7B07C726A093E06F2418CDF0E5E96AD120793CFD4D6EFC9F9AF7D "单击放大")按钮，在菜单中点击**Application** 并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/MEawqu0pSoK1fgPKJkx3TQ/zh-cn_image_0000002798751158.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=D38FC03C313D477CB7B78A1479D652C2252A5F8CE86D470BD3A96F4DDD0952E6)按钮打开配置界面。在**调试器** 中勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。

## 变量监视/表达式求值

通过在变量页面的输入框输入需要监控的变量或变量表达式，在每次程序停住之后会计算表达式的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/A0pLBpeKT9O_CV6t-SxmAQ/zh-cn_image_0000002827191083.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0D4864C5FA63234E2ABA5761994F5C25BC03DCF0D60CB2876D7AAECFFDFAC48)

## 查看函数返回值

当使用"Step Out"从一个函数内步出后，变量列表中的"ReturnValues"会展示所步出函数的返回值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/hGsQd_Q2SpmjP72VPwc2sw/zh-cn_image_0000002798591240.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B8BA0E6A29573E048C703BA6136F7DC4371FF69B71FFE7EC6686A3DB98EEF9C)
> 说明
>
> * 不支持查看长度超过64位的数据结构；
> * 不支持查看引用类型返回值。

