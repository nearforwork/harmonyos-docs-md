# 跨语言调试

DevEco Studio支持C++和ArkTS的跨语言调试，可以同时调试这两种语言。整体操作体验与单一语言调试一致，无需额外在对应语言添加断点，提升了使用两种语言混合开发的调试效率。

1. 将DevEco Studio与设备进行连接。如果使用真机设备，请先对应用/元服务进行签名，具体请参考[为应用/元服务进行签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)。
2. 在菜单栏单击**Run > Edit Configurations** ，选择**Application** 下的模块名（如entry），然后在右侧窗口中选择**Debugger** ，将**Debug type**设置为"Dual(ArkTS/JS + Native)"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/VDGcXqOaTp-5V8MWSyeQdQ/zh-cn_image_0000002821823677.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F0DFCA58A785DE522B82AE3F6F3EB01B0C964634840DBCAC28DA783A94023D6)

3. 代码调试执行到ArkTS调用C++方法处，点击Step Into可以进入到对应的C++方法的第一行代码处。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/oxB-P6IATGu7Rii0m0j1SA/zh-cn_image_0000002793023728.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=75F7BE8C70B76914A22CC8508C421B291F82D9A623F25DD33B0C8B95B8BCA283)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/sdNi-H_7TNiwnH_enb1x9w/zh-cn_image_0000002793023724.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6CB51B983D4079702DF4406B53815A748F29799507AD6D4ECC4A736E7D4F334)

4. 进入到C++代码后，可以从左下角Frames区域查看C++的调用栈，如需查看对应的ArkTS调用栈，在Frames区域中单击鼠标右键，勾选**Show ArkTS Stack Frame。**点击调用栈可以跳转到对应的代码行。

   > 说明
   >
   > 从DevEco Studio 6.0.0 Beta3版本开始，支持查看ArkTS变量，其他变量相关的操作暂不支持。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/kaJg77nvRDeUnKrddotREw/zh-cn_image_0000002792863766.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D3F075BC73CD5A1C45D41C9E3A76BFE735A8DFF2F21F17CB5A553E60794F94F)

5. ArkTS调用C++方法之后的代码存在断点时，点击Resume可以回到下一个ArkTS断点处，继续进行ArkTS代码调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/IizMNCk3Sv65H4sS5L40RA/zh-cn_image_0000002821823675.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D6A1075E9ADFCEB0620E8148BAA80671F059C62523AE28BDDB39DDDA0ABD5A0)

