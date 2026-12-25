# DevEco Studio上使用生成NAPI功能时， 提示"Failed to generate NAPI, check the napi_init.cpp file and try again. "错误

**问题现象**

右键单击函数， 在弹出的菜单中依次选择 Generate... > NAPI， 生成胶水代码报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/kpz106SdQ1-gnVVxQHnumw/zh-cn_image_0000002624638354.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2442CA93B35A281635E1C102D3E2C086180D785987113451B63DCDA8B992DD2)

**解决措施**

检查napi_init.cpp文件的Init函数中是否初始化了napi_property_descriptor变量。没有初始化请添加napi_property_descriptor desc[] = {}; 然后重新生成NAPI。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/QKuz1co3SKeO4uW20sL4Sg/zh-cn_image_0000002654837759.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=65835BC1A0AFD0D66E634A41A183FDCEA4814C4E905D37A6938B87F280B2A827)

