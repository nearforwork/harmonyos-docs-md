# attach启动调试

开发者也可以通过将调试程序附加到已运行的应用进行调试。

附加调试和调试的区别在于，附加调试可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而调试是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被附加调试的应用代码和本地代码一致，且已提前进行构建生成必要的sourceMap文件。

## 使用约束

附加调试不支持的场景：

* 本地无源码。
* 应用包名不匹配，将出现提示"**所选进程与当前项目的包名不匹配！** "，但不阻塞调试过程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/2Zd2hiZLTCSa8PVVhB5zMQ/zh-cn_image_0000002798751006.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1D44A5D9D68FDE40B4027E7898369744F58B223D820B9F35B6E6B142312FAE8)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击附加调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/Ocdxecy2SX2eCLnDaKvfyA/zh-cn_image_0000002827190935.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=838078303DEDBA09C4EB0441C29A0B9D489A152B647A7935D2485DE76EF7B035)

2. 选择要调试的应用进程，若应用包名与当前工程不一致，则需勾选**显示所有进程** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/4v2Z5fw4TWmXVOobns0fCQ/zh-cn_image_0000002827190937.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAC1EA97FE9DD835DF53E9229CDF6527DC3A8F46F0ADF7A713597D4077A34B4A)
3. 选择需要使用的调试配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/dWyC2LzuQOqPU50Pq7044w/zh-cn_image_0000002798591088.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=7083403377DE39F854A65023A68FE88A9A486A46140D5EB80110DBD61F5B43B7)

4. 选择好调试配置进行附加调试后，**调试类型** 不可改变，只可在**运行/调试配置** 界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/MiW_Kh-fQEqpne-dJZxz4Q/zh-cn_image_0000002798751010.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=192974BA3819016B9ED14E50378004182120D93A3426D3247F6A9EFBF78189F0)
5. 点击**确定** 开始附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/pGm19rwnSi-7hO9dqv9IHw/zh-cn_image_0000002798751008.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADDF3150BD0A5BFE79A44DAE16B4C23BA2412F81906EDF0AEBCE1ED6392C36BC)

