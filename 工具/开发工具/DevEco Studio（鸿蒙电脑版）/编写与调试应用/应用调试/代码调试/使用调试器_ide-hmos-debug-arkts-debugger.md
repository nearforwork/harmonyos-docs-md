# 使用调试器

调试界面有两个窗格，分别是"调试器"和"调试器控制台"。第一个窗格"调试器"，用于调试功能；第二个窗格"调试器控制台"用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/dYkBYIdMQ--zEOuD98AFpQ/zh-cn_image_0000002810167036.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AF279AFD78FC1BD1B2DBB330EBAC5D94DD925B3BCB45A04AB57DE6E9791C196)

调试器窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----|:-----------|:-------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/0pqeU8t3SWGHk3vQ2yZa_Q/zh-cn_image_0000002810167044.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF80634C93FFB4049D5B2846726903DCCD10A77866527D7A6FF2D5C6080E69D2)|继续|**F9**|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/wQ-d8QqTTxujUs6yAz9BOg/zh-cn_image_0000002838446969.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=64E9DB512076E2582595FAF6DD77B5D18FCEE2E92BB038659BE90865B0FE9966)|单步跳过|**F8**|在单步调试时，直接前进到下一行（如果函数中存在子函数，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/IMsZkjCCQdGrq0UnJuxZzA/zh-cn_image_0000002810327036.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=49E3EF62C553243A07FBC0D8D381817037E8F80EDB000E30079E834A8CAFCCF5)|单步执行|**F7**|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/4EFm4ds2ToiynBgQYPGX9w/zh-cn_image_0000002810167046.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA2E6DC60C6628A17CCF97D217972832F25AC7FF19A250445A9AE029B7515CD6)|单步停止|**Shift+F8**|在单步调试执行到子函数内时，单击单步停止会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/OuEIDxwFSAumHX0UL4NnUQ/zh-cn_image_0000002810327034.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=1754759EA090FA7A72070102AC3CF8A09BCCF1569C47F5A43227664A42072278)|停止|**Ctrl+F2**|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/ySmpbrlmThK332poiN9DPw/zh-cn_image_0000002810167038.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=94D5727201B43FC0F519BF979A6E2AF4813DC7F391042B5E0FA741C7B2A568E5)|运行到光标处|**Alt+F6**|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/Rt2r83VNSd6-x0U5z38y6A/zh-cn_image_0000002838446977.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0C2348C94FB1361BFE1C5E6CDE5158AB6EDC6E920621653AD5F30F1A57B8273)|重启调试|**Ctrl+F5**|重新启动调试。|
[**表1**调试器按钮]

### 继续

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/89V6mZqGQXyOM7Y7habSfA/zh-cn_image_0000002838446975.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=E875E830A31CAC6779C094C536B188F8E6A5476E4B6FA35633862186D5A7B08E)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/pv1BdF-cQLGN7tjsVYYwjg/zh-cn_image_0000002838446979.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A03399D403112D923438474AD3827A327BB144F36D70B48C2EC853C5591A6DE)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/wtKbeFSlT1KRKnmyp4m5jw/zh-cn_image_0000002810327030.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1D8F983751692D2DD404B86267712B2ED0B92D8F1A021CF333C905096242DEF)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/sTF52TzHRX-iJA4L9gOJMw/zh-cn_image_0000002838366967.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=87F71B677A732D08A7BD3F7C372BA7BAA0D727333E8BC537389BB70B12FF2B66)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/ABIN3cE5Rsq-opXmu_xETg/zh-cn_image_0000002838446971.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1EEAFC3F3BBF3BD947E9B503653B42D49AB009B1318E8C293798E90B5567B76)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/gv18Qs8wRYSDDjs3RXshSw/zh-cn_image_0000002838366959.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAB22AEB859FBDF9EBBD0EB40C5EDC67B33254ACC0A2BABF9632BD7F5D9EACD6)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/Ygv64ffHQHiwLCITu8Khvw/zh-cn_image_0000002838366961.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=3641771D6FA994AE42DBB9AA95E0315A1C8DA562B9BBA36AB0A73B9AA5051BFF)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/fwR4BoGdT2G-N7XwibE2Dw/zh-cn_image_0000002810167050.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ED1C7698018CC15C5B5C0E5E12026F5AEAC07BECF11A8A05D2B32BB9F6791C6)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/h1GSAfPDQFqSKKgu67wU8g/zh-cn_image_0000002838446973.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB3908D376AA18EB8B85FEFB6D8C2CB91F5FE73D9CBE42EA25A61E2E62232315)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/v75vSuTpQmqMs78u3PBtXg/zh-cn_image_0000002810167048.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=96A63236C8CCCA7CC8BF44A00ACF9AF76BC85A71B166274BD30CC87A278476A7)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/Q0pqkndaTMq79dJAbsb1xw/zh-cn_image_0000002810327032.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=99BD3C08D360FBD471F1FB7D09D96190817FB3E4AF45C2F3D895A391489A5C2D)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/a9lpmWReT3Gk1m34JHd-wA/zh-cn_image_0000002838366963.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=51732602D291DD181C7E5B6F5EE2B21CED0C517AB40757FECE02C33EDA727ECE)

