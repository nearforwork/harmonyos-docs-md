# attach启动调试

开发者也可以通过将调试程序附加到已运行的应用进行调试。

附加调试和调试的区别在于，附加调试可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而调试是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被附加调试的应用代码和本地代码一致，且已提前进行构建生成必要的sourceMap文件。

## 使用约束

附加调试不支持的场景：

* 本地无源码。
* 应用包名不匹配，将出现提示"**所选进程与当前项目的包名不匹配！** "，但不阻塞调试过程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/wr5fFwu9SKSI2uO442RCow/zh-cn_image_0000002798751006.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E77CCB4324A4668D18CDEDABEF737BA14558140DF2B0A66A6EB8AB12CE7758D)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击附加调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/ZvOGVxIiRdSyx09lcam27A/zh-cn_image_0000002827190935.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=25FB6FC73AE61EDB63DEABFF867BE96D30909BAB902262FC5F669D10280B5BF8)

2. 选择要调试的应用进程，若应用包名与当前工程不一致，则需勾选**显示所有进程** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/LMobOsRZRtGmlO0VJHT5Eg/zh-cn_image_0000002827190937.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A005C7D524ECE7F656B88E6C3CF2E7DD0B953EC0EAFDB54F30FA5F2B0AC86EE)
3. 选择需要使用的调试配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/neG9QgahSWuelY8-H7CurA/zh-cn_image_0000002798591088.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=50E35A9A626C053957380E273C3C54D3F973D331C318C8C50724E5ED45A4C8EE)

4. 选择好调试配置进行附加调试后，**调试类型** 不可改变，只可在**运行/调试配置** 界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/7zE_oa7STcOpwawtmwaaTA/zh-cn_image_0000002798751010.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3C456E7B3AD380B1543A9BF1CA66FF4C4B1077B9DCD670FFA84ABD9AAC655D8)
5. 点击**确定** 开始附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/YXqz6KPJTgqFMfXeevHlfg/zh-cn_image_0000002798751008.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE642709D6ED3FE7B7758F8FBC155AB956BA268FFFE22C92C45DBF3D873E90DD)

