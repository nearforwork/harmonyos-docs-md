# 使用调试器

Debug界面有三个tab页，分别是"entry"、"entry(PandaDebugger)"和"entry(Native)"。

通常第一个tab页"entry"用于展示推包安装过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/ER34KzVfToijhDcTTByKYw/zh-cn_image_0000002821743897.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA64574CCB0DBA714F491F9E39B8309743DF569C3AF6FDD8D34BC2722F248689)

第二个tab页"entry(PandaDebugger)"和第三个tab页"entry(Native)"是调试器，用于调试Debugger功能，其中"entry(Native)"仅在涉及Native调试时才会拉起。调试器包含两个窗格，**[Debugger](#section1437520119316)** 和**[Console](#section327153017314)**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/jnjTerQKTdWgDxFmzBKx3g/zh-cn_image_0000002821823905.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7F1E91446F27610170A5A8A2A11DC5D163AE96D95EF7345692157ED93BB553D)

## Debugger窗格

Debugger显示两个独立的窗格：

* 左侧区域是Frames，当应用调试到某个断点时，Frames区会显示当前代码所引用的代码位置。
* 右侧区域是Variables，用于展示当前变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/EEZT_zKkQTGJkENHRXEbig/zh-cn_image_0000002821823889.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5B2DBE95C9B914A5436D6AF3233E08E241DC4011481DF3A6BAB2103C002A5BC)

Debugger窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:----------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/5M9Z0ezMS22MtVJmKyPAgw/zh-cn_image_0000002821743903.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=755368E15D1C7551F220052B75FA0DFA36A42EF0B7B673FAA752ED1D77ACF33F)|Resume Program|**F9** （macOS为**Option+Command+R**）|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/qjFeXuAmTFekg3Kq8-01FQ/zh-cn_image_0000002821823899.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC85052DC7205B21056372A8D75243E5328A13971C214585B96EB855E07CAFBB)|Step Over|**F8** （macOS为**F8**）|在单步调试时，直接前进到下一行（如果在函数中存在子函数时，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/_SP4bcCCRzSKX9KG_A2LVQ/zh-cn_image_0000002792863988.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CA4C0D07D74B414C8B8CCE6A56558DA50F804AB7CB224721C0584A0A8905893)|Step Into|**F7** （macOS为**F7**）|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/YXMHfvPtQvKOVyhjlq-7bQ/zh-cn_image_0000002793023944.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=530A8104E30CBC206E1B3B9A653DDED635E48C4AD851FA9A1D90FB3931AB2AC6)|Smart Step Into|**Shift+F7** （macOS为**Shift+F7**）|代码行存在多个函数嵌套或调用时，可以智能步入选择想进入的方法。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/RqMNcveOQnW6HWlDWklJFw/zh-cn_image_0000002821823893.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=70129C36A453C04E40174A7578B6D739209C0D541F0198CFA0B9AF0AFF40B303)|Step Out|**Shift+F8** （macOS为**Shift+F8**）|在单步调试执行到子函数内时，单击Step Out会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/gz6WpvzjSN2x9aaexwzC1Q/zh-cn_image_0000002792863984.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAFD22D1EE9CD385DACAE9E67059D90A9226133A09B43E9513C7D86C400F0305)|Stop|**Ctrl+F2** （macOS为**Command+F2**）|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/hdzGAugKSL2fES14MLuzbg/zh-cn_image_0000002821743885.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=8408FA6AD5E2F14253D87AB5281E5E03F784EEE9B277A3F5EB3A465486776FCB)|Run To Cursor|**Alt+F9** （macOS为**Option+F9**）|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/kBRYPc4vTB6avMcI5YqurQ/zh-cn_image_0000002792863996.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=1600A9CCDF1426E31A084F2B07A23FDFB6EE7B240FB8DD4CE70A8D725241F357)|JSVM Debug Port|无|转发JSVM调试的端口，转发后可以在浏览器的DevTools工具上进行[JSVM-API调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。 > 说明 > 仅Native调试器中支持该按钮。|
[**表1**调试器按钮]

### Resume Program

点击Resume Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/RmfE2qgFS4yglvAD8wTsDA/zh-cn_image_0000002821823901.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FF1ACD7D8D13E26C9596CEB295E51FE73DE04B2BC276C392A0E5A4B22ADB4A3)，如果存在断点，命中下一个断点，并展示对应的Frames和Variables信息；如果不存在断点，设备上的应用正常运行，Frames和Variables信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/um-8p_BTRciMXTe3ud4eDQ/zh-cn_image_0000002792863982.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC6C0D2FB5704046B562E3A2F76D33405E10CF10E703B2CD95580F34C352359B)

