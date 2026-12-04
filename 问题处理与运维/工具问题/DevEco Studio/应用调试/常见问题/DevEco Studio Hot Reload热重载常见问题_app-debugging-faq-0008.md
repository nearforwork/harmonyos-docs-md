# DevEco Studio Hot Reload热重载常见问题

**Q：修改代码后使用Hot Reload不支持的情况有哪些？**

**A**：问题现象：执行热重载过程中，如果当前修改不支持热重载，控制台会打印蓝色重启链接，提示重新安装并重启。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/UAmW2ygUQOyhf-KYM6OSqg/zh-cn_image_0000002801279197.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=F38D7FBE9F0C7D842E8AC4549E29B3F60AC68F253183495007FDF0554B307EE5 "点击放大")

解决措施：DevEco Studio的热重载功能支持特定的代码场景。如果修改的代码超出支持范围，系统将提示"当前修改不支持"，并要求重启。具体支持的代码范围，请参阅[Hot Reload使用约束](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hot-reload#section995453874915)。

常见不支持代码场景：

* 不支持@Entry装饰器的struct Index内成员变量和成员函数的新增或修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/Sov4Io3oTtGd7CZfe8TICA/zh-cn_image_0000002772005654.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=E761FF911F8F7D0BBF7CB81741F1D2ED8184B80E45AD7E37DAFF401355C9A3D9 "点击放大")

* 不支持@Entry入口文件内class成员函数的新增。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/wKazSFQyRg-j52qgwODLew/zh-cn_image_0000002801285505.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F6EB0B72614A8A9591F01605E62E98AAB1117962BD1EE71D0347B4193D31140 "点击放大")

* 不支持@Entry入口文件内枚举的修改。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/yVY2-mTfRGWTYBZj8YrQQQ/zh-cn_image_0000002801405429.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=B88A773F26E76F2E76BC6CFD4F9E44BAD1A6994840C8ED8CD304AF876658DA7C "点击放大")


* 不支持import未加载的模块的新增、修改。 若一个代码文件在热重载启动时未被当前文件导入，则不支持在热重载过程中新增对该代码文件的导入。如下图所示，TestC.ets在热重载启动时未在Index.ets中导入，则在热重载过程中不支持在Index.ets中新增导入TestC.ets的语句。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/6ke_6yUaQ4OgojXhXAvjNg/zh-cn_image_0000002772165638.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=66E89A0E2144CE3E0DC47856461DB17D981629BAAE6E107BA579A973D7348B44 "点击放大")

  如果热重载启动之前import语句处于置灰状态，此文件在编译过程中将不会被编译，属于未加载的模块。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/ymyR1ZiIQO6thbZEEICT_Q/zh-cn_image_0000002772005664.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=32CDDE7869D2656E46B307FAE3F40940694923F155B99C3355E656C2C3599A4B "点击放大")
* 不支持顶层闭包变量的修改（但支持顶层闭包的新增、删除）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/v8V5NOOuR3aRDc-lT8ByZw/zh-cn_image_0000002801285515.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=583E8F591D51D63237FDCB002E32C50B433565C3580309C558A26E3269F8A4D9 "点击放大")

* 支持class类继承，但class继承类和被继承类都不可以放在@Entry入口文件中，建议将class写在非@Entry入口文件中。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/JRsQKF1zQwWWDxQa5-Ag-Q/zh-cn_image_0000002801405463.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CF8AB777E2B66AC24DBF9DF47F701AAE90853E38E1D4B4958596D295E33C159 "点击放大")

* 不支持@Entry入口文件内大部分装饰器的修改。 当前Hot Reload不支持大部分装饰器的修改。@Entry入口文件内支持@Styles装饰器的新增和修改，支持@Builder装饰器的修改，但不支持新增，不支持@State装饰器的新增和修改。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/IRFxJhtdQ4yJ9kFb2WLf3g/zh-cn_image_0000002772165676.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=03EE2F461F345AB622779B1198EC612A33711D3D0C8964074CBF905C1C9119FD "点击放大")
* 不支持在@Entry文件内新增、修改其他struct自定义组件。建议以import方式引入。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/2pIetYYnR02c21mnF8jZLA/zh-cn_image_0000002772005706.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ACF2C2CA078568359800A63E9566C442DA168AB0BA28F6FA06C9908D65D90E5 "点击放大")

* 不支持在@Entry文件内新增、修改与@State变量重名的class或函数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/PI0Dvef_QGOrnpofVX45qg/zh-cn_image_0000002801285559.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=59BFFA1EDA36D95A54E315BEB5E26B14A0E648D94A6DF46909338B73D182E389 "点击放大")

* 不支持修改非ets/ts代码文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Ca5mcueZRWa5vXewTDuJjQ/zh-cn_image_0000002801405487.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=92564B6FE31AC86A264A34AACAA663D2D532DA039C4018A4C00355074FB85B7D "点击放大")


* 不支持修改worker线程文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/3wa70e86TSquRYt7NL8g2Q/zh-cn_image_0000002772165700.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=9696358C59DA05351E7FDE9D0765DB92D49E2C7C71104780EFDC0E8BAF6FC4AF "点击放大")

