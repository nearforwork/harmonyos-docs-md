# attach启动调试

开发者也可以通过将调试程序附加到已运行的应用进行调试。

附加调试和调试的区别在于，附加调试可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而调试是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被附加调试的应用代码和本地代码一致，且已提前进行构建生成必要的sourceMap文件。

## 使用约束

附加调试不支持的场景：

* 本地无源码。
* 应用包名不匹配，将出现提示"**所选进程与当前项目的包名不匹配！** "，但不阻塞调试过程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/NtfapgrbQZW62LTYPRGT_Q/zh-cn_image_0000002798751006.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=694A0C52760D880824592B4C0725832CAE81899D572DD90D97435CA9F52A5C9F)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击附加调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/pXWqnWxQSwK9kvxkIh3xFw/zh-cn_image_0000002827190935.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=A39A604E1BDCD3473E21B49F381EF742E4482F158FC956041F7DF8283FAB55A7)

2. 选择要调试的应用进程，若应用包名与当前工程不一致，则需勾选**显示所有进程** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/N0vDvNY_R1eyJTyeEJbW6A/zh-cn_image_0000002827190937.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=239D16DAD3E15847DB190FD1634E57703FF619A9CA61C2CCA570426BA2DEF265)
3. 选择需要使用的调试配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/EoaTH6-XRHq-LxUz7Ew84Q/zh-cn_image_0000002798591088.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=654FE616C214A47A4879CCC01602BD5C1D69946AF78362A6EEA869F1F6F72D70)

4. 选择好调试配置进行附加调试后，**调试类型** 不可改变，只可在**运行/调试配置** 界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/oKWqjtGbQcCT-JaTwaI-3A/zh-cn_image_0000002798751010.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=24DAAC9E0CED5327CD3B4AFF1AC30B414A7C32D5A1A66F0D24CF0F5621318E49)
5. 点击**确定** 开始附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/aGSlSEBlQDq6xakJKdBTJg/zh-cn_image_0000002798751008.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=E155CEFF5C6E9661CAC2A19F705FA8C050BDFB7BD5637AF4515E2AC10D1CF932)

