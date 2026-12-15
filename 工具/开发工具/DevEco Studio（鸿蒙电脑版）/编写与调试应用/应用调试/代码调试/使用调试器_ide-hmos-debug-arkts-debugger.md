# 使用调试器

调试界面有两个窗格，分别是"调试器"和"调试器控制台"。第一个窗格"调试器"，用于调试功能；第二个窗格"调试器控制台"用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/kJNyxU5dQrO35wHEKJiFaQ/zh-cn_image_0000002827031059.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=3907EB0ADF1B750AAD51677576D10E97F60A4C09F659B7295BAE57085A8242A4)

调试器窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----|:-----------|:-------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/pe07WFIAQVSQU6n9C9z3gA/zh-cn_image_0000002827031063.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=B16FD9C79F412D41A5FE354164C1F72BE861493BD3222BA085C81F91B68EDE4B)|继续|**F9**|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/EI64zpfKTBun_qcUbpPgVA/zh-cn_image_0000002827031061.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=80FB1630C34F1DA85AB56A17F848386C920E41CCE26336D8807ACA92073BC7E3)|单步跳过|**F8**|在单步调试时，直接前进到下一行（如果函数中存在子函数，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/7f8PUsGiRs-mp4GZRWuwuA/zh-cn_image_0000002827031065.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A28463477D53E76ADD98BF1F1CD36AA3D2701C36F4F8E02A88DB1EA5B131B62)|单步执行|**F7**|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/qoIQZFvTRrK7mreOHPiHZA/zh-cn_image_0000002798591166.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB8A97F53CAE1C615FBF61647E88781E7BE451A12744CA260C4ED06C1C017F53)|单步停止|**Shift+F8**|在单步调试执行到子函数内时，单击单步停止会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/bWp-4C_ySSiUNXSfx5bT_w/zh-cn_image_0000002798751080.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACF293B0065419B23025412F0C8D58228BE6CEC706A014C25A730E2205617539)|停止|**Ctrl+F2**|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/VjF-3_riTwGHI7jKmahkNA/zh-cn_image_0000002798591174.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FCF0F8425C91E285ED06C5C7FAF2F5B6C03A69E43A1A0115D431E6390FE5773)|运行到光标处|**Alt+F6**|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Lr_Ba8tCQ5WxrYVeKoT3Wg/zh-cn_image_0000002827031057.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ED40730362B1DE4F37B3DAE9E7AB3833ACBF94812C49F775019BEA3F879BDCA)|重启调试|**Ctrl+F5**|重新启动调试。|
[**表1**调试器按钮]

### 继续

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/z2oIl5TjT2SO7HiBdqJWtQ/zh-cn_image_0000002798591176.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=62C0FC34BE91DADC8A66A5C8C0678D3637F7640B06C7D710F8D7383B62950412)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/vxNhP_XuSFm3gNsotBMJmQ/zh-cn_image_0000002798751088.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=E94699432527BF7742B7B3028CDE97AE04D7C472B6F382C0489E56EF9F0A5A44)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/gP3j0LheTbiS5IfSBsVRqA/zh-cn_image_0000002798591162.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=6237362A5F80D2C5078E01212E118792E67CDF579C0182F633A7877AC25C1085)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/3RiQXTuMSXGhRPKBHZkqUQ/zh-cn_image_0000002798591178.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=40AFB1BB92C9D0744B8AE062CF42D697C25E68ACD561F1EA7020F7F2AFCA4697)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/ZBYRziJRQzmbskZm2JmSJQ/zh-cn_image_0000002798591170.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD5BB453233BB9DDBF75280AC35333CF0D39B9006511A4E7CB6ED1DA9E5E6594)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/Z_jTP_VKR5iotkdNku9pCw/zh-cn_image_0000002827031055.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCACDA4E43F89ADE47D05304B1683DDFEE405BA133FC2FD1221182B7B3B61E31)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/ofjwpgV-TtWMv6TJuEesKg/zh-cn_image_0000002827191007.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=F44BDCD3DCA2F76532C8F747AFF8EE42D2B791350F4F478819C42BC06F56C226)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/sJLKgFrqSjKeZLjsW9IY_g/zh-cn_image_0000002798591168.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=550A3FA8B3159D09EB1F2F72BDD335B1F62CBB407C7C66F2AD81616D7AE0F1F6)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/kUC912b8S7SfvH2mVPLGcQ/zh-cn_image_0000002827031053.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=635CBDA1ABDCFC1388945DBA21916F312160BF50F39C759C226F80762AE03258)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/tXNevHK2Speyge3z86w9TQ/zh-cn_image_0000002798751082.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B96E353113E5191C24AB31D971D9FC968424FAC8D6525A3F461EF85F41D8DDE)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/Pfz0-MK-R4GxDCueDufdfw/zh-cn_image_0000002827191005.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=B44637A18D4B489D3B7153D36EDBFDC5C56ABF89857EA832A7FDAF015DA333DC)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/vBLt8dcfQv6F_97HL3YKJQ/zh-cn_image_0000002827031051.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAB27769E87F6A7219A0D74146E7120437FAE02FE606A91FBE56F005FE3D29DE)

