# 调试Native子进程

从26.0.0版本开始，DevEco Studio支持调试Native子进程，包括[扩展进程（C/C++）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/capi-nativechildprocess-development-guideline)和[应用程序包集成bin文件开发的子进程](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hap-bin)。

## 使用约束

* 对扩展进程（C/C++）进行调试时，支持API 26.0.0及以上版本的2in1设备；对应用程序包集成bin文件开发的子进程进行调试时，支持API 26.0.1及以上版本的2in1设备。
* 通过OH_Ability_StartNativeChildProcess接口创建Native子进程时，不支持调试[隔离模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-child-process-h#oh_ability_childprocessconfigs_setisolationmode)（NCP_ISOLATION_MODE_ISOLATED = 1）的Native子进程。
* 通过OH_Ability_CreateNativeChildProcess接口创建Native子进程时，不支持调试[独立uid](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-child-process-h#oh_ability_childprocessconfigs_setisolationuid)的Native子进程。

## 调试配置

调试器会自动从模块编译输出目录查找符号文件。

```screen
<module>/build/<product>/intermediates/libs/<target>/<abi>/
```

<product>和<target>默认均为default，<abi>由设备架构决定（如arm64-v8a、x86_64）。

本地编译的so/bin通常无需额外配置。以下两种情况需要手动配置。

### 添加符号路径

**场景**：调试bin文件，或调试非本地编译的so文件。

打开运行/调试配置面板，点击**Debugger >** **LLDB Startup Commands** **> +**添加命令，支持添加多个路径。

```screen
settings append target.exec-search-paths "<符号文件所在文件夹路径>"
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/qqf7yt6KTSevt_-xcnTcBQ/zh-cn_image_0000002821822571.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF69B8BE09F77574ECF97699A504B87DC03198228993B57B33F0C9A551A6C94B "单击放大")

### 添加源码映射

**场景**：so/bin文件非本地编译时，编译路径与本地源码路径不一致，会导致断点无法命中，需要添加源码映射。

打开运行/调试配置面板，点击**Debugger >** **LLDB Startup Commands** **> +**添加命令。

```screen
settings set target.source-map "<编译时路径>" "<本地源码路径>"
```

* 编译时路径：符号文件中记录的源码路径，可通过dwarfdump或LLDB image dump symfile查看。
* 本地源码路径：本地对应源码文件的实际路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/ulLc9QTjTmqLzTO0jV13tQ/zh-cn_image_0000002792862658.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C94A7B669FD874AD4356EB16C2B4BE1FE4F16E7FDFAC73B87772F25EB550504 "单击放大")

调试过程中如果找不到源码文件，DevEco Studio也会在反汇编窗口顶部弹出通知，点击后可直接选择本地文件完成映射。

## 调试方式

通过attach方式对Native子进程进行调试，在attach窗口中直接选择子进程进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/nua6CQ0yRQyFufaldvHw_Q/zh-cn_image_0000002821742571.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=C61F69FDCB3903336B39C08FA96F52C8E8FD843CCC00B680B6D5A3634D13B2A8)

或者先attach调试主进程，再点击调试面板的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/zMBOoFWwTBOXJ7hAOWtvTg/zh-cn_image_0000002821742567.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=33BB1FF9145039E1B2169822880F1A4444150338535C7E0005BD33E264818C3D)，打开attach窗口选择子进程进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/WVmzlN7aT42PVAYXjRD8lw/zh-cn_image_0000002821742569.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=E710DAE38D8701C7AE45E8B57A47732B5E543FBE5634F1A9414B4D80AA68F00E)

## 常见问题

|问题|解决措施|
|:------------|:-------------------|
|断点空心圆、不命中|编译路径与本地不一致，添加源码映射。|
|调用栈只有地址、没有函数名|符号文件未加载，检查符号路径配置。|
|提示"找不到符号文件"|模块未编译或编译输出为空，重新构建项目。|

