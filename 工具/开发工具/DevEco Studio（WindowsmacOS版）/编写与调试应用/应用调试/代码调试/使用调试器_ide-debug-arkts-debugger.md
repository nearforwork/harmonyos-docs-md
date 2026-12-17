# 使用调试器

Debug界面有三个tab页，分别是"entry"、"entry(PandaDebugger)"和"entry(Native)"。

通常第一个tab页"entry"用于展示推包安装过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/scKdPKnzR1akM7jSExKzxA/zh-cn_image_0000002821743897.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=E21F276EF85DB713D24699CDA199A9FEB975E7C08A759863C34F7F59A8C6B41A)

第二个tab页"entry(PandaDebugger)"和第三个tab页"entry(Native)"是调试器，用于调试Debugger功能，其中"entry(Native)"仅在涉及Native调试时才会拉起。调试器包含两个窗格，**[Debugger](#section1437520119316)** 和**[Console](#section327153017314)**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/xNkTB2oFQt26IdkhfbCmgg/zh-cn_image_0000002821823905.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=88020796D12443038EED41FE9FABE47A4A2D47CAAAFB92B8488A0C3BF3FC3BA4)

## Debugger窗格

Debugger显示两个独立的窗格：

* 左侧区域是Frames，当应用调试到某个断点时，Frames区会显示当前代码所引用的代码位置。
* 右侧区域是Variables，用于展示当前变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/q9GLaDx1R6y7bYgmASZ4Ag/zh-cn_image_0000002821823889.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D2AE529C1C9738D1263080DD2ACA0CE867017C5B7023CBC83B9B2A96EE288E7)

Debugger窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:----------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/vZn-8WCaRCamlfeObN0hHw/zh-cn_image_0000002821743903.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=76719187E3C0B6872FD3DB93A3D5E126052BC435992D577BBDC17F0A1830959C)|Resume Program|**F9** （macOS为**Option+Command+R**）|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/o8f_X_8pR8Cy3rya98ukMg/zh-cn_image_0000002821823899.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=54D8594C7A8B5FAFBF5E6A6A9C19DD19558AB274076B402CFDAA6C6542824A93)|Step Over|**F8** （macOS为**F8**）|在单步调试时，直接前进到下一行（如果在函数中存在子函数时，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/sBrqiQNBRbucwyDxbO6AWA/zh-cn_image_0000002792863988.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D6576009F331D36F7B002FB06A5F13D79B8C844D50E6EFDAF5541FE0B975CBE)|Step Into|**F7** （macOS为**F7**）|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/7j4L3Wf7SBqN_n6UOtYoqQ/zh-cn_image_0000002793023944.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDDBF61E20F50705A689D8AD6734D55E2D84034E05F78C5AF99492A01D6AFD09)|Smart Step Into|**Shift+F7** （macOS为**Shift+F7**）|代码行存在多个函数嵌套或调用时，可以智能步入选择想进入的方法。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/P5Ly3-3ySqaJdFnr1VlP4g/zh-cn_image_0000002821823893.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=E72FDEC052DFB0A1A519F591FE24999687BB5E18C6C49B647E8FE297130E4C4A)|Step Out|**Shift+F8** （macOS为**Shift+F8**）|在单步调试执行到子函数内时，单击Step Out会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/VQo-6GEvSL6v9fEQx_37qA/zh-cn_image_0000002792863984.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=88848858251C9E739DE896052259C84F4A8280A58467B2999D53CE6F4DFA41B8)|Stop|**Ctrl+F2** （macOS为**Command+F2**）|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/lAkPjBqySLiTaFViKyxA7g/zh-cn_image_0000002821743885.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=B48381D9B6DBD2AF0671116C954A876E94F60220A1AC7C59374C0BDF1CCF6FD2)|Run To Cursor|**Alt+F9** （macOS为**Option+F9**）|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/mUVv2altQFG1ra_om1UxKQ/zh-cn_image_0000002792863996.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=171DBD68B75F8FEC617ADFAE4103BC91402D2A10644F514E961C16076C815843)|JSVM Debug Port|无|转发JSVM调试的端口，转发后可以在浏览器的DevTools工具上进行[JSVM-API调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。 > 说明 > 仅Native调试器中支持该按钮。|
[**表1**调试器按钮]

### Resume Program

点击Resume Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/BWZQVjpMSr2kwWzASCwHHQ/zh-cn_image_0000002821823901.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCF4551A3589D2F413D1F9B1BFECBA8DBB34B9E3B61E5CC929606704CAE306B0)，如果存在断点，命中下一个断点，并展示对应的Frames和Variables信息；如果不存在断点，设备上的应用正常运行，Frames和Variables信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/8xJ_mGhuSTWqv0X-N9VetA/zh-cn_image_0000002792863982.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CA4D8E359750B640990CD90D1D65C2B1D2D08A2409D17250462589A63EF6F9A)

