# 使用调试器

Debug界面有三个tab页，分别是"entry"、"entry(PandaDebugger)"和"entry(Native)"。

通常第一个tab页"entry"用于展示推包安装过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/UM2A811ATqe2jDOzR5LCGQ/zh-cn_image_0000002838591027.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=954F310CC49BCDB8549DF10D8019EF504776CA3C581C06C1108FD5784DF3440A)

第二个tab页"entry(PandaDebugger)"和第三个tab页"entry(Native)"是调试器，用于调试Debugger功能，其中"entry(Native)"仅在涉及Native调试时才会拉起。调试器包含两个窗格，**[Debugger](#section1437520119316)** 和**[Console](#section327153017314)**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/pLwQVM5VTqGjtGT3asnOPQ/zh-cn_image_0000002838711047.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=38510E6D766A207BF5B15E7219BC5CD80C3E7B8DC877EC6C65D742344B0EE018)

## Debugger窗格

Debugger显示两个独立的窗格：

* 左侧区域是Frames，当应用调试到某个断点时，Frames区会显示当前代码所引用的代码位置。
* 右侧区域是Variables，用于展示当前变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/CMP9i4NpTg64NfAbkBz5ig/zh-cn_image_0000002838711057.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=3965B4B4F053D0CB42547A96CA3856BD504600CCB66423794B12AAAD5B9573E3)

Debugger窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:----------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/0YpWuTwDTrespi999Z5Stg/zh-cn_image_0000002838591035.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FB8E5E007F395119D8337EB1111F50CFB4CDB1D0159DA7A539BFD328B7857C2)|Resume Program|**F9** （macOS为**Option+Command+R**）|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/4RPCGbhCTZy6ZyZeY-EJCg/zh-cn_image_0000002810591118.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC5EE2D1D10481493A9B035B8A720EB0E86F5D5D8AECF0F78D193DAB2A20F627)|Step Over|**F8** （macOS为**F8**）|在单步调试时，直接前进到下一行（如果在函数中存在子函数时，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/BbJ1-LhZTFe-W0tEhMu2eQ/zh-cn_image_0000002810431122.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=735E5E25770FF8363CC3B957D715C18A79D02BD8BFE7ACC63679E1684688D3BA)|Step Into|**F7** （macOS为**F7**）|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/uGau6RXrTHmIhAkD-IIbIA/zh-cn_image_0000002838591045.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=304367016D384A8B9C764C0CE7BE33F09EFFD8D43192EA0DF8237A0E8ADCA791)|Smart Step Into|**Shift+F7** （macOS为**Shift+F7**）|代码行存在多个函数嵌套或调用时，可以智能步入选择想进入的方法。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/codGWVUdTa2tyB9nkSum9Q/zh-cn_image_0000002838711039.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=B30696C37749AE434219A3A03E1D868B9A17225CFB4E8F560D6CCC76D449F230)|Step Out|**Shift+F8** （macOS为**Shift+F8**）|在单步调试执行到子函数内时，单击Step Out会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/G4WIs8zoRUyg8PeHs8I_Hw/zh-cn_image_0000002838711031.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=2151930B6A0961906C3E9DC8EF4BEB3669D7A8FAE24B039C0B5873CFCEB107D1)|Stop|**Ctrl+F2** （macOS为**Command+F2**）|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/iqj6mwuwSCuKL_wY37J_WA/zh-cn_image_0000002810431130.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C041674D4D72CE2DADA67B2B343C4ACEA1719012CE17C19F8F4F65656FFA3AA)|Run To Cursor|**Alt+F9** （macOS为**Option+F9**）|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/MmLtn1dTS2CJn0TvGgJZ8g/zh-cn_image_0000002810431134.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=7144FB2EB2DCFBF6ABC8DC4326F450FDDB14654A90CA5C3BABDCAC9D4561E3ED)|JSVM Debug Port|无|转发JSVM调试的端口，转发后可以在浏览器的DevTools工具上进行[JSVM-API调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。 > 说明 > 仅Native调试器中支持该按钮。|
[**表1**调试器按钮]

### Resume Program

点击Resume Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/f2n1Uu5pToqia2eS3zNGSg/zh-cn_image_0000002810591128.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACA5C900BCC3D0C2C992A43A6DEA4B83F21E7D8F6D46916A895CF62F006A39B8)，如果存在断点，命中下一个断点，并展示对应的Frames和Variables信息；如果不存在断点，设备上的应用正常运行，Frames和Variables信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/YFKwSMzURmK0i4ntCi5sJw/zh-cn_image_0000002838591021.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0E0A77C54C1D197A4D63691C100CB7D5D387A23E847D8310E8475EAC7FE5880)

