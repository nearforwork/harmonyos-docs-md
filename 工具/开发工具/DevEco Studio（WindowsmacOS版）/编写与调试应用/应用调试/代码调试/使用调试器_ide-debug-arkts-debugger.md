# 使用调试器

Debug界面有三个tab页，分别是"entry"、"entry(PandaDebugger)"和"entry(Native)"。

通常第一个tab页"entry"用于展示推包安装过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/XK7gs5giSWeUQwypddBDLg/zh-cn_image_0000002821743897.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FDE98A1B0A77B4A64975E464C9350FD8011ED7C732000900E8CFA28F611A843)

第二个tab页"entry(PandaDebugger)"和第三个tab页"entry(Native)"是调试器，用于调试Debugger功能，其中"entry(Native)"仅在涉及Native调试时才会拉起。调试器包含两个窗格，**[Debugger](#section1437520119316)** 和**[Console](#section327153017314)**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/0lpZJf7tRt-CFp4lVmNotQ/zh-cn_image_0000002821823905.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=662EEEA2C1668D99C362BCEBEA9B26B2C3478C481DF1EA08450951245E5F7704)

## Debugger窗格

Debugger显示两个独立的窗格：

* 左侧区域是Frames，当应用调试到某个断点时，Frames区会显示当前代码所引用的代码位置。
* 右侧区域是Variables，用于展示当前变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/_ci6T8AlRuCddY12bpZ2gg/zh-cn_image_0000002821823889.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F2CF129E361FC0505F4A39B236D08C448481F05013B886C4DE702D979D9D9F8)

Debugger窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:----------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/u3I58f6mRIiRG2CqXTZnlA/zh-cn_image_0000002821743903.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=88DDB391FB04B10B959B4ABB95D8876ED0EC36E86C766F2563AED7008BCA5C77)|Resume Program|**F9** （macOS为**Option+Command+R**）|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/TT0-NKxwR3WJ-frrenpr2w/zh-cn_image_0000002821823899.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B6570FB1353598FFAEAC4A31DB61896B9C11C748F5F1803E0947213A6ED6BDE)|Step Over|**F8** （macOS为**F8**）|在单步调试时，直接前进到下一行（如果在函数中存在子函数时，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/LP15POW6R0KPvOHTc19XiQ/zh-cn_image_0000002792863988.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=09305565ADF74BEBA6F48B177635B04E226DFCAF72C5FF53AFB897C632C86085)|Step Into|**F7** （macOS为**F7**）|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/vyYJ9Kq8TdOIMTrXQyMPIA/zh-cn_image_0000002793023944.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D538077CD573C6AD3346B8D37B4628D4ACD037E8D21DA98B82C58757F7F198B)|Smart Step Into|**Shift+F7** （macOS为**Shift+F7**）|代码行存在多个函数嵌套或调用时，可以智能步入选择想进入的方法。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/VO6q1mq5RtO49aVZ6h1MHQ/zh-cn_image_0000002821823893.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=00DC4F952D58132EB909937B3C4CC915792CA9B954E296BCC055407F001F5A26)|Step Out|**Shift+F8** （macOS为**Shift+F8**）|在单步调试执行到子函数内时，单击Step Out会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/M48Pa9HyQUeQ5Cz-bFlK9Q/zh-cn_image_0000002792863984.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB948BBE312C3B8E0F7C6DE58D308B7FBAF89A869E30CAF72AB0B2454E7AAB9)|Stop|**Ctrl+F2** （macOS为**Command+F2**）|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/4wWmfwSHTzyQsTKId9Q5wQ/zh-cn_image_0000002821743885.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=D071E61393C44FB02ECC36AF97557B999C01D2FD0DF3A66649F4080955E96C5D)|Run To Cursor|**Alt+F9** （macOS为**Option+F9**）|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/B-1UQpMVR2SnJgf4cqFUlA/zh-cn_image_0000002792863996.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=0591DC218AB3315809475372C501BCF0B21BE7B53D7F5EB72E03B1A83675F49D)|JSVM Debug Port|无|转发JSVM调试的端口，转发后可以在浏览器的DevTools工具上进行[JSVM-API调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。 > 说明 > 仅Native调试器中支持该按钮。|
[**表1**调试器按钮]

### Resume Program

点击Resume Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/c6lcNcHdR6iFOIiSusHx_Q/zh-cn_image_0000002821823901.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=4296E1A9C99768F08B6F4DA359C9D9EDD7A72C2796AA8F54A6E9CCEFCAEEAE2D)，如果存在断点，命中下一个断点，并展示对应的Frames和Variables信息；如果不存在断点，设备上的应用正常运行，Frames和Variables信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/opWT7lSNSGeJx3pAfvyF2A/zh-cn_image_0000002792863982.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=631C2855A91323CC58BCB5E2B12C1E08E0555A83FE9D44C3A22FFF0EED783B87)