### Pause Program

点击Pause Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/mnbumkJWRpOZtH489zzgnQ/zh-cn_image_0000002792863990.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0EF2D65F5C6CFDB5F0B59CE3A89BE42EDA1D64EAD0A9F609907FA3E1E9DE50A)，存在对应源代码时，应用会暂停。

### Step Over

点击Step Over![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/DpJTW0BpQgC4VUYh1iRo-Q/zh-cn_image_0000002793023952.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C869692897498BF4A2CAD06ECB3DDF5E55AA6CA5EBFB6D526F3D576D879C746)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/P9oyipP-Qb2VEkQYNiT1Ng/zh-cn_image_0000002793023954.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=3597F3B05D7B1BC793334D3EE0E87A326E4C4437CF020CCBC86D9A64DB0D57C9)

### Step Into

点击Step Into![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/tTj5_2CyT2q27MvrgMM_8A/zh-cn_image_0000002821823907.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8BF0517F53E76FADEDAAD655C9E0B7F778BEA0CEF7F4F5ED8DB04EAB9A0763C)，当前代码进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/WBkRap3hSw-UOr_FIuhSMA/zh-cn_image_0000002821743887.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=01825A5FAF3F59ABED6A95398C7029361E3A93385460CC18BC7F4914E9BA5B87)

例如代码进入add方法的定义处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/ftQXZsCbRHuRilOrgBLBPQ/zh-cn_image_0000002821823895.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=11C55CC74D722EF34CB79F8F1B858E4C6E78C0722F9370A770FD6F2C23A054C9)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/2YwNBrEZRI6uMBkxJwtb8g/zh-cn_image_0000002821823891.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E08E552053EBFC271AAAF3D996A46D704B32746897DEA0D9E07B6A947E6FCFD)

### Step Out

点击Step Out![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/gOLNeeX0Sheh4yZ2iFQDkw/zh-cn_image_0000002793023946.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D3FBC14790357060A3CAB59B83D365C1D8B425F1E623ACAF5B63A6AF7A02EDE)，代码会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/uqSAW2j4RxabWjlQU35vWQ/zh-cn_image_0000002821743891.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=766B5309983B0B588F4CFE6585651363838F21042FCF9195BA6F5117E0E70969)

### Run to Cursor

点击Run to Cursor![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/yXTl-opiTmK8mtzza1ToFA/zh-cn_image_0000002793023948.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C6C1A48105AEAB19A170F7C92C3BFE90B6B6830FEDDB3620C5EEF358E5E4795)，代码停留在鼠标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/LUtyrbLOQBCUWwL6OYtkmw/zh-cn_image_0000002792863986.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1CF56F040E086E3F32AEFCF7D34DA14BDD95682BBF4B9CA731AB7E37E1971D6)

### JSVM Debug Port

点击JSVM Debug Port![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/gBmEryMiQ7CmjmdrgxN4iQ/zh-cn_image_0000002793023960.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=6157C8AFAD21CEF11FBA1F5B252EBE2A03921B81EF1177C93EFCD9431A7C3AEE)，弹出输入转发端口的面板，输入端口并点击**OK** 后会开始转发，转发成功后会有弹窗提示，根据提示对JS代码进行调试。具体的调试方法请参考[JSVM-API调试&定位](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。

该功能从DevEco Studio 5.1.0 Release版本开始支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/m32EZQ8aSYeTatHRLQSnkg/zh-cn_image_0000002792863998.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=63858BA632F821CAEF424DE9D177DFE2C3C6C8166BE2605D092AAC5E07DF7446) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/Wikm42xNTue0Pd1XS18gfA/zh-cn_image_0000002821743893.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DBAEBF7145770539010B93668B696175CCD35A066BBDC294A71DA22A38008CA)

## Console窗格

Console窗格用于展示已加载的ets、js或so。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/ThKdCanuT1if3VrlfIxogQ/zh-cn_image_0000002821743889.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=37A671C28643663444174802A9EB8C8594892AD45D1C8F553D7B7DE22DF15C33)

