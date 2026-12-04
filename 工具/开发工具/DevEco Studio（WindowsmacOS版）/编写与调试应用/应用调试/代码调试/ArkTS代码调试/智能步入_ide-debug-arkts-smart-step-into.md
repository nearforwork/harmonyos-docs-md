# 智能步入

当代码行存在多个函数嵌套或调用时，开发者可以通过Smart Step Into的能力来步入到想要调试的函数内，如果在调试时想跳过某些文件，也可以自定义需要跳过的文件列表。

## 智能步入

1. 启动调试，如果断点所在的一行内存在多个方法调用，可以通过点击调试窗口的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/XozOMegbRsWNtFLyhs5IvA/zh-cn_image_0000002793023848.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=964A8B59B5E6F4FEA202D484F303EC929F272E416F75D386100B1FE98A64A561)按钮或快捷键Shift + F7高亮展示可步入的函数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/4jlXinUMS2y8Iu97dlAIwA/zh-cn_image_0000002793023850.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=E631302AF81159535E0FF175B6CC336B5EC2B34C3AC478EFB67D2625483F4F9D)

2. 点击其中一个函数即可步入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/F0CDC08LS4a1SBg2OdoHsA/zh-cn_image_0000002821743789.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F48C79C6990CAD6289E75F79BB8C94195D4C69439A720974ACD227922FC22EB)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/P3DCcm5HSdGV8WoMJmWUkA/zh-cn_image_0000002792863890.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A7FC901440A40B9E1B62FD66BDB5F0A78529A73FC4A4258C770B6E86676FB81)

## 过滤脚本文件

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**>** **Build, Execution, Deployment > Debugger > Stepping** ，勾选**Do not step into ArkTS scripts**， 可在调试时禁止智能步入某些脚本。使用工具栏按钮管理要跳过的脚本列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/xXb5zq1SRpSutaZAIVnzqQ/zh-cn_image_0000002821823797.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=6739A87BD93F5251626353D8C082B0E923C12ACA4DE39F3189AEEF21D9A71801)

2. 单击 **+**按钮可添加新的脚本过滤器。在打开的对话框中，输入要跳过的文件名称或使用通配符。例如，如果要始终跳过 JavaScript文件，请输入 *.js。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/augBH4sfRU6hOe47jWd2ig/zh-cn_image_0000002821823801.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=8826DB673D34D261EAF8F02EFC37103FCEFBFCD6188FA73377E41589D54C049E)

