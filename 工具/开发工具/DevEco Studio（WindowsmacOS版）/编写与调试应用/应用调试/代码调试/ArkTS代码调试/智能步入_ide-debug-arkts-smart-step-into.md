# 智能步入

当代码行存在多个函数嵌套或调用时，开发者可以通过Smart Step Into的能力来步入到想要调试的函数内，如果在调试时想跳过某些文件，也可以自定义需要跳过的文件列表。

## 智能步入

1. 启动调试，如果断点所在的一行内存在多个方法调用，可以通过点击调试窗口的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/U-iAnowfQBanVsymhYWLNw/zh-cn_image_0000002793023848.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC5D5DC84E5FAFF1745E0722F319D1EBF57CF7B23C93EE5F1489EF553B4EC990)按钮或快捷键Shift + F7高亮展示可步入的函数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/iCJceeEPQ--KqG_7vxQ7oA/zh-cn_image_0000002793023850.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=406BA1A1D686F1B03017B57CE0B71C03DD934B4880F6E0AB205EBE70BC3E73E9)

2. 点击其中一个函数即可步入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/Z7KoACsSSveqH6rIDCuN5g/zh-cn_image_0000002821743789.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F90906613AFBFDE0478CABDE25E6E9650769B82CB56D2C9C537B547997B3C75)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/EeRZoGZbTE20JMatmsZXyg/zh-cn_image_0000002792863890.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A38B81E5FB49A17320FA9B4712B6247002F81D77D7539A0225224C7056CF2690)

## 过滤脚本文件

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**>** **Build, Execution, Deployment > Debugger > Stepping** ，勾选**Do not step into ArkTS scripts**， 可在调试时禁止智能步入某些脚本。使用工具栏按钮管理要跳过的脚本列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/RveJMm_sTUSEXMZFk2a05w/zh-cn_image_0000002821823797.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BC3B13D755CEFB2CD7130A4642D834A555E7043C0B75B424CF0E05B94F349CE)

2. 单击 **+**按钮可添加新的脚本过滤器。在打开的对话框中，输入要跳过的文件名称或使用通配符。例如，如果要始终跳过 JavaScript文件，请输入 *.js。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/ssa4_wSMQqS11Pa4sCVcyg/zh-cn_image_0000002821823801.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0674B91EE62EFD9A927A7824C14C891EACB277CFD028E1BBA370958814A4CEA3)

