# 跨语言调试

DevEco Studio支持C++和ArkTS的跨语言调试，可以同时调试这两种语言。整体操作体验与单一语言调试一致，无需额外在对应语言添加断点，提升了使用两种语言混合开发的调试效率。

1. 将DevEco Studio与设备进行连接。如果使用真机设备，请先对应用/元服务进行签名，具体请参考[为应用/元服务进行签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)。
2. 在菜单栏单击**Run > Edit Configurations** ，选择**Application** 下的模块名（如entry），然后在右侧窗口中选择**Debugger** ，将**Debug type**设置为"Dual(ArkTS/JS + Native)"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/uu-qpeMOSWuUuysDotsp4Q/zh-cn_image_0000002821823677.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=37FD790AF4356CC8E6E4C6BE9FB0E57F21859DEE42B0F9A0CE73DB849B69D538)

3. 代码调试执行到ArkTS调用C++方法处，点击Step Into可以进入到对应的C++方法的第一行代码处。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/kRrPdgUyS-iF8gGXEuE_zQ/zh-cn_image_0000002793023728.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=B59256E05780DB09D1B065D0D7BB8DC18891857B12DCEA43BC09D2805865731E)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/iTcWZS0kTambdtIUKL-gcA/zh-cn_image_0000002793023724.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B23AE43540D42E3AB04C04A0C66418305C6B8A3EEC5C78509486CFC01F1F7A9)

4. 进入到C++代码后，可以从左下角Frames区域查看C++的调用栈，如需查看对应的ArkTS调用栈，在Frames区域中单击鼠标右键，勾选**Show ArkTS Stack Frame。**点击调用栈可以跳转到对应的代码行。

   > 说明
   >
   > 从DevEco Studio 6.0.0 Beta3版本开始，支持查看ArkTS变量，其他变量相关的操作暂不支持。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/QdZ1iBmzRvilpVDjejQt6w/zh-cn_image_0000002792863766.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CCDC10270CB099B0274D85C3B5D4A8C34ED0D6EB5FAADBF6C171AF3039872FA)

5. ArkTS调用C++方法之后的代码存在断点时，点击Resume可以回到下一个ArkTS断点处，继续进行ArkTS代码调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/jqYb5jB9TwudPfgeHR9YXw/zh-cn_image_0000002821823675.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=098BE4ED6D5D30F1173E1E54D6B16EBF5687B7B4478D1E27165434B2B08E9C56)

