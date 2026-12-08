# 智能步入

当代码行存在多个函数嵌套或调用时，开发者可以通过Smart Step Into的能力来步入到想要调试的函数内，如果在调试时想跳过某些文件，也可以自定义需要跳过的文件列表。

## 智能步入

1. 启动调试，如果断点所在的一行内存在多个方法调用，可以通过点击调试窗口的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/DC1-a2WsR5KfD4tZ73vRkA/zh-cn_image_0000002793023848.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AD023D64506E31A6CFF2982A458BFF43C6EB979B7F2220B2D274ED649AAEF2A)按钮或快捷键Shift + F7高亮展示可步入的函数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/k6N0DTW4Tz6n2r3uBvPRtQ/zh-cn_image_0000002793023850.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=DABE20A5816C9B0EDAD00C2DD0060AE44FFC57169BF7B1E17E8F1274772D3479)

2. 点击其中一个函数即可步入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/b5KDjGWKTWuJSJuOhca3OQ/zh-cn_image_0000002821743789.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BD222ECDF8E9CA334E010213707A2A2E12999C002E489FE062FEB0579604181)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/f9gOpsI1TnSZ_gUZwWwC1A/zh-cn_image_0000002792863890.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A5D7DE0D6485CE9319294CE1DA8946D396E506E8B4814ACACC0D9773B37AA45)

## 过滤脚本文件

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**>** **Build, Execution, Deployment > Debugger > Stepping** ，勾选**Do not step into ArkTS scripts**， 可在调试时禁止智能步入某些脚本。使用工具栏按钮管理要跳过的脚本列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/0cJj8eKIRJ2kHXYKaaKFBQ/zh-cn_image_0000002821823797.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C3248B9C246E8C3CC60C02247BD675522E46BD95B52754C83204D07BE7C273D)

2. 单击 **+**按钮可添加新的脚本过滤器。在打开的对话框中，输入要跳过的文件名称或使用通配符。例如，如果要始终跳过 JavaScript文件，请输入 *.js。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/OESJbz4oRx2QGFyG7FBWNg/zh-cn_image_0000002821823801.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE806978B4430EBD8923E20477C062CFA8CE5F69BA5CB300BF64F1A4C847244C)

