# DevEco Studio上使用生成NAPI功能时， 提示"Unsupported parameter type."或 "Unsupported return type."错误

**问题现象**

右键单击函数， 在弹出的菜单中依次选择 Generate... > NAPI， 生成胶水代码报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/QZaQGYPsSIac-jm7MZI--Q/zh-cn_image_0000002624478446.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=597A8000E32A80EFEB35F14D4A85D520CBABDB87E7CD8B2A25110EF624BAB030)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/n5pdNHijROWc7yDZagAFQQ/zh-cn_image_0000002654797813.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=376B5981A61ACE6006C0704B684C29D1ACEED6E370A11CA2758594F537D20936)

**解决措施**

修改NAPI函数的参数或返回值类型。

当前支持的类型（JS 和 C++ 的类型映射关系）：

* void：void
* number: int, int32_t, uint32_t, int64_t, uint64_t, double（float不支持，NAPI接口不支持）
* string: char*, char16_t*, const char*, const char16_t*, char, char const, const char, std::string
* boolean：布尔值
* 用户自定义结构体类型: C++用户自定义结构体类型 class（不包括系统库的类）
* Array<>: std::vector<>, std::array<> （支持std::vector<>和std::array<>的嵌套解析）

不支持的类型：

* 不支持模板函数
* 不支持模板类
* 不支持枚举enum
* 不支持联合union
* 不支持除了std::vector<>,std::array<>以外的系统容器，如iterator，set，map，list，stack等
* 不支持用户自定义类以外的系统库的类
* 不支持其他引用和指针
* 不支持函数类型的转换，例如函数返回一个回调函数
* 不支持auto类型

