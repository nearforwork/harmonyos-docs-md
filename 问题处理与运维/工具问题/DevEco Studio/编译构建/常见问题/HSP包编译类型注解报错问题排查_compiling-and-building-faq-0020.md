# HSP包编译类型注解报错问题排查

**Q：如何解决编译报错"The inferred type of 'xxx' cannot be named without a reference to 'xxx'. This is likely not portable. A type annotation is necessary"的问题？**

**A**：HSP生成的.d.ts声明文件缺少类型注解，因为原始文件中未注明类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/XVmh2aZQSP6CJYnPp8NKEw/zh-cn_image_0000002772860978.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A7032EF4D23E42D625F50EF57A03B3A86F912A617435AF39455731BA4647F43 "点击放大")

在报错位置添加类型注解。

