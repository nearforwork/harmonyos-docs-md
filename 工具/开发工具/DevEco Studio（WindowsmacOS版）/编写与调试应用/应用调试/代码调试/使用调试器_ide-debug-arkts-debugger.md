# 使用调试器

Debug界面有三个tab页，分别是"entry"、"entry(PandaDebugger)"和"entry(Native)"。

通常第一个tab页"entry"用于展示推包安装过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/XTLDJSV3TmKg2jfFrGO1qA/zh-cn_image_0000002821743897.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=1836A5F45D1B65A183FDEDB32A9CF128A021A5C0237A2BAC9A79897751C127B4)

第二个tab页"entry(PandaDebugger)"和第三个tab页"entry(Native)"是调试器，用于调试Debugger功能，其中"entry(Native)"仅在涉及Native调试时才会拉起。调试器包含两个窗格，**[Debugger](#section1437520119316)** 和**[Console](#section327153017314)**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/i0hj76SST_qG_gAASO-pvA/zh-cn_image_0000002821823905.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=929D2C281097111CEB184D1AB51B21BFEB5587B89BA01CC9088F9DEF16BCEAE8)

## Debugger窗格

Debugger显示两个独立的窗格：

* 左侧区域是Frames，当应用调试到某个断点时，Frames区会显示当前代码所引用的代码位置。
* 右侧区域是Variables，用于展示当前变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/RsxbJdPxQVKxId5KsklZqw/zh-cn_image_0000002821823889.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7EFD756B504CD17EC4E5560A9E79FFEFE163689A3387975B97C1A7A39550045)

Debugger窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:----------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/bIkynOavRpCDCKAaZ65mcg/zh-cn_image_0000002821743903.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DE5C62D72E1DAB8539943CC215754B5B75CB5510C6FF0EFA221E1AC69695FC9)|Resume Program|**F9** （macOS为**Option+Command+R**）|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/wY1fJ9gVTY-s8-I8Q4yC8g/zh-cn_image_0000002821823899.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=06C3D07867122FAC39E2D1B934BAF0F41D5451F2F67F506C737B19E717456BEF)|Step Over|**F8** （macOS为**F8**）|在单步调试时，直接前进到下一行（如果在函数中存在子函数时，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/d9mZ4DOmQ4ufa1L84Bg9bw/zh-cn_image_0000002792863988.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E3D36A3C23C50DE3051DAA6277370EEC8F11A4178295C88C0D8A80DF344CC68)|Step Into|**F7** （macOS为**F7**）|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/ALfP0f-PQCSxXF6pcVsz-g/zh-cn_image_0000002793023944.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1E82F5CCD982E197F86302293605D8AEA0F4561DC863A5BE4EF3150C7D62222)|Smart Step Into|**Shift+F7** （macOS为**Shift+F7**）|代码行存在多个函数嵌套或调用时，可以智能步入选择想进入的方法。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/mFBGLC7ERBycyZcHUY5dMQ/zh-cn_image_0000002821823893.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=59BA8688EAF2C064C50B5DB9C18D7BD9E1487D51E846F56F68612171CF98FDCD)|Step Out|**Shift+F8** （macOS为**Shift+F8**）|在单步调试执行到子函数内时，单击Step Out会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/YBU20IvyStmtQTPG4HUz9w/zh-cn_image_0000002792863984.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDFEA59348F61F8BCED2610C4B3BE5AC92BEDE279B1C25F91C08EAB092CAEE78)|Stop|**Ctrl+F2** （macOS为**Command+F2**）|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/0Rpt_0QeRnyJ0cUJ20A9YQ/zh-cn_image_0000002821743885.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6EF6FE5524ED32A0E04705BC969693D71032B5AFA3993CB72736297AE25FC78)|Run To Cursor|**Alt+F9** （macOS为**Option+F9**）|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/u-j-iYEQSNC1z3zIQsiecA/zh-cn_image_0000002792863996.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F07809481022DAA8B7A0F4C6EC1CA8126115479BF541A2058A90238F74383CB)|JSVM Debug Port|无|转发JSVM调试的端口，转发后可以在浏览器的DevTools工具上进行[JSVM-API调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。 > 说明 > 仅Native调试器中支持该按钮。|
[**表1**调试器按钮]

### Resume Program

点击Resume Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/nY1WUTJgQFuz9zV9EElnOQ/zh-cn_image_0000002821823901.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=E664757883B95C378985BDD6117CE49D358772C3F11F10B91CC31FA0A6CD18C7)，如果存在断点，命中下一个断点，并展示对应的Frames和Variables信息；如果不存在断点，设备上的应用正常运行，Frames和Variables信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/7gOwZn0fRMCl6PGDjjPQ2A/zh-cn_image_0000002792863982.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=7515EF004B5CD58BBFF042E298FB974D1D210AC3AAC97CBE1A0C34A1F43AFD03)

