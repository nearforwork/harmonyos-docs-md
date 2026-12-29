# 使用调试器

Debug界面有三个tab页，分别是"entry"、"entry(PandaDebugger)"和"entry(Native)"。

通常第一个tab页"entry"用于展示推包安装过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/_D3G_QN1S2aGW-HczegtKw/zh-cn_image_0000002821743897.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC1186CC9E18C6E6141663ED4555E49ADC6A8F4CED69D3DCDF701F4E7247DB64)

第二个tab页"entry(PandaDebugger)"和第三个tab页"entry(Native)"是调试器，用于调试Debugger功能，其中"entry(Native)"仅在涉及Native调试时才会拉起。调试器包含两个窗格，**[Debugger](#section1437520119316)** 和**[Console](#section327153017314)**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/9zat-bpvQM-GvR2OCtJD_g/zh-cn_image_0000002821823905.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=33C8B95CABD081ACBEB0BB25DCFC362BE12CD913701AAA7E0F8CF5B0B67289E0)

## Debugger窗格

Debugger显示两个独立的窗格：

* 左侧区域是Frames，当应用调试到某个断点时，Frames区会显示当前代码所引用的代码位置。
* 右侧区域是Variables，用于展示当前变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/MyMf9_QfSZmy7ycMYw3e1A/zh-cn_image_0000002821823889.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=529A5D5D3E125E24022F387BC972F13A9151AD97FFDAEB07C96CFCC0C6285E11)

Debugger窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:----------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/ymLwMlq1T52zChoDY1LVlQ/zh-cn_image_0000002821743903.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FDAEFB0849279DE40254965CAD84356DE024F2D297133D257F2FF211A483A4C)|Resume Program|**F9** （macOS为**Option+Command+R**）|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/9FXyiw6ZRAuvdMe7jfOz3A/zh-cn_image_0000002821823899.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A12F8D82755038A9E3448AAF69C7DCB0E82C07A7F6A3CDA419EDB62D9415BEE1)|Step Over|**F8** （macOS为**F8**）|在单步调试时，直接前进到下一行（如果在函数中存在子函数时，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/KGKrbNrdSoiIHtUZYMl2Fw/zh-cn_image_0000002792863988.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=60A7BA045C4C67CCA7F26EED8705F77A3B7330BD9EF7ADEF5160199B380542D6)|Step Into|**F7** （macOS为**F7**）|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/A8K9yDz1Q4S2tbYGhtwGRw/zh-cn_image_0000002793023944.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BC0AA27137E3D4FFC11D17F1160519661C9B5E7F6D15FB863838D5A13548985)|Smart Step Into|**Shift+F7** （macOS为**Shift+F7**）|代码行存在多个函数嵌套或调用时，可以智能步入选择想进入的方法。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/88BqTfVvQKu_10-VVaQ7_w/zh-cn_image_0000002821823893.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F941D7FF5C358714DBDBBD4E87074599F4246A7F636A94E73E397A87F0964C59)|Step Out|**Shift+F8** （macOS为**Shift+F8**）|在单步调试执行到子函数内时，单击Step Out会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/AR5qJ_l0SAuiKk6SF63EsA/zh-cn_image_0000002792863984.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FF39EA6AA25B921AB58ADC840FEF6F5D66D262B91B19311E905B1CE15408D8E)|Stop|**Ctrl+F2** （macOS为**Command+F2**）|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/SwlkFKwwRkWEG-j9RsNR1g/zh-cn_image_0000002821743885.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B386D33A24F72DC9226C5698401505BD4B6A30C85049AFAAE597AFA21FCF5BE6)|Run To Cursor|**Alt+F9** （macOS为**Option+F9**）|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/1p5q6jWsRgiut-hEZkUdSQ/zh-cn_image_0000002792863996.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A18687E8EAD1EFA25D357295021DF28C514FFA8866A200D81235DFDD08B2615)|JSVM Debug Port|无|转发JSVM调试的端口，转发后可以在浏览器的DevTools工具上进行[JSVM-API调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。 > 说明 > 仅Native调试器中支持该按钮。|
[**表1**调试器按钮]

### Resume Program

点击Resume Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/GDGF4I2rT1aIVDlZyOXAaQ/zh-cn_image_0000002821823901.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1404871220EE8669171D80A2C0A507F95CBB4D8FC9D81B75493D67D058FC4963)，如果存在断点，命中下一个断点，并展示对应的Frames和Variables信息；如果不存在断点，设备上的应用正常运行，Frames和Variables信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/4EfbdrUkRYKsa_IdQfu_Tw/zh-cn_image_0000002792863982.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6774B452D0A5FA72C798C2ACB0E3AE5C20100E9E34A90CC8B2FA2DDA68D61907)

