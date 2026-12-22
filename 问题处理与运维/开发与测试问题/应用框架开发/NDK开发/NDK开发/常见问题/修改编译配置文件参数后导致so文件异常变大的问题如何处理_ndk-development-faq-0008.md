# 修改编译配置文件参数后导致so文件异常变大的问题如何处理

**Q：在模块级build-profile.json5里面添加"arguments": "-v -DOHOS_STL=c++_static"，本来是想要去除libc++_shared.so的，结果修改编译配置后，so文件还异常变大，该如何处理？**

**A**：可通过如下方式来优化编译后的so大小：

* 设置构建类型参数-DCMAKE_BUILD_TYPE为Release来去除调试信息；
* 设置cppFlags参数为-s来剥离符号表信息；
* 设置-DOHOS_STL来修改链接方式。参考[使用命令行CMake构建NDK工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/build-with-ndk-cmake)；
* 可以添加Os或Oz编译选项进一步减小大小。

以上参数可在模块级build-profile.json5中设置，设置"arguments"参数为"arguments": "-DOHOS_STL=c++_shared -DCMAKE_BUILD_TYPE=Release"，设置"cppFlags"参数为"cppFlags": "-s"。

