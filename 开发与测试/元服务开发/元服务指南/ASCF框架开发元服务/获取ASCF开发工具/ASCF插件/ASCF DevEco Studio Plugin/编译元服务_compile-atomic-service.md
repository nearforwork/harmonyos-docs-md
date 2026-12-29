# 编译元服务

开发者点击右上角运行按钮，就可以自动编译运行元服务。重新构建也会重新编译元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/lca4gqNMQtyGaGxldOEZQQ/zh-cn_image_0000002839125505.png?HW-CC-KV=V1&HW-CC-Date=20261221T030333Z&HW-CC-Expire=31536000000&HW-CC-Sign=301FD79AEC369E3D32EA242DBCB55200EA6109A73979C35C40E5E09D6E0FD49F)

## ASCF构建产物说明

ASCF构建后会将ascf/ascf_src的内容编译到entry/src/main/resources/rawfile，分包编译到ascf_build目录下。

然后使用hvigor，在release模式下将项目编译为APP包（默认保存位置为build/outputs/default/AscfTodo-default-signed.app）。在debug模式下将项目编译为HAP/HSP（如果存在分包，主包默认保存位置在entry/build，分包默认保存位置在ascf_build/subPkgName/build下面的HAP和HSP）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/YRzfZe1YQz-Rel3cFMRqyg/zh-cn_image_0000002839205523.png?HW-CC-KV=V1&HW-CC-Date=20261221T030333Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D728CB3F4D916CD5EA4A9B92A9D4C0F2756818B9540E13EFB9EB1B4A55609C9)
> 说明
>
> * ASCF构建产物为HarmonyOS元服务的HAP/HSP/APP包，产物遵循HarmonyOS的[注意事项](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-compile-build)。
>
> * 请注意代码资产保护。ascf/ascf_src目录编译时会被打包进rawfile产物中，由于构建产物中包含JS源码，因此请勿将敏感信息存放在该目录下。
>
> * 以debug模式构建的包中的js默认会包含sourcemap内容，可以使用命令行指令中devtool参数关闭。请勿将debug包发给不信任的人，避免源码泄露。

控制编译元服务的行为，可以通过修改项目根路径下hvigorfile.ts文件中plugins字段的ascfPlugin方法中添加参数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/95SEy2gPQiOYcxWwRpivsw/zh-cn_image_0000002811005620.png?HW-CC-KV=V1&HW-CC-Date=20261221T030333Z&HW-CC-Expire=31536000000&HW-CC-Sign=7685A71418F6FE5625B1B7D792D867D5B9AD01EFAD1F0B92215B815B6C2E6EB2)

使用参数可以参考[命令行指令选项](https://developer.huawei.com/consumer/cn/doc/atomic-guides/run-ascf-cli#命令行指令选项)。
> 注意
>
> compilerOptions参数表示编译模式，默认为babel模式，目前还支持swc模式。
>
> skipAscfCompile参数可以跳过hvigor插件编译，防止覆盖命令行编译的结果。

