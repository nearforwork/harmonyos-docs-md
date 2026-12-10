# 使用TSan检测线程错误

TSan（ThreadSanitizer）是一个检测数据竞争的工具。它包含一个编译器插桩模块和一个运行时库。TSan开启后，会使性能降低5到15倍，同时使内存占用率提高5到10倍。关于TSan的检测原理请参考[TSan](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-tsan-detection)。

## 使用约束

* ASan、TSan、UBSan、HWASan不能同时开启，只能开启其中一个。
* TSan开启后会申请大量虚拟内存，其他申请大虚拟内存的功能（如gpu图形渲染）可能会受影响。
* TSan不支持静态链接libc或libc++库。

## 开启TSan

可通过以下两种方式开启TSan。

### 方式一

1. 点击**Run > Edit Configurations >** **Diagnostics** ，勾选**Thread Sanitizer**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/jAKyKuV-TnGkILS6SLZLkA/zh-cn_image_0000002793023756.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=7609B09A51F962610BC78917755F27E2B86E457EE896F93E3B60F0D7C64693A6)

2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为"-DOHOS_ENABLE_TSAN=ON"，表示以TSan模式编译so文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/pwVE6cRcS-ikmd5YFWr9Fw/zh-cn_image_0000002821743707.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7591AD125F1DC38B8DAEF43CB17D045D6F031AC1281E4EAE644F0F49C434001)

### 方式二

1. 修改工程目录下AppScope/app.json5，添加TSan配置开关。

   ```json5
    "tsanEnabled": true
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/JLz6JpLwTYeUOnfWUjHIzQ/zh-cn_image_0000002792863800.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=31540E4FE0136BF3368FC6CEAA6BA8BD9810EA5D2281520702582CAD7847ADDA)

2. 设置模块级构建TSan插桩。

   在需要开启TSan的模块中，通过添加构建参数开启TSan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

   ```json5
   "arguments": "-DOHOS_ENABLE_TSAN=ON"
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/8IHPxUsARtWMDoSS1nfLkw/zh-cn_image_0000002821743705.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BDAF615E9A58B6D595E7D353AEC3519AF2F152CF2355A96EF4F2ADEFD690DA1)

## 使用TSan

1. 运行或调试当前应用。
2. 当程序出现线程错误时，弹出TSan log信息，点击信息中的链接即可跳转至引起线程错误的代码处。日志中的异常检测类型请参考[TSan异常检测类型](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-tsan-detection#section1180812915516)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Cm8_w-dxRuuLGuR_ybffJg/zh-cn_image_0000002821743703.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=84C7C6C76AA572A932B20052609F7CE48EFE6D44CE6E2C280EB1DC0D177D1E30)

3. 如果是release应用，本地无工程代码，可以使用AnalyzeStackTrace功能，提供要解析堆栈的so，解析结果为源码地址。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/vPDvfBzWQXKT-5h2bDd7zg/zh-cn_image_0000002792863798.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EADF2A01F27A4C9E182F6049F30A0C3E8859E570965314909B2CD457704B751)