### Pause Program

点击Pause Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/SvR_9xOkS8GyBk3BbANHEQ/zh-cn_image_0000002792863990.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B31D223361F84080A55483A371114F37430E39AE9D02D44039D46B20FA78C26)，存在对应源代码时，应用会暂停。

### Step Over

点击Step Over![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/PhjoEwRNQU-8GSg9mwYWbg/zh-cn_image_0000002793023952.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAFDF7A5B63306DF3C5144F6CAEA9CEA5FF5988C8F980EE382F16F7E1BFF0893)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/v7KI2E9GRGGtiuvZCcQl0w/zh-cn_image_0000002793023954.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=186C63E6C6F27D9D885FFE92452CF51C4EA14D8EF5F94ECA76BB74462CD5DC79)

### Step Into

点击Step Into![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/f-KcnXQPTfqNMdTsedXxlQ/zh-cn_image_0000002821823907.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=F003A6C642845D3713238A21F52BF486F3F1A78A3619385475A231683E29DB1A)，当前代码进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/iHS44lNfRD29KMQVP4Fi3A/zh-cn_image_0000002821743887.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=57E7D6D1CEEF583701DBA69A4FD25C1E361DC9892D316A5CF22C9C42ACD41AF0)

例如代码进入add方法的定义处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/fWG6K5cQR72VOQzkwoH2iA/zh-cn_image_0000002821823895.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC2342AB59E162D25CC6ABA3DC3943B2243B272EE3BE163DE3BC91A29F12A152)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/_Ig_8qowQ2G-NeIoky4qPg/zh-cn_image_0000002821823891.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=F93CD0930EC4D6307C603EF07964740A7D4655F192936974930EB780066E1A39)

### Step Out

点击Step Out![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/E0lvGd0OSXebf4MHmopwOw/zh-cn_image_0000002793023946.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=F441CD39698A344F246FD6B0037A3A281D143CFEF1F2F214B4F982E8A6ED9483)，代码会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/9me927EOTAOBN0oGgHYsFA/zh-cn_image_0000002821743891.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=E166325E27F12C8D1F5584F76E958211434CF7631007E6DA9071DAD8E52D12E1)

### Run to Cursor

点击Run to Cursor![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/X2j4gn1nRoSM7Yq1oA8BYw/zh-cn_image_0000002793023948.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=64A1395E53377B91D55531261137981E5684832F349FA2D47D591A1C8F5A0098)，代码停留在鼠标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/WROwR817Qhu_ebAMneYyXg/zh-cn_image_0000002792863986.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E8463AC461F1A6948775E70FAB92A3ADA82B44F4A8C75ED6CFCCCCD1DD14E24)

### JSVM Debug Port

点击JSVM Debug Port![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/ufsESSBJQpiIF54lyKHlyA/zh-cn_image_0000002793023960.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6FE52CD07ECBCDE519FBE4E34315522B3B1E798B43F403260CBE529AA96325A)，弹出输入转发端口的面板，输入端口并点击**OK** 后会开始转发，转发成功后会有弹窗提示，根据提示对JS代码进行调试。具体的调试方法请参考[JSVM-API调试&定位](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。

该功能从DevEco Studio 5.1.0 Release版本开始支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Hcmygb67QzeW4A0C8njX2A/zh-cn_image_0000002792863998.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A73D095A53621D655BFD65A4ACD159060D6752ADB2C582B628E3D38A16CCC9A) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/szzEcsHCRburqoB27-JfXw/zh-cn_image_0000002821743893.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=805EFCC49F3B40B96726E412F23EB6BD5264BF7F0D21BDAA61923E86FCB6196C)

## Console窗格

Console窗格用于展示已加载的ets、js或so。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/6KmwYRlISGaU7po56vpq1w/zh-cn_image_0000002821743889.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C0AEE4616975506CB5766A8E5B4CAEC5177727AE9B6D0740CB357468FBA0277)

