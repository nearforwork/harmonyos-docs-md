# DevEco Studio上使用生成NAPI功能时， 提示"Could not find usage of napi_module_register in napi_init.cpp."错误

**问题现象**

右键单击函数， 在弹出的菜单中依次选择 Generate... > NAPI， 生成胶水代码报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/yH4_1npaT5C9HmR0L6f2gg/zh-cn_image_0000002624478448.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BA933F2DB3071C2164F17EA44537FA42D40C31C1338D07F1990AEFEDE9F22F2)

**解决措施**

检查napi_init.cpp文件的RegisterEntryModule函数中是否调用了napi_module_register函数。napi_module_register的参数类型为napi_module*, napi_module初始化示例代码如下图所示。然后重新生成NAPI。

字段含义：

nm_version: N-API模块版本

nm_flags: 模块的属性标志

nm_filename: N-API模块的文件名

nm_register_func: 注册函数

nm_modname: 模块名称

nm_priv: 私有数据指针

reserved: 保留字段

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/EHqWdD3_T3CVzRGE_Nmp_w/zh-cn_image_0000002654797815.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=36B4A51A3FDB2D9FF714148795B6E56B6733CB50FDF8DE1AED666A4383B5A9F4)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/1HNi9hhGRx60lpRcN8ieWw/zh-cn_image_0000002624638356.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=9310BB2D85B59B1C870D37FBE47594F26F8C5CBB5DD32C0D4F454E0F9FB5BB8F)

