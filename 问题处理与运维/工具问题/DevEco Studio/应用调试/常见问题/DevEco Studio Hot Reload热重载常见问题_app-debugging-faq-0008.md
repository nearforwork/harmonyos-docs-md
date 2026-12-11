# DevEco Studio Hot Reload热重载常见问题

**Q：修改代码后使用Hot Reload不支持的情况有哪些？**

**A**：问题现象：执行热重载过程中，如果当前修改不支持热重载，控制台会打印蓝色重启链接，提示重新安装并重启。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/UAmW2ygUQOyhf-KYM6OSqg/zh-cn_image_0000002801279197.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F5F6152FD05DAF6D2BB5691BFCC99AAD673C2196372B044CEEC5F03D3D7D12F "点击放大")

解决措施：DevEco Studio的热重载功能支持特定的代码场景。如果修改的代码超出支持范围，系统将提示"当前修改不支持"，并要求重启。具体支持的代码范围，请参阅[Hot Reload使用约束](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hot-reload#section995453874915)。

常见不支持代码场景：

* 不支持@Entry装饰器的struct Index内成员变量和成员函数的新增或修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/Sov4Io3oTtGd7CZfe8TICA/zh-cn_image_0000002772005654.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA5529656A080B8F3C739BD34E035FC6DD3C45E5F04E1F8DD5AA4D6B7CCE9932 "点击放大")

* 不支持@Entry入口文件内class成员函数的新增。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/wKazSFQyRg-j52qgwODLew/zh-cn_image_0000002801285505.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C3028A4E81E151B5B4D678D0C1E62053D6CE6C3624F1635334EACDBDC58ED42 "点击放大")

* 不支持@Entry入口文件内枚举的修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/yVY2-mTfRGWTYBZj8YrQQQ/zh-cn_image_0000002801405429.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1DD715EFC2F0DB8EA23E76F035378E21D8E4A15E9FA3FC961758FDB2B9E7451 "点击放大")


* 不支持import未加载的模块的新增、修改。 若一个代码文件在热重载启动时未被当前文件导入，则不支持在热重载过程中新增对该代码文件的导入。如下图所示，TestC.ets在热重载启动时未在Index.ets中导入，则在热重载过程中不支持在Index.ets中新增导入TestC.ets的语句。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/6ke_6yUaQ4OgojXhXAvjNg/zh-cn_image_0000002772165638.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0B1350BCA87D0F62178EA57038C5FA5D01C8D5E79A7EF334079AF3ED24A1B66 "点击放大")

  如果热重载启动之前import语句处于置灰状态，此文件在编译过程中将不会被编译，属于未加载的模块。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/ymyR1ZiIQO6thbZEEICT_Q/zh-cn_image_0000002772005664.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=518BF54BE411881B5C4A094D0266D685DFE356C5D6F67662179C225334F2A41D "点击放大")
* 不支持顶层闭包变量的修改（但支持顶层闭包的新增、删除）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/v8V5NOOuR3aRDc-lT8ByZw/zh-cn_image_0000002801285515.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=2438EB3A5A288F2124D7A418E1AEEE31978D4509D60D6D584512C9C01AB87E07 "点击放大")

* 支持class类继承，但class继承类和被继承类都不可以放在@Entry入口文件中，建议将class写在非@Entry入口文件中。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/JRsQKF1zQwWWDxQa5-Ag-Q/zh-cn_image_0000002801405463.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAE128C0F2D6F41117CFF87A0C1DFEF7F620D83716FDA4CAE048796E2DC6554D "点击放大")

* 不支持@Entry入口文件内大部分装饰器的修改。 当前Hot Reload不支持大部分装饰器的修改。@Entry入口文件内支持@Styles装饰器的新增和修改，支持@Builder装饰器的修改，但不支持新增，不支持@State装饰器的新增和修改。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/IRFxJhtdQ4yJ9kFb2WLf3g/zh-cn_image_0000002772165676.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0366DC4323E492B606F894B7659451CAE8A8398F2D954E48EFD360E02FFAD42 "点击放大")
* 不支持在@Entry文件内新增、修改其他struct自定义组件。建议以import方式引入。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/2pIetYYnR02c21mnF8jZLA/zh-cn_image_0000002772005706.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=46EA7C66171E043DB56475469957A9F237A5A27B98D1B806A9532A901CD48B4C "点击放大")

* 不支持在@Entry文件内新增、修改与@State变量重名的class或函数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/PI0Dvef_QGOrnpofVX45qg/zh-cn_image_0000002801285559.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=1309BAFE3800783D78E5F0B74EA84DF9F934570F9AEA577E2B7EDFC93AF1DFA7 "点击放大")

* 不支持修改非ets/ts代码文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Ca5mcueZRWa5vXewTDuJjQ/zh-cn_image_0000002801405487.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=193D553E7AA58F36DEBB04AFC191A64F0CD04CBEFF6B9A15C512B98AB4383279 "点击放大")


* 不支持修改worker线程文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/3wa70e86TSquRYt7NL8g2Q/zh-cn_image_0000002772165700.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8190120332BC7DE80F19D9062491026E3A6FF23634F317F5FA6AA9B6613CFEF "点击放大")

