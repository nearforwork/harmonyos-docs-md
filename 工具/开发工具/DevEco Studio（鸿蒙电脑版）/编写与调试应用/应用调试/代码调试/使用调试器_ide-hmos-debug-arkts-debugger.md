# 使用调试器

调试界面有两个窗格，分别是"调试器"和"调试器控制台"。第一个窗格"调试器"，用于调试功能；第二个窗格"调试器控制台"用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/8l8pswAaTmeFtnEECCMNbQ/zh-cn_image_0000002827031059.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=230C006E2C5D3B3CBF835E77310C75EB17A5DF32A4DAE62A1D564622BDD8C2BC)

调试器窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----|:-----------|:-------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/xRrJ63OtSNqmUJwviM2V0w/zh-cn_image_0000002827031063.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=22CE968A69B9FA547F79FE63EBEA52F602FBE1A300E751E0F018954804A9D373)|继续|**F9**|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/TgR6bj34TRi__B8m9spnrg/zh-cn_image_0000002827031061.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=90139139F28D90CC4A325C551FF5F5BE2125B48297F6515B6C45EFC6C5FE4C6C)|单步跳过|**F8**|在单步调试时，直接前进到下一行（如果函数中存在子函数，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/mtJDhriBSO-B2eZaWix3nw/zh-cn_image_0000002827031065.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5B9CF21318791F438442EBEBF75ABFA000D7EF4443465448D3BE9D719B649CF)|单步执行|**F7**|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/AhlgcpnqTQWakJ_vwIQTtQ/zh-cn_image_0000002798591166.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=E95EBBF87B241B4B087254C48B8BB94BD4A4F9214F8E6EFABAAD97382DCB72D4)|单步停止|**Shift+F8**|在单步调试执行到子函数内时，单击单步停止会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/AMkOY3dMTPSPYq5Ft6F3Lg/zh-cn_image_0000002798751080.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2FFA5BED8B6A06A5CDB6E6CC28063C6532FBEE0AE9D73006400DCC24EDECEA5)|停止|**Ctrl+F2**|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/-3T9ZLcAQT2YA_-RUB6ybg/zh-cn_image_0000002798591174.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F9B4BDAF0E5ABF17A096F6643DCBF49034DF48FE40198BB4F3EBFE71F8BBC7D)|运行到光标处|**Alt+F6**|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/Yzir85b_SzO0x8S7KBBFsQ/zh-cn_image_0000002827031057.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=69A258E585BD64FA878A159DEDCC652F1EE9D17CC32B95CD98D3A5E2FDC05BB8)|重启调试|**Ctrl+F5**|重新启动调试。|
[**表1**调试器按钮]

### 继续

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/QEfhBjpgS4apnOaaLmj2rg/zh-cn_image_0000002798591176.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=034A0F49D7C4B1B153DB93EAE72BADAFCCF0D66B1D8AB8144F289D87DA249616)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/6hIIqlICSBSV_XnGhDO8Yg/zh-cn_image_0000002798751088.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=91E4CD715BFC4AB314190E212BD55E1D776CD727CC81F0A9F6BD148DE7BD9771)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/iJlMwiuOQK6pZeZAHsnLFQ/zh-cn_image_0000002798591162.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=4129C2F33E9F233D497C82FE6DE5A64C872E0F69EE442E8E9EB58363AD5CE57C)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/YrAMDVGPROWz3ZhHRH3C1g/zh-cn_image_0000002798591178.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DC2DAE831449ED7EA5E4FF3F5DA1E565901A8456FB5D2F5FA0E1E8528E5668A)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/g7W1E8aARX6nbyA-0IGLCA/zh-cn_image_0000002798591170.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=E011E58C7F27056501DA9F2A1CDD32380C627D2B1478AF358A3F8D4F9B11C21B)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/5sACWSlIQfqo7MSfMNCMaw/zh-cn_image_0000002827031055.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=749B0ADDA295C93868B415B61F80F42C46F68DC02F81BEF04BD0B7B532754ABF)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/W7yqieqfRg-jdVkxv2k67A/zh-cn_image_0000002827191007.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA2B4E0C491BAAB596E3061A977C5BE56F4837456C58A310070A8446B4C51DD8)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/iKPXLa6QQBqu979Sv4ljWA/zh-cn_image_0000002798591168.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F77B38CED539E725DFDADB2625A7231CA4A09FFCC00E022ECB22B31770EA2DC)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/a7DgjbtfQYybkmSEtHunqw/zh-cn_image_0000002827031053.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6A02E6DBB0BAD837F126CC9182E553DC4BA283BEA395CF43BA5E2D229406F47)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/mONztR9sSbCt9Bh57nMEOg/zh-cn_image_0000002798751082.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BB8B294D16E7559D4A6E4E8C2969C779ED9FFE05765ACEF65FBADEFCF7ADC0D)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/-RbQNnITRQi8mpxoQe6eeA/zh-cn_image_0000002827191005.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCC66E6FFF236C4774C28488547B87DC2DC548578D37505C45932024D535765D)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/MpWPm9oXSamvHl9kNzF6Gg/zh-cn_image_0000002827031051.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E6F30B86CEA3426656A9CC9C0D2E98DCE759F60D4DDC849F09F90EA1A8635C1)

