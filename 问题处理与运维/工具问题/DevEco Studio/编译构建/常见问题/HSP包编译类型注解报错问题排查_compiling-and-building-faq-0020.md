# HSP包编译类型注解报错问题排查

**Q：如何解决编译报错"The inferred type of 'xxx' cannot be named without a reference to 'xxx'. This is likely not portable. A type annotation is necessary"的问题？**

**A**：HSP生成的.d.ts声明文件缺少类型注解，因为原始文件中未注明类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/XVmh2aZQSP6CJYnPp8NKEw/zh-cn_image_0000002772860978.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8C5143A959FBA57D5F169DB3468A8B5E07494BB04A376FF379BD065D26BBFE4 "点击放大")

在报错位置添加类型注解。

