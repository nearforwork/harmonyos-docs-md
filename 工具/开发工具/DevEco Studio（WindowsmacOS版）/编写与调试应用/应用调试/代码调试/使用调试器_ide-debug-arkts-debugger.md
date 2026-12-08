# 使用调试器

Debug界面有三个tab页，分别是"entry"、"entry(PandaDebugger)"和"entry(Native)"。

通常第一个tab页"entry"用于展示推包安装过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/GFmyetbIRQidqKXjhiotEw/zh-cn_image_0000002821743897.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9B66DE285D15A3AD5106AF315474B7435EA590E8C1305323D59F1AE0C4921F9)

第二个tab页"entry(PandaDebugger)"和第三个tab页"entry(Native)"是调试器，用于调试Debugger功能，其中"entry(Native)"仅在涉及Native调试时才会拉起。调试器包含两个窗格，**[Debugger](#section1437520119316)** 和**[Console](#section327153017314)**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/fprfTgVoRDKYQl5eN9i46Q/zh-cn_image_0000002821823905.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F06B9A573428A6EBBB2B7EFD3C4529AD112D80E62DA6A1B4CECEE0F8B07E118)

## Debugger窗格

Debugger显示两个独立的窗格：

* 左侧区域是Frames，当应用调试到某个断点时，Frames区会显示当前代码所引用的代码位置。
* 右侧区域是Variables，用于展示当前变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/4OlHmk6oSu276R2p7gzOpQ/zh-cn_image_0000002821823889.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F7FB637025A2E217E55A455CBD49E048B3896CBC4A023163133987505BDDD18)

Debugger窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:----------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/bAJmDDaQTMusNKaXGJoY8Q/zh-cn_image_0000002821743903.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=208289D5249AC1FE04A4141BE5964E34CBB16800415AB4413C846F8F00F0C5E1)|Resume Program|**F9** （macOS为**Option+Command+R**）|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/0dkxoogxTy-POLKq3h1_cQ/zh-cn_image_0000002821823899.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCB58C3190651353379AF499364D58E38CCD8571F0876FD2741E954435BA99A2)|Step Over|**F8** （macOS为**F8**）|在单步调试时，直接前进到下一行（如果在函数中存在子函数时，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/UiGQlGuSSSuA8mDI_LzXPg/zh-cn_image_0000002792863988.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9DD4B7A95B0738787D53947FBBBD3E5E2F8251A385986A0511A3DD84C39E72D)|Step Into|**F7** （macOS为**F7**）|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/GBUIxGIsTNSxqMz78PlAgA/zh-cn_image_0000002793023944.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EBEF407C71B9C35C76AC561001FB7BB1AE6CA419ADEE10A8C1D5A9DA86FE119)|Smart Step Into|**Shift+F7** （macOS为**Shift+F7**）|代码行存在多个函数嵌套或调用时，可以智能步入选择想进入的方法。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/yea5OXISSLqVx0dolGAQGA/zh-cn_image_0000002821823893.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D69631EB25F18614DE21E5F3ED3BF49B536A799720B968582FA2F88124A9388)|Step Out|**Shift+F8** （macOS为**Shift+F8**）|在单步调试执行到子函数内时，单击Step Out会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/qYmf_jWgRweag-CLgx4TEA/zh-cn_image_0000002792863984.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=D54D5D280156445500155208DA3055F45675741DC890F8B27890EDD336908064)|Stop|**Ctrl+F2** （macOS为**Command+F2**）|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/6k39F3adRnG05OHkDKO-Rw/zh-cn_image_0000002821743885.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EE955385DBDAB02B25E3D78FCFED1E2B375286A5694D87AFD5EDF0ACF896B9B)|Run To Cursor|**Alt+F9** （macOS为**Option+F9**）|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/Ys9nSKOlT36JEitQYcjddQ/zh-cn_image_0000002792863996.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=A35B5BE0F9E95CEE226BC5A855270FF26D8BE8B71FCA334EE3B30CE9585EB864)|JSVM Debug Port|无|转发JSVM调试的端口，转发后可以在浏览器的DevTools工具上进行[JSVM-API调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。 > 说明 > 仅Native调试器中支持该按钮。|
[**表1**调试器按钮]

### Resume Program

点击Resume Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/M08IUYZmRiekOsZnvk-qow/zh-cn_image_0000002821823901.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=36377CE176F61C67EA6D34FA389C45C71C70628B2449B2FED9B9EAE05E7E8D30)，如果存在断点，命中下一个断点，并展示对应的Frames和Variables信息；如果不存在断点，设备上的应用正常运行，Frames和Variables信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/vUFdwyvHRyKYI6unQcNOgg/zh-cn_image_0000002792863982.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA0BDD589E9993C0F1D62BB613B2B3CDAFC12968462016099CB5DAD34AD4CB00)

