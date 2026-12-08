# attach启动调试

开发者也可以通过将调试程序attach到已运行的应用进行调试。

Attach Debugger和Debug的区别在于，Attach Debugger to Process可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而Debug是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被attach的应用代码和本地代码一致，且已提前构建生成必要的sourceMap文件。

## 使用约束

attach不支持的场景：

* 本地无源码。
* bundleName不匹配，将出现提示"The selected process does not match the bundlename of the current project!"，但不阻塞调试过程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/z53Sl-x_SA-HRQbwTL5AsA/zh-cn_image_0000002821823431.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=82B69D16EBB754BF588E7D22AF867115C2A60B187CABBC48249F3934B4B0AE03)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击**Attach Debugger to Process** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/VgvT6tJqQk6ulJC8E9nTbQ/zh-cn_image_0000002793023490.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=A612705F5D807476AEEC00B543C9D4C6E0C3C8264E08F3B5E1A58FF392E375B1)启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/e6eiE9Z0TGO9nMWgymuONg/zh-cn_image_0000002792863520.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BD917CC60D55E9E4D050C4C8293F090CE614131C0701F77416FE76D31519E65)

2. 选择要调试的应用进程，若应用bundleName与当前工程不一致，则需勾选Show all processes。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/gpog4a02TLOgZxxlpLP-xQ/zh-cn_image_0000002821823437.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=93726488F85952851B731DEF1256A3E35904FF5336AF52C9842FC3827179DBEB)
   > 说明
   >
   > 正常情况下，attach调试仅支持debug签名的应用，从DevEco Studio 6.0.2 Beta1版本开始，PC/2in1上的应用，如果使用了release签名并且配置了ohos.permission.kernel.ALLOW_DEBUG权限，也支持被attach调试。

3. 选择需要使用的调试配置，或者使用默认配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/OtyIHTU0QoCh2hp9fO99dQ/zh-cn_image_0000002821743419.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=53AC00E8FC15D2936E119611DFEA65D88EE47B72BB585575817D2B9965A37CDB)

4. 选择需要调试的Debug type，若选择已创建的Run/Debug configuration进行attach调试，此时Debug type不可改变，只可在Run/Debug configuration界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/pvQKVhUQTrysMt_0IBssGA/zh-cn_image_0000002793023476.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7542BAE2FDBE5926434EE1F35DBF7C3EE631B1E0078EA494B4842901170332F)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/JfFXnLGxQheUCVYZrC1NiQ/zh-cn_image_0000002821743421.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=2070778C4C2D88FF55FE522E884D0E56F2FABCA6CF79EE840348D64A2024AB6F)

5. 点击**OK**开始attach调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/6OsTutX5TBGuDZF2uBAyng/zh-cn_image_0000002821823429.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=662E440ECAC7CEDC6192755FD9A6731CA30EC87F8EDC196352CAEBDDF79F7A95)