### Pause Program

点击Pause Program图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/LjxH_rovQDKIsBLTecALqg/zh-cn_image_0000002792863990.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBC3DD0C4E47D8BE9199DDD304F88FC8BD79C4525832C07EF9E478DA8C72756E)，存在对应源代码时，应用会暂停。

### Step Over

点击Step Over![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/ecKC_GrnSHyI0x23TX4xAA/zh-cn_image_0000002793023952.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=80D1384FE23A20878D5731CBB843F3DD5F62BD3ABA270604C0A1BDCAB3D2C197)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/wjPojOvwRpmcHu70AjjRig/zh-cn_image_0000002793023954.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7260215780144B69F55CF81B93B197A48AA796A151EB5E45C4A4B0597548AEF7)

### Step Into

点击Step Into![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/4z7cqweVQb25bV2m4yaFZg/zh-cn_image_0000002821823907.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7221BA9B8AF9E01962E8A914E6C9D228F576A6DE2829F64AE3C9AE5482FF2384)，当前代码进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/XKARk4lzRT-tm4MTNi7vpw/zh-cn_image_0000002821743887.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9219B93F5E791FB5ACC65C15A7A1A1E4B46325B40C544957B06F6449C7A0072A)

例如代码进入add方法的定义处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/HDjxkB5rTJOFXUYcp71BbA/zh-cn_image_0000002821823895.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E38051B0AC9DC57602421BFA5824C97FE7FEB3380D9B57D8875EC82213A4F345)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/df2-KpkjT_iITKxzQpqeZw/zh-cn_image_0000002821823891.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=49197C322FFF0E876225D8C3DEE5DA3AF26ED35F991455C8F348446214671B7D)

### Step Out

点击Step Out![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/D_5rNa4sTpWtBVDKHFTl0A/zh-cn_image_0000002793023946.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A636EB6F6CC494F95B62086843FF925EFB637B1131EA11588E9DB139C572D6D0)，代码会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/JlN24GcXQsadl97dtMFjRA/zh-cn_image_0000002821743891.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DDCFC91DC5D1B8C311F18063F81A39A2AEBF504B7E561C30606B464D7B0EAFB)

### Run to Cursor

点击Run to Cursor![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/BNc2dlEbTW6h4pj7QKaDHQ/zh-cn_image_0000002793023948.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDA1B039DFAA9FE4823CFB3586095D6CAAFA0A35FAC8B5F758B37CD9DB8632FF)，代码停留在鼠标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/QDOSS83lQn-lXeTs3OH8XA/zh-cn_image_0000002792863986.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6E80870CF7EE6F5D5A4D1F6A8050ABA69A8260C2EDA59091F075CD5CA319530)

### JSVM Debug Port

点击JSVM Debug Port![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/qdskWlU9SriVuMTyM5xkOw/zh-cn_image_0000002793023960.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F0E02AC00BFF6109D97FA16064660A82253A4529AE37341DB4613B3C2CEC33D)，弹出输入转发端口的面板，输入端口并点击**OK** 后会开始转发，转发成功后会有弹窗提示，根据提示对JS代码进行调试。具体的调试方法请参考[JSVM-API调试&定位](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/jsvm-debugger-cpuprofiler-heapsnapshot)。

该功能从DevEco Studio 5.1.0 Release版本开始支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/erxGLLNqSZW5koJJxGdHFw/zh-cn_image_0000002792863998.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CE424467FEF5B2BB5B9BE351CC0FE2DEFFC6545D7D6509C01A1FEEFEC8D87FA) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/Bb5-aGnGSIe8wcPOBfy2DA/zh-cn_image_0000002821743893.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FA4E7D3E88B0195909D035222967DCAE2BF0DCF88A76F11837E5C317CD6C06E)

## Console窗格

Console窗格用于展示已加载的ets、js或so。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/Ht5cT4-FTD2GMi_MkzrsQw/zh-cn_image_0000002821743889.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B3EE4C49557B5A56475012A3ABCD6F47F180CAECB97161A8FAB611541455AA3)

