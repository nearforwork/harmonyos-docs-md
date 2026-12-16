# ohosTest测试文件引用了启动页的导出方法，测试时报错"Load Page Failed: pages/Index"

**问题现象**

在测试文件中引用启动页的导出方法并拉起启动页面所在的Ability时，执行测试会抛出jscrash，错误信息为："Load Page Failed: pages/Index"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/PKp5IA4iTCSsrwHjlRdwxQ/zh-cn_image_0000002624478826.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=01FB2795B42D664198866C389FC1647BE70AE023886D1F0C68A8EBF60A104B5F)**解决措施**

拉起启动页面所在Ability时指定当前模块名称，执行测试，用例正常运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/LKny_8iPRF6EpluQDFw5pw/zh-cn_image_0000002654798191.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=36933E91A2FDBBB82B955C23922E43F2592BC27FEA8AD3B9389E990444DE242D)