### Pause Program

点击Pause Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/6zC26i6qSjyMZUQipwDOCg/zh-cn_image_0000002810591124.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5BA1B608E23660C0AB3986A761A7D2ACBBD11E082D403025A51910EC9DF5598)，存在对应源代码时，应用会暂停。

### Step Over

点击Step Over![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/68wmiUnGSg2vngYKY3z8uw/zh-cn_image_0000002838711051.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=B38094FFDB772DB0CF0FD5ED19B3EEA3DEB53EEEA6796FFF0CA876ADCCF0545E)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/VSvAhLfNSIuSK2Rgf-zg5Q/zh-cn_image_0000002810431128.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9D1938F18AC29223BE20AB3D22422BEFD7F6D3A3D47D88A59031B8123652354)

### Step Into

点击Step Into![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/3M4VGYFIQbS5XymuQTBchA/zh-cn_image_0000002810431124.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DA9A4328B5FCED1166475499960CBE8ECF1F7D694A6C2B1D42BEB10E235EEC5)，当前代码进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/F9jJbc6qTDSHFEpWatWmwg/zh-cn_image_0000002838591039.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=83799474D2234232B6F570656F6D45032C2F1CD934874F617EB19443B2E4F368)

例如代码进入add方法的定义处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/eurABHUPSyiAQscAaO2dBg/zh-cn_image_0000002838711045.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0190D7A37C4691A7FA06C8BE34469AA747529FD277D17E93BB3CACB9E85D45E)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Cx75HxQ3RzutqhlpoNTNiA/zh-cn_image_0000002810431118.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FC4788CAE40D6FF09C1576CF407CB9BA0F75BA5E5D5030404D80B59C6710271)

### Step Out

点击Step Out![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/DY14cWlnRBqNf5U1pVbo7Q/zh-cn_image_0000002838711061.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=2974A24B664D448E35C3885EC5C2738296872647888CE48DA6334B4A2195DE62)，代码会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/n74ER7hYQl-kfrhKCrgqVQ/zh-cn_image_0000002810591110.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=91099409F4031CA2505178AB2DA59C09D121DF90ACBCC58B7AF2856765A7A355)

### Run to Cursor

点击Run to Cursor![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/Tr836qh0R12mSIBO0ZPkbQ/zh-cn_image_0000002810591132.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=439D3D81A7ACD275EB03201B7671825B7B9B1FF435466FD0A322E79A43D98B5F)，代码停留在鼠标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/R3Usc3ipTIqFHXV9ag7Mbw/zh-cn_image_0000002838591033.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=B115A56830F46E6FC93BACB02D2A76CFD96D84E612BC8E6A13A206B3308EB886)

### JSVM Debug Port

点击JSVM Debug Port![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/rQOvEOuETE-nC1r5NeR9lQ/zh-cn_image_0000002838591029.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A5247BB224F5801B58DB1B82356ABD984AA73405FB77211C105AAFD4013BD03)，弹出输入转发端口的面板，输入端口并点击**OK** 后会开始转发，转发成功后会有弹窗提示，根据提示对JS代码进行调试。具体的调试方法请参考[JSVM-API调试&定位](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。

该功能从DevEco Studio 5.1.0 Release版本开始支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/YXPOmtU9RHCyEVkBvt-Zqw/zh-cn_image_0000002838591041.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA30173D1EEB5608C1CD55BDC4974EA7856915423B6BC4D4FDDD9701D6C6F775) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/JcvQJd1RSkaq7SiAjEgkjw/zh-cn_image_0000002838711033.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAA7BA093DFF85100F128B9429B3F77DA5FCCE80C32B7CDC74E9EDDED7152EFD)

## Console窗格

Console窗格用于展示已加载的ets、js或so。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/zUCSCtfrSBG47yZcQfACYA/zh-cn_image_0000002810591122.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AC908BFC0EE46D7B9BA67BFF1F25DDBB4506F2EC35DC07141260BD620D3C0C4)

