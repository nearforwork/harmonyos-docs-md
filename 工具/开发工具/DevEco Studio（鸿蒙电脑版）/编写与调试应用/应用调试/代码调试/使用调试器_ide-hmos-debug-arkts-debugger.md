# 使用调试器

调试界面有两个窗格，分别是"调试器"和"调试器控制台"。第一个窗格"调试器"，用于调试功能；第二个窗格"调试器控制台"用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/a_2O2e90Skmf2zooyDkZtg/zh-cn_image_0000002827031059.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=949100004053A247A729C844B46FCD2EC998774096C99E29FA7A1A9CB7B87487)

调试器窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----|:-----------|:-------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/7xDUjk8nQFKVLO1Q7JtqIQ/zh-cn_image_0000002827031063.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=4444E37B26E3FF103E3FA722B3A5E523FF4DC30D54B541680823AD63B4CC0E34)|继续|**F9**|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/FlYJ6Oe7SDOqjFMwj3QfRA/zh-cn_image_0000002827031061.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9195EF966B1D61EB83A53CB20E0AC3918B1BA1AA6BEC5B1FB0C0C8AA7CBFC0A)|单步跳过|**F8**|在单步调试时，直接前进到下一行（如果函数中存在子函数，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/CVL8PkLpTL-10vXQnJ2qBw/zh-cn_image_0000002827031065.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7FB10DCBABAF787710213B7AFCB4CBB8DAE21C50F72E4D63403D70B3F6B38E7)|单步执行|**F7**|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/WKQyVYdLRSa9MK8Xtu0WdA/zh-cn_image_0000002798591166.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADD00AF71BE2621A7FC1855777D5087A54D7E125614F269385C0697E16404E3A)|单步停止|**Shift+F8**|在单步调试执行到子函数内时，单击单步停止会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/JKHHosfNQtGbNOljA8KzRQ/zh-cn_image_0000002798751080.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=19299569AC9C2DB826F44A7356EC9680C537EE24BD233E3550F369AFF4230528)|停止|**Ctrl+F2**|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/8QOBj43yS3SdiuR6JmyLOg/zh-cn_image_0000002798591174.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EF8FE01004ABC2952CD86DD4CC9E4A8FF119868C214BF8AAD7916FB787373A3)|运行到光标处|**Alt+F6**|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/e45apD_aSkGJ_FW6KlGGMA/zh-cn_image_0000002827031057.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7760FA807C2E956C5BE73795BFBA3603D5FC8DB718A14E082A9ADAFF586C1A1)|重启调试|**Ctrl+F5**|重新启动调试。|
[**表1**调试器按钮]

### 继续

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/dcbhLYGzRfygvaAKxpMuGw/zh-cn_image_0000002798591176.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A50C6EF8E8517A8EC2B7328E36B272EFCF99159854FF30FCD1F9D621C5A2CCE)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/m9QGtv5ESDeLtshl-5BkoA/zh-cn_image_0000002798751088.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=753F5DE03DF93BCA41DCE084A3FE5FBC808500E10FA26014126E3F88CF07154D)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/llWLC4iiT8GpAgXwX3pJPA/zh-cn_image_0000002798591162.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=96E725CEFFBED5206E4B2E97F7E39CB4A3B4BAF0CE236C0DDC49009DA4BD4EC6)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/BamOm9N7SAaonz_q3I5YOw/zh-cn_image_0000002798591178.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0366101E648F12B8B508D644EF7CEEBD2334D02A0E3472C5B79B293C62C045E9)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/QEX3CaNkQtWDh_zrBCspwQ/zh-cn_image_0000002798591170.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=17111A1BF1D5EB8FFBD034481BD82C2BDF9C0115F7A88CC7CDFC47C013C9F8FE)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/I3U_TcsoSJOQGN6KuxGmWA/zh-cn_image_0000002827031055.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE417F5BE1A7CD00AEF9118862463FCC396DD5C07710C98CAAC4F0472311732A)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/EWEJgMDPRd6kfljlOydQiw/zh-cn_image_0000002827191007.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=27220989D6A1FFC121B68C7E47176BA9CC5BD00E7E65ABFCFE0EBA5F25599321)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/5Kk6V9eIRJepWKqS77gV-Q/zh-cn_image_0000002798591168.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD8BCA2DB70E52C7536B46371FDA89B31A8372F728D2E57808791401CEBD84BA)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/x_9Pd4UWQk-mO9zFSg4BZw/zh-cn_image_0000002827031053.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C82D8D21B5D4E39509D82E37DC262256D404F2416D11499E2A6F7BD4129F384B)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/cak6HQsZTEmcuOTQyb3w1Q/zh-cn_image_0000002798751082.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=62A47714E612ACF379A214ED1BB544C223BF348807C1CB5743B1F4F3422736AA)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/EMbFPEaoSpKyHH72vQ1FQA/zh-cn_image_0000002827191005.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C404576FDA0201862EF0F6C71D850155C07595BF710365DCE57827FC132C6FB9)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/bmXgV67vRlids7FBEbhtvg/zh-cn_image_0000002827031051.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B091EE492F1F27D152C5DBD9E868E7B71BAB358DFE8791A5B1E5F2DAE6C9461D)

