# 智能步入

当代码行存在多个函数嵌套或调用时，开发者可以通过Smart Step Into的能力来步入到想要调试的函数内，如果在调试时想跳过某些文件，也可以自定义需要跳过的文件列表。

## 智能步入

1. 启动调试，如果断点所在的一行内存在多个方法调用，可以通过点击调试窗口的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/jnOL0YZaTiepxKpt6r5hxg/zh-cn_image_0000002793023848.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB198FD045DF9DD79D1E85DE323A9E92BDDDAB96F12BADE60105761AC72C4B68)按钮或快捷键Shift + F7高亮展示可步入的函数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/nYIma4FOT32Q5fiAI9DlMw/zh-cn_image_0000002793023850.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD1BB5DF4B061B5E18BF567198BEFFA354514481D4C09BED11696825CCB25F35)

2. 点击其中一个函数即可步入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/0Z9SDTUOQy2cbyfo5YuJtw/zh-cn_image_0000002821743789.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=83F5ADF2CF616B34C9224E1DA15F7EBED4A1B5DE0BFF6F53E2D3F9DE90B1926F)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/-Om6jpsUTUmuOqv7Se1lrg/zh-cn_image_0000002792863890.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=1598ECEA0BB76FB8F452720C10925810CAD26C1D36EEF4E21E7BF12A88AC20F4)

## 过滤脚本文件

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**>** **Build, Execution, Deployment > Debugger > Stepping** ，勾选**Do not step into ArkTS scripts**， 可在调试时禁止智能步入某些脚本。使用工具栏按钮管理要跳过的脚本列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/b1EvM35NR4er3IYyVEpKtA/zh-cn_image_0000002821823797.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=361F2DB1F9D727A79506DE81ED739A807B05D653ABB8DAB71C26D5B709522294)

2. 单击 **+**按钮可添加新的脚本过滤器。在打开的对话框中，输入要跳过的文件名称或使用通配符。例如，如果要始终跳过 JavaScript文件，请输入 *.js。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/vFyTahROSLuHGfeFcZBAbg/zh-cn_image_0000002821823801.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=28E016255E3FAF4842A884DCBA53BB56A577CCF93E9B8F669F4670892F2B3633)

