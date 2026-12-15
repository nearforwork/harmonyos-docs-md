# attach启动调试

开发者也可以通过将调试程序attach到已运行的应用进行调试。

Attach Debugger和Debug的区别在于，Attach Debugger to Process可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而Debug是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被attach的应用代码和本地代码一致，且已提前构建生成必要的sourceMap文件。

## 使用约束

attach不支持的场景：

* 本地无源码。
* bundleName不匹配，将出现提示"The selected process does not match the bundlename of the current project!"，但不阻塞调试过程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/_9EpaPBpT26GucjyUmulog/zh-cn_image_0000002821823431.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=471622A14CE839B8040807AA6E5978EFEB2B6E5463CA6CB8333EDE94D945D088)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击**Attach Debugger to Process** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/U0bcJ1udTm-cRwCjInir-g/zh-cn_image_0000002793023490.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D836B7746CAF3D00CBB91053734CD5B7063CFD062C9083AC5B7499E92EEADEB)启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/2UvHJcG3RTq4NZdhRm0P8A/zh-cn_image_0000002792863520.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBA4D96FFB5D2697F6787B06F5590323F15AA79B7745A0D873F2409D3EA3A196)

2. 选择要调试的应用进程，若应用bundleName与当前工程不一致，则需勾选Show all processes。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/gqVhq-BCRQWLBioVRtA7EA/zh-cn_image_0000002821823437.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=93CD2CF9C840B449E75CE5515C742B9667C543112A9D4CA9C9CAC1689C47A4D2)
   > 说明
   >
   > 正常情况下，attach调试仅支持debug签名的应用，从DevEco Studio 6.0.2 Beta1版本开始，PC/2in1上的应用，如果使用了release签名并且配置了ohos.permission.kernel.ALLOW_DEBUG权限，也支持被attach调试。

3. 选择需要使用的调试配置，或者使用默认配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/s9HXxPGsQHOHJNHwqsaYNQ/zh-cn_image_0000002821743419.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=B132C840F9E610D64AF2295742CC79C4DAC1F1D86EE60893CAF119E96D682706)

4. 选择需要调试的Debug type，若选择已创建的Run/Debug configuration进行attach调试，此时Debug type不可改变，只可在Run/Debug configuration界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/W9TW4jqnTbmnSyNS_hmaig/zh-cn_image_0000002793023476.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D7760D8E655AD51A7ABF049C05557F310EA1F0C3BCE0A743801B584D3DDCA44)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/d-P6VPOkQn62Y2GqSeBgwQ/zh-cn_image_0000002821743421.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=E29E118A4CD82647084B2B3B0B1C64AE22CBEECF8E387FC47008DC772167901E)

5. 点击**OK**开始attach调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/B7mLzxfCS0aABytG81mohA/zh-cn_image_0000002821823429.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9A9B6BF5BDC1C31A2A5F3868A2C1700B2AC3825A864EE95ED7AF95EC8E8E78C)

