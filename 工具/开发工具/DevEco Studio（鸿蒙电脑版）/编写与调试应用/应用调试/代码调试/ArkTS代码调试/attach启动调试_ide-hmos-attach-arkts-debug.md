# attach启动调试

开发者也可以通过将调试程序附加到已运行的应用进行调试。

附加调试和调试的区别在于，附加调试可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而调试是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被附加调试的应用代码和本地代码一致，且已提前进行构建生成必要的sourceMap文件。

## 约束与限制

附加调试不支持的场景：

* 本地无源码。
* 应用包名不匹配，将出现提示"**所选进程与当前项目的包名不匹配！** "，但不阻塞调试过程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/CbQkScDwSxKzgwJnjNh7lQ/zh-cn_image_0000002810326960.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=521E773C2DE9E8E26DA3A32372478B5E6BB37771EBFC8E4B98D5E38E1C238529)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击附加调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/-QD1vQvQRbKJJk8x1_cEKA/zh-cn_image_0000002838366895.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DCCA4F0568A347F07E7F29E75E340EE71F32540CE461BFCDF0198073E579AAD)

2. 选择要调试的应用进程，若应用包名与当前工程不一致，则需勾选**显示所有进程** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/QJgif3a-RfmZ2ZfVYh78mQ/zh-cn_image_0000002810326966.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4F65B5A2E499FA1493671C0A17A244638817788387152800982361DF40A49CA)
3. 选择需要使用的调试配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/LitoPrfUSVqWFW_m1TSGWA/zh-cn_image_0000002838446909.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E16B6A0BAC329EFD1FE5E2241B34FF498C76EF247B9F56339037B62CDE3FF96B)

4. 选择好调试配置进行附加调试后，**调试类型** 不可改变，只可在**运行/调试配置** 界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/hEY0xuYPSDSk2r6A1c_xDQ/zh-cn_image_0000002810166976.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAA40279448AD32EF86D66C76FBE2AE09E8F22D4A83777AC00E198B3F3E317BB)
5. 点击**确定** 开始附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/_eJdXBmiSLGqiO210JKYcQ/zh-cn_image_0000002838366901.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=2243EE7105BF7F1FF6C176B5E1631962E7749BE03BE89EEF160F787104E0A6EC)