### Pause Program

点击Pause Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/NMRN18X4SautEnXbQeSE1Q/zh-cn_image_0000002792863990.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD92AF8ACA601622733ED02021E7D763CEB24D5D1B7B19C29E65439E918B78F6)，存在对应源代码时，应用会暂停。

### Step Over

点击Step Over![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/onq0xJkRQtibhyMQVGuHpw/zh-cn_image_0000002793023952.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=29B27A0EABD9F1E76D6571EDED34E3FAD1A63208AAC623001A855F0686F4C4A6)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/L-xhtjKISUC72eaDDP0wGQ/zh-cn_image_0000002793023954.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=245C60D4A9FA025511E1530D0FE38514B0349A81A5B0972EB8096B5177ED8767)

### Step Into

点击Step Into![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/zCV2MUVnShWRPipTkLNAPQ/zh-cn_image_0000002821823907.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E6418B850436A0B55A71DBCD88F07B25876E42CBD0C27C98FF406F667BDB089)，当前代码进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/t2bcsdNpSHSmbsEKEkBAZg/zh-cn_image_0000002821743887.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C116BF669277127BD4B9A4379B35D1103A5BFBEE3CEA08F2309B5108DA28B80)

例如代码进入add方法的定义处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/2-dihW7eSh-ILBMtVKkeLA/zh-cn_image_0000002821823895.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=72F19CE7F48BBD1C5CD7904B16337045E6BED526E828D78F21F5384CB4D2A6DA)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/-8kNDTV_T_KI8Q8kOASuag/zh-cn_image_0000002821823891.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A59D36340794B4B752408B8F613ADD975C655F6B44BF018AE9EAFCA5BED5422)

### Step Out

点击Step Out![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/1CkG3iBpSJm0-b_xS92cfg/zh-cn_image_0000002793023946.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=54B9AB62F6A403377C09E5D78B18A37B6D033F65B8B18F862703EBF0D708EE0C)，代码会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/yUIdEH_7RgWwZzEY8I3Umg/zh-cn_image_0000002821743891.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=79F6CA8DDD2FA7A2D3A551ED71CC6AC13332D52EB7D809E32399625E064881F3)

### Run to Cursor

点击Run to Cursor![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/UxStcKv-Ru2jSwQpAjqBkw/zh-cn_image_0000002793023948.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E9E3F75E37A8EEC9C463CCB099EA6418BECF3CE7CEBE1DC4404152615B27DA3)，代码停留在鼠标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/YXH6d7ZUT4ufpGWpmsPLzA/zh-cn_image_0000002792863986.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F862350FFE325FB057D7F8262BFAFE3B8F6CE035899119926323FE8402842D4)

### JSVM Debug Port

点击JSVM Debug Port![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/ZYMpxu0lSmCTZAXju8sXFA/zh-cn_image_0000002793023960.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=5527174EF4E3D057974CFC81BCBF82061F4E8DB914E3B17B09A831DBBB8E69C9)，弹出输入转发端口的面板，输入端口并点击**OK** 后会开始转发，转发成功后会有弹窗提示，根据提示对JS代码进行调试。具体的调试方法请参考[JSVM-API调试&定位](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。

该功能从DevEco Studio 5.1.0 Release版本开始支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/WaEvcGAtT7i4YZh_DJbE5w/zh-cn_image_0000002792863998.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A1BA4564AF2377B672E30B99025100B265FCCD596993446C1BF60A8E825148A) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/umTujoI-RxKWf1i1S5FHww/zh-cn_image_0000002821743893.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFE4BECA9F16BE7235D6FF76264A83C30F9DB594C1B7AAD55C64BF9B12BA93A0)

## Console窗格

Console窗格用于展示已加载的ets、js或so。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/8nCc4OoqSuO4XdMtoXROoQ/zh-cn_image_0000002821743889.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=93B41FBA7AE5698BFF5633ABB3A0052EA5236C3BC0415EE6654A6980301C7771)

