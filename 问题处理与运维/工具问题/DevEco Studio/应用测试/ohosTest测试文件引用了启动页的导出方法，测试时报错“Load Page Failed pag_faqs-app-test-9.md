# ohosTest测试文件引用了启动页的导出方法，测试时报错"Load Page Failed: pages/Index"

**问题现象**

在测试文件中引用启动页的导出方法并拉起启动页面所在的Ability时，执行测试会抛出jscrash，错误信息为："Load Page Failed: pages/Index"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/PKp5IA4iTCSsrwHjlRdwxQ/zh-cn_image_0000002624478826.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=05129CAE0188391205D3830A7660E2F68AE7EA2078CB8FDDD3DAC56E8FF19970)**解决措施**

拉起启动页面所在Ability时指定当前模块名称，执行测试，用例正常运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/LKny_8iPRF6EpluQDFw5pw/zh-cn_image_0000002654798191.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B4BEAF9C6C2E32BA5B0DC4856E154BAB72A1EF6E523661B0D6A48DF48648AA1)

