# 构建报错"debug is different"

**问题现象**

打包应用时，提示"debug is different"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/Dwf2EfkgRruISZ-sdoNwzw/zh-cn_image_0000002654797907.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A374CCE143CA3F86EBEDADAA327B7ADC0F4A9CE34584C157D8483926FBCF8C3)

**解决措施**

根据报错日志的Warning信息提示的模块名称，检查模块间的debug字段是否一致，重点关注本地模块与外部引用模块。

1.该debug字段由编译构建工具自动生成，保存在HAP/HSP包的module.json文件中，如下图所示，首先确认各模块间该字段是否一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/2LbETFjMTmOA64r1uEzFlA/zh-cn_image_0000002624638456.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2D6A3AEFC7C7BFDB9DBE4CC8A597648E32C092FD272FE8D2FAECBCCF74A97AE)

2.编译工具根据设置的Build Mode选项生成debug标识，如图所示，可以通过此处进行设置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/FCgr3-SEQVeHfM-GC94wuw/zh-cn_image_0000002654837897.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=44E95A05857E5DD3265484F1F27125089512FE4336B50BE2EA7C699662C5574C)

