# 使用调试器

调试界面有两个窗格，分别是"调试器"和"调试器控制台"。第一个窗格"调试器"，用于调试功能；第二个窗格"调试器控制台"用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/xys8H0vuQcWULX6q_9arQA/zh-cn_image_0000002810167036.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF10543D535023C13C089582CCD9B6E29F8CDAD6C546232B42028CA903EA65D7)

调试器窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----|:-----------|:-------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/ltLdNN4QRyquk8B_jwKawA/zh-cn_image_0000002810167044.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=08C9F81DA348D816B5FB441432F208D66501B36224E36860B2D015CAC7D31037)|继续|**F9**|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/PUSajEkaQpuzG8dC1HHi3w/zh-cn_image_0000002838446969.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=805B9280AC1D956AA9F7B8365F70F9F7F419C69083CF901F8E9208B91A95E585)|单步跳过|**F8**|在单步调试时，直接前进到下一行（如果函数中存在子函数，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/KyEwENKaSOS6Ep61Pk5T2g/zh-cn_image_0000002810327036.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAEA88494C4C1282E1FAC3C804D59682F4439CB79A269189631DF9B143FD5D3D)|单步执行|**F7**|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/aUpbGnJsSZKxFwV3YB9YPw/zh-cn_image_0000002810167046.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FC49BD340D684B0668D6A89ED8B46515834C41DB74A084DF389C0677DE1F4A4)|单步停止|**Shift+F8**|在单步调试执行到子函数内时，单击单步停止会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/PfN_zAJESpyel-m3XsAOUQ/zh-cn_image_0000002810327034.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F239F8C93E081CC8D6D68465773D5A77E55802DB21003E928BF3BCB60E097B3)|停止|**Ctrl+F2**|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/KxkIroHeSYqIoMHv5whPZw/zh-cn_image_0000002810167038.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=A96AEFC157010A157ABE570A372DE642C40BD51ED4FD84E5A2CACFEDE9ACA03E)|运行到光标处|**Alt+F6**|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/JcnSVB6UQ3qkI5jFhKmGGw/zh-cn_image_0000002838446977.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E5271C41EBA2D45641E974C7B04E0408193F15D9358B5AB0B90A533FD301B49)|重启调试|**Ctrl+F5**|重新启动调试。|
[**表1**调试器按钮]

### 继续

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/IM3B5N4oQsStktczg7_WvQ/zh-cn_image_0000002838446975.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=670F62C4F37BDD8183B69075BD6B8FCF53E1A2DD4CEFFF05AB772FC8D5FBF488)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/-yWhAYwpSSuCOIh9oskb2w/zh-cn_image_0000002838446979.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C1C3B302D4354D256DE055057767A2C17FB56254285755C78BF7B821865EA64)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/JrtCIbclScWd2xZWfSAdOA/zh-cn_image_0000002810327030.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D4F21D0BFB6435BBEEDCE3D98E508E1AF7818A1985F3486487359E234A74F74)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/NFDavbKuTHetp-cFqW_mnQ/zh-cn_image_0000002838366967.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A20230D436A19B1DB8F1DE4B5CA550A3DE78B1D956B6EFF977F2B69B0FBBD43)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/Xel2t2SuTDy6v9u8cAMlHQ/zh-cn_image_0000002838446971.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=E631DC5747C5A3EA9028BE6B455AFF1BD263C31593467AE67BC525A1EE06EB67)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/3XwJUw8ITraCXIN6iweMVQ/zh-cn_image_0000002838366959.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=08E36C94FF9F670255C112120AD8DC48AF9259E801B17DA92BCB80ACEF705ED4)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/ayQspzHgSL-JixPqQzaceQ/zh-cn_image_0000002838366961.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=861A151BC3F4D16E2FAA6DE36D2FAE6E581AE99A3B4E74015C962B43A0EF05CE)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/EqFDSIz3RtqJtaFh19JGTw/zh-cn_image_0000002810167050.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=D63A58EF103EB4A01DD55CD1E2BDCEF35E04EEA590424E5AEAD6074289F5F832)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/Hvc2_xcfTmyG9Pot-ottrg/zh-cn_image_0000002838446973.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=806E5E072E0EE7EA1DD909B748E71E1851000B32196F5719D9B645ECC2113AE0)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/nACg91-GS8yVO-xfRk8Whg/zh-cn_image_0000002810167048.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=902997198A7849F5BD5FBC2862E9D0BD0155D777DA8CA857538048BA6537FCE3)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/5D49mSyFQc2StoELH3d6Ag/zh-cn_image_0000002810327032.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=8115FDDCE058DA1F76FC1A847C15CEABB5DA958AAD81261E31A1AAB884ACD40B)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/Mm0mA1CyQmKNjrzxKSgfzg/zh-cn_image_0000002838366963.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=8021B4F5DAFA448784E1CD72A742C38F6DD4E184501E4A5F3CDDF6B6C91D2332)

