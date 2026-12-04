# 如何解决编译报错" Error: 'icon' value `$media:icons` invalid value."的问题

**Q：如何解决编译报错" Error: 'icon' value $media:icons invalid value."的问题？**

**A**：编译报错。

```text
ERROR: Failed :entry:default@CompileResource...
ERROR: Tools execution failed.
Error: ref `$media:icons` don't be defined.
Error: 'icon' value `$media:icons` invalid value.
at D:\project\process_profile\default\module.json
Detail: Please check the message from tools.
```

报错原因：引用的资源不存在时，编译错误指向build目录中的文件路径。

常见场景：

1. 资源文件未添加。
2. 资源文件被意外删除。

解决方案：根据报错的资源ID全局搜索，使用右上角的查找按钮，确认报错的资源是否存在。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/WRGoGuxGSBKCZziRhSCkaA/zh-cn_image_0000002804575767.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=A67EBF8E2C27667C3C64EF77CC902448790B538A40EBB2F7F76EFF8526E5B38A "点击放大")

