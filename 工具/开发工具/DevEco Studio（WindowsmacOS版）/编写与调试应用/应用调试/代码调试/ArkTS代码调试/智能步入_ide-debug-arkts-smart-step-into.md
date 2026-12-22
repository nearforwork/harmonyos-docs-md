# 智能步入

当代码行存在多个函数嵌套或调用时，开发者可以通过Smart Step Into的能力来步入到想要调试的函数内，如果在调试时想跳过某些文件，也可以自定义需要跳过的文件列表。

## 智能步入

1. 启动调试，如果断点所在的一行内存在多个方法调用，可以通过点击调试窗口的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/FHLMviJxTf-dzzXJOSP2dg/zh-cn_image_0000002810432244.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC411924839759DB165E992E5B9A2894036BB92BB6D76AED394691FAE7EA761A)按钮或快捷键Shift + F7高亮展示可步入的函数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/_drcuEGBT_e54VrKpvI8sg/zh-cn_image_0000002838712171.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=C91B19EB3A13A1AB6E359A1ACBCE92B521D7778E71BA30DEE345033692C9FFC4)

2. 点击其中一个函数即可步入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/zbwNhIJnTQOUHH_01Exlag/zh-cn_image_0000002838592155.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BA97D7249D6364E865FAA4EEF35FB89699BE2F8B45D1087030362BEAD6AECD2)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/EdLuPP4HQmqGi22qdw8WEA/zh-cn_image_0000002810432242.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5663C20234958BC387F7348B8995313AF9758195D664208D722DFCDDCEA6C49)

## 过滤脚本文件

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**>** **Build, Execution, Deployment > Debugger > Stepping** ，勾选**Do not step into ArkTS scripts**， 可在调试时禁止智能步入某些脚本。使用工具栏按钮管理要跳过的脚本列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/E2Iqimu3TPatzN334CwcQQ/zh-cn_image_0000002810592238.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AAE5F9E7898FC8F5D57767022CF7C480A09129A0B09350B1014A5AB291FE053)

2. 单击 **+**按钮可添加新的脚本过滤器。在打开的对话框中，输入要跳过的文件名称或使用通配符。例如，如果要始终跳过 JavaScript文件，请输入 *.js。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/_Wm2f5CcRMWiV9zUDZUKng/zh-cn_image_0000002838712173.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=543063C0A6176E3A888408D09A4284A201A45A9623111202117DC46C684D77A6)

