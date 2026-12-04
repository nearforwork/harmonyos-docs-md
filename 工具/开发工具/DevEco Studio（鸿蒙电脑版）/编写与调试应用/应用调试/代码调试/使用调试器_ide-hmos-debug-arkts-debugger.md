# 使用调试器

调试界面有两个窗格，分别是"调试器"和"调试器控制台"。第一个窗格"调试器"，用于调试功能；第二个窗格"调试器控制台"用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/EiSKvuY5RoG6zOzwRAjl6A/zh-cn_image_0000002820681207.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3670EDF1988498B0858F19467A305C7BCBEC4A55BBC05F0FE18EF1BCB4E9401)

调试器窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----|:-----------|:-------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/GsBhHKqeRNymr4tPmqL0ng/zh-cn_image_0000002791841268.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB279AFEDBCCEB1E7134E053AD85CA8E5030C326B17D9E22760A5DA2663D2E1D)|继续|**F9**|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/gdtFI4RvRCqQf2-PS7gpiQ/zh-cn_image_0000002792001242.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0E2CB293EA136078651484358F39243EFD9C83AEFF02D6791C2D0B5201052C0)|单步跳过|**F8**|在单步调试时，直接前进到下一行（如果函数中存在子函数，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/jg9rvOv4SQ-sY5OAqbOm8w/zh-cn_image_0000002820681213.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=55A55CBE6A68909978FF73151066B626FD32C0D958293BE7BB5413782547BA73)|单步执行|**F7**|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/OMlnxJORRZuyhGYScBrt2Q/zh-cn_image_0000002820721209.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=782DC2A5F3E9109449A863EF41ADCAC79F4FBDE0454F85A387E18246F8D0CCFD)|单步停止|**Shift+F8**|在单步调试执行到子函数内时，单击单步停止会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/u0HN8hDiTfK6RhcKB81K8w/zh-cn_image_0000002820681203.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=42D01F166F7992A1CF5A55B241B45B34BF4B16923C958B552010C5BBFB8BDAB7)|停止|**Ctrl+F2**|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/ISO-eYPaQKCO7tSD7WRzCw/zh-cn_image_0000002792001248.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3A4625B5CF08A310E867AE3039847271FAF52BF79A3D0C49B66F1AA4851F113)|运行到光标处|**Alt+F6**|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/exTLSqoKQwGnqWzc5R0Z8w/zh-cn_image_0000002792001246.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6C18F870EB7F9F426682882EB6B42C8493EEBE7A738867A01435CFAAD31224E)|重启调试|**Ctrl+F5**|重新启动调试。|
[**表1**调试器按钮]

### 继续

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/rHM78MbBRm6RyCTJjJdGjg/zh-cn_image_0000002820681219.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=5853C625B0098A992C8AE19E0EAA250AB2444A8DC724A3A04250DF795341F6F2)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/QSl7RxMDTlS0hpBxXk-gfA/zh-cn_image_0000002791841274.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=834FF957996C71D61DA442E5B1BD4485D45CECA788B1C4B64A1088CED02D4F36)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/rkwfBS8hQZOcqq9wdNCxug/zh-cn_image_0000002792001258.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=11F88CCE302D9C59F2336EFC408538EF2AC2790DE84CF38898E9CDE9F907851B)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/Wk_pz8uNRxujz7UqdeGs5g/zh-cn_image_0000002820721213.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A288C2B8C83D674F35A3AB7C8F698FA666E03897396A938CA6B0E0A95621091)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ECD18qZ-RE68qB9u9F588g/zh-cn_image_0000002791841266.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F3CECC8B385F2A3881598D8CB31BBCE248F2CC053ACBEFB01A47BD3FFB48A2C)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/KoBdXpNxS1uKBasfpCf-zQ/zh-cn_image_0000002820721223.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=672CDB69C06E97C98B4B1701A680D2DAA6B47D248ACB1982AD449D5F23BBA5ED)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/ArVQo16jSjySLMOL7TsgVA/zh-cn_image_0000002791841278.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=E38C192094E96809804C572B7990B6D0509D2F27A98235965CA15AD0CE2EEC45)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/mMA0kwyDTlahLz-nqGSRbw/zh-cn_image_0000002792001244.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1AE061E83A4EDF24FF2B7C0E25E1F053C905879B34CC4F35E782461AD813957)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/kJHWg6E9TXGGIsuE6aqpdg/zh-cn_image_0000002820681205.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=739237A305896D529B1050C9795856A6D14FEB00B22E15D656F24D27ABDE057B)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/3fBj2XfgRVCdBqdLYl5S9Q/zh-cn_image_0000002791841272.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=D869197AC66FFC3FCC99F5FD830D568944744F90DFEC90966E4A1DF2CF3FFA4E)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/Z9AAg8mkTEW-wahJFeiI5g/zh-cn_image_0000002792001252.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=2207253057D8AE8E928A5E6C477FB1575C9936E0CDFD0FA70B091E693B00F2BC)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/-tNVk0dmToKE3QK-oBTj2w/zh-cn_image_0000002791841270.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=630F1BFF0F06BDA2C8E39DF142EB3E9D7DB54F652AC1A3396D863A7463B067A3)

