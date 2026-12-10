# 智能步入

当代码行存在多个函数嵌套或调用时，开发者可以通过Smart Step Into的能力来步入到想要调试的函数内，如果在调试时想跳过某些文件，也可以自定义需要跳过的文件列表。

## 智能步入

1. 启动调试，如果断点所在的一行内存在多个方法调用，可以通过点击调试窗口的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/E2LXxLJZQGemWscrP4UXmQ/zh-cn_image_0000002793023848.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1A9F59315B1AC12D14D5DCC3902A1325654E8DBAEB907A749DF593B78EBC406)按钮或快捷键Shift + F7高亮展示可步入的函数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/-YuF7tFlTr-1XfubECRZ2Q/zh-cn_image_0000002793023850.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB3745989CB9A43345E10C3FF9427CFE3A819ABF7C54B6F3B84532F751818FD6)

2. 点击其中一个函数即可步入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/ycWLssvETLiNbBLhNSvtxw/zh-cn_image_0000002821743789.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=F99245A857CD04C3E5F4643211F999A587FCFCE45276D69E678E4D8CA612169A)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/RQfneWmfRcmjaQ-TirCkoA/zh-cn_image_0000002792863890.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5BEFB81A010FCED9199B465CE31411EBCECCF3E2D2BD11EC6D87E110AAAA0FF)

## 过滤脚本文件

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**>** **Build, Execution, Deployment > Debugger > Stepping** ，勾选**Do not step into ArkTS scripts**， 可在调试时禁止智能步入某些脚本。使用工具栏按钮管理要跳过的脚本列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/bo5FHKYlQ2SnzV2QDr6XIQ/zh-cn_image_0000002821823797.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=E465357CA1D2964A9C3849AAB3CED198EDDE267198EC542DDFCDBFFAF2768E60)

2. 单击 **+**按钮可添加新的脚本过滤器。在打开的对话框中，输入要跳过的文件名称或使用通配符。例如，如果要始终跳过 JavaScript文件，请输入 *.js。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/gpbl3xpgTF-boKa30lvyAQ/zh-cn_image_0000002821823801.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EC3D4084BA89BF675244FCEBF6854E947E26DF2D80D377ED923EA3C69A431AB)