### Pause Program

点击Pause Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/hD52creXSzOVsNPuV5S9Dw/zh-cn_image_0000002792863990.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=64F22B66FBAB980BE8711861279518F824FC38673AFC49BC512DAC0EB83ABC74)，存在对应源代码时，应用会暂停。

### Step Over

点击Step Over![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/RYUAJCHgT_uRyUf2lM5Odg/zh-cn_image_0000002793023952.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2DC54B6CE8DC0EE3B6CFA6ABD410E77F80398C70152A6748FCEAFCBADC99A94)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/Oos3KAnfTf2jmyHezvhMQA/zh-cn_image_0000002793023954.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0DC389DF207E4C7ADAF30620CC7A28105B032A09CA75AA99F9A87983A81C588)

### Step Into

点击Step Into![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/zc8OvGOyS3qsWmGFPOERCg/zh-cn_image_0000002821823907.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=E99DDCDBE73BFBE1E55B32ED55B9BDA81B08957C33C8459F2349F6283FE8277B)，当前代码进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/03sJLcMwRoet9o3R01ERVA/zh-cn_image_0000002821743887.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE4CD7FE36283156D25A7E867E945EDCF26B11F5180D6AB9511DA431B7F3E497)

例如代码进入add方法的定义处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/sWV71bPYSayFdtTMMxcGLA/zh-cn_image_0000002821823895.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E6CAFFBE55403FF6BBADA5735A41AD8C98BDB1C1942C81E027600DC69DF5770)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/cIN1GkX0THebmfeASA_JtQ/zh-cn_image_0000002821823891.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=648AA896EA8AB4B9B7C3C6D9E4AB9692C04AA83ED43481D4FC491AB65122E7AE)

### Step Out

点击Step Out![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/Jo9zNWlXRGCal1UX9vYe3Q/zh-cn_image_0000002793023946.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=3687D76BA87F866636B2B697DB5BC9DC1F4371C5CDEAFE9A64CC3ABDD71AFA45)，代码会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/uDXN_GkFQwSUBbpNVMRWbQ/zh-cn_image_0000002821743891.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=A20F45CF38A40BC72D4B74D874AAA914C120C8D2C4E18534A6C071A29AD5EB49)

### Run to Cursor

点击Run to Cursor![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/z4zQaa-bTcqFWmATCi1E_g/zh-cn_image_0000002793023948.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4AFF720A32C2B479108BE3DAA982F3F837E3A8B46AD4FABA9CC582E904D5F63)，代码停留在鼠标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/RfVHCN_QQSuFE0fP9D9pCQ/zh-cn_image_0000002792863986.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=6393C7AC728A22CC5022AF0B050FECC0FCAA0B6820E7D0429258432E333F1122)

### JSVM Debug Port

点击JSVM Debug Port![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/CoUF7y3SSfW8sFLbrKCPIw/zh-cn_image_0000002793023960.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=943E3AEE63535F1B8D3FE71330B2CFC2DDF454563D566DCDC81C9213E71DB865)，弹出输入转发端口的面板，输入端口并点击**OK** 后会开始转发，转发成功后会有弹窗提示，根据提示对JS代码进行调试。具体的调试方法请参考[JSVM-API调试&定位](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。

该功能从DevEco Studio 5.1.0 Release版本开始支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/W2h5izxmSCOoobtYVBa9Nw/zh-cn_image_0000002792863998.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=40BA000094FF8B16F7B6C72176F877742FDC6EFFD0CC73812D2A211A29E1F083) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/oM2J1tb8TXmPiJTAjZkldA/zh-cn_image_0000002821743893.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=19AE0C75A34310F4F2370084EAC459321D7942CB435B44970D0BF743CE1193ED)

## Console窗格

Console窗格用于展示已加载的ets、js或so。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/5GTaJnNQS6q8EY84epUHdg/zh-cn_image_0000002821743889.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=472B3F4B747154854E3EEDEC35EF4B2C0074EC77F2EB179A2F4BFD154BD227D1)

