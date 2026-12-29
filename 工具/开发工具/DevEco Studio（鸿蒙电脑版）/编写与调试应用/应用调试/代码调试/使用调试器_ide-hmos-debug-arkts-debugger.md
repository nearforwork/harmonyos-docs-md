# 使用调试器

调试界面有两个窗格，分别是"调试器"和"调试器控制台"。第一个窗格"调试器"，用于调试功能；第二个窗格"调试器控制台"用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/yLR5zniLSJ61dsZ6zjZw5g/zh-cn_image_0000002810167036.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E284B1E348D42CC039E3680906E6DD6F6639FC02105CA3AB4AFC4ECA67CB92)

调试器窗格有多个按钮：

|按钮|名称|快捷键|功能|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----|:-----------|:-------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/n4wgyDvySmW-9aeH1vyGdA/zh-cn_image_0000002810167044.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8563C7ABDE64B8FC0456B81CE46312AD162BF7A7F975C58A3AEB87424F6FF76B)|继续|**F9**|当程序执行到断点时停止执行，单击此按钮程序继续执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/-i3NpQImT2uHNOMnYyAi9w/zh-cn_image_0000002838446969.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=59D8D63D344BEE237B21F19BC3A74B4AB2BFCD2202BC6114E65D101B87D0E54D)|单步跳过|**F8**|在单步调试时，直接前进到下一行（如果函数中存在子函数，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/mUpqs3taQrmECU2HAs0i-g/zh-cn_image_0000002810327036.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=67AB46BE985FC511CAF6DC0BE0ABC5CB3934F73981493B79D3D400C8FFA227A2)|单步执行|**F7**|在单步调试时，遇到子函数后，进入子函数并继续单步执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/kimg6cBRRkiNVGrQd7BsFQ/zh-cn_image_0000002810167046.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CBF6709791ACEBD82A9B516EFB7198ED0A20C79E34BF259F5098B5BE2F7A40D)|单步停止|**Shift+F8**|在单步调试执行到子函数内时，单击单步停止会执行完子函数剩余部分，并跳出返回到上一层函数。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/ZcXVuf6QSsy6Mv8OIrhrRw/zh-cn_image_0000002810327034.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1481E2DFBDA3025E169BC9275D69A356F408E5BDFB197173C2956422372976F0)|停止|**Ctrl+F2**|停止调试任务。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/p2e37lYbSPubG51HLyBhFA/zh-cn_image_0000002810167038.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=652BB3367A4D2B431DB71C4D5F766EBDD57101F8E9F1015CB8344711A590288C)|运行到光标处|**Alt+F6**|断点执行到鼠标停留处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/kOvMUKA0R9qw00JMXV3BnQ/zh-cn_image_0000002838446977.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B527249B1C47C19C43462F30796D3928DC7D3C2F94E6F683160F8BDA5338031)|重启调试|**Ctrl+F5**|重新启动调试。|
[**表1**调试器按钮]

### 继续

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/L6ZAiUyYRcmmaeWXbXN2hQ/zh-cn_image_0000002838446975.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2833541C99A5091D26676C938E86F6E2F5D17AC7FEBE1826DF110DF62CC4F53B)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/3E5AikJCQNuTjqxjlZKLEQ/zh-cn_image_0000002838446979.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=04B7C14BA8C1DD1F7B7F12994AF8F254E15C732E793743BAF9E8CA195A95EDFE)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/LCtV05B4QvGuJNSKTnIcZQ/zh-cn_image_0000002810327030.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=659EDDFA8DAB12B964F4669D78D1E77964AC1264F3DEA5C49B5202153868CA89)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/Bqur2Yd4QGO6zyVPYfsPIQ/zh-cn_image_0000002838366967.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=D85163ACCF5BE1EC0F0436E94DD90397EF74723279EEA8B33EF9DD977A9C9119)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Eh9tN7IsRUuMUxoueDJxqQ/zh-cn_image_0000002838446971.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=A77338AC5FB7F87F6DDA2339CFA98EDA5EA0BF2A021F4536AC3D409F1B32C065)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/F5GCTSqTRT-TLE95lXuWng/zh-cn_image_0000002838366959.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFD291368F42C2B342DE6F8B84A0BF101E43E7AA1F607B3D76AF777E901AE750)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/yL4lR5z9TjGVCJVwsvDQbA/zh-cn_image_0000002838366961.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EE8B05AC69D1BD1C9920D6F14345B53939EEC6CC49808CFB944E2A1D2C248EB)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/jEbDDtVASgqggsAJ1y4KVQ/zh-cn_image_0000002810167050.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5448408182983C4B393034D365BEBF1E2CE6592EC4ECCC2AF195AFD983CDD5D8)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/BQ1jaG9tTuqY9Dun0Et4aA/zh-cn_image_0000002838446973.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD617858D1D1E8D5A83B42196F8F1E11853E5142F1CADE1F9095BB5E9A289245)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/afoSesinTBW9A5jPuqnm6g/zh-cn_image_0000002810167048.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7DCEBD675E163811F197E99871C910E0C3FCA9BFB13D7995480C2C96436AAE9)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/1X7CskQNTKi7xNx3s4RnzA/zh-cn_image_0000002810327032.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F28B2BCDE5D38FFAD0B2272468C0DAE56112C0377466E7C6E9FB33B28ED8EE2E)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/fdwlSlFkT0uKOoCUJCXR6g/zh-cn_image_0000002838366963.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=86D1B66F56B74DC19BBEFBB4641DD131319A8F63DAF526714E4F52898CFBA967)

