# DevEco Studio上使用生成NAPI功能时， 提示"Could not find usage of napi_module_register in napi_init.cpp."错误

**问题现象**

右键单击函数， 在弹出的菜单中依次选择 Generate... > NAPI， 生成胶水代码报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/yH4_1npaT5C9HmR0L6f2gg/zh-cn_image_0000002624478448.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C06217565D9285DCF19275D203F79EBFBF94008842FA4320BBBDF7CBA8E59CB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/EHqWdD3_T3CVzRGE_Nmp_w/zh-cn_image_0000002654797815.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=F76CBE1ED83B699FEC02D13C39F0E170AFA76B7DF66F67AED5EFF0DC857C4615)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/1HNi9hhGRx60lpRcN8ieWw/zh-cn_image_0000002624638356.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CFE317B4CD79BFCF51D549DC59C168044DD76313BA0D25D9376E1D164A0BE1A)