### Pause Program

点击Pause Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/353owxc-RQuDI_pk73ATIQ/zh-cn_image_0000002792863990.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F181FF2A5E24C5AE6837F6DB26E3E5C4C884DE886CA6D3A3190572A99AF28D8)，存在对应源代码时，应用会暂停。

### Step Over

点击Step Over![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/yPp0fFcER9-HQNI788SIBA/zh-cn_image_0000002793023952.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB53C56D2947E9EC3B8000835EDC70377E384627020CDD1CDBCACEBC99CCB97D)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/zghmTsYXSfeneb8ANsz0Vw/zh-cn_image_0000002793023954.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=523D66ED4EE906A7ABBCEC73EA6D5F3B8F4EE96CB03CACFB9A5F8E996A851928)

### Step Into

点击Step Into![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/aVQ7VziLQVKnRDCS0p28JA/zh-cn_image_0000002821823907.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=85AD4040FDCC26AEF5FF89EC5081C737636DB98F461D51A56351E6BC5A8595E0)，当前代码进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/t3cSLrr1TiyNXQFO9xCLdw/zh-cn_image_0000002821743887.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F0946841617E12E5DDA5BF2E7694615EB5A19F4CC5C846CB46CE765013B277B)

例如代码进入add方法的定义处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/c1BWSD79QDSqyp5skqCLIw/zh-cn_image_0000002821823895.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=E61BB6B0336C46245365F33818E0812956DDBBA5D3FD1FAD6BADF3E87622052A)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/JW7zRgdoQ0SUav4h5_poAg/zh-cn_image_0000002821823891.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=80A5BB84D3BA0A34815CE6D1976957D5FC83F8B1A6C9947896A839E27838F08A)

### Step Out

点击Step Out![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/qDr7hH9yRni3Nv1mF3WoOA/zh-cn_image_0000002793023946.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=316C9658A1F3302EEB4EB75EBB75952E88E8B6E8AA453076887F4AEA61C65C6D)，代码会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/K8setLz3QeeFiOqGCyMGmg/zh-cn_image_0000002821743891.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=E772A464BC3205A069340AB7592E22A269714C1C5F442CA8429A10F8F4A3F3F9)

### Run to Cursor

点击Run to Cursor![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/TpjVdvtjRo2oTXcT0y1meQ/zh-cn_image_0000002793023948.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=A594A60D2D5FABD48E81440905945FC07A2124D491256969FC02C6AB91CE6B06)，代码停留在鼠标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/1n1kz1o5RwqfUqDuO-K5ew/zh-cn_image_0000002792863986.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=9595237C46CDA7C9D7287CC3092DACB178D7C91DA024BD5B16EFA48ADC0F8322)

### JSVM Debug Port

点击JSVM Debug Port![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/a4qDqKcPSHOkJpQ6kAZyIw/zh-cn_image_0000002793023960.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7BA28FBA4339298AE6AC8D4B80B3617C345677099B2B9B11050AFCF4DFC92E7)，弹出输入转发端口的面板，输入端口并点击**OK** 后会开始转发，转发成功后会有弹窗提示，根据提示对JS代码进行调试。具体的调试方法请参考[JSVM-API调试&定位](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。

该功能从DevEco Studio 5.1.0 Release版本开始支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/dyvjf_aCQta_JOXhWNheLA/zh-cn_image_0000002792863998.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=B53B0C13D7FBBD5F2DE4B8CC0BAAE57A8E5D9D353E802434EA1B230D9049728C) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/0c2-wfXyTDOTFZqSjwvVDw/zh-cn_image_0000002821743893.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1F76BB89EEAF459BAC7E56F722633696BB8DA9BD87149DF858A205EF448A3C7)

## Console窗格

Console窗格用于展示已加载的ets、js或so。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/YdOOsgFzQyK_rniJ2TbW5A/zh-cn_image_0000002821743889.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=2761551D1FCE45273363661C85CE5423C2F87A3DD66A1EA7BF5071C6DA83BFBA)

