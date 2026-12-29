# attach启动调试

开发者也可以通过将调试程序attach到已运行的应用进行调试。

Attach Debugger和Debug的区别在于，Attach Debugger to Process可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而Debug是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被attach的应用代码和本地代码一致，且已提前构建生成必要的sourceMap文件。

## 使用约束

attach不支持的场景：

* 本地无源码。
* bundleName不匹配，将出现提示"The selected process does not match the bundlename of the current project!"，但不阻塞调试过程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/m-OXVVzQTP-X9LLQcsPCYg/zh-cn_image_0000002821823431.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC99A1F87125BD1DF155DBB989D8D900E2EBB9C3C862652B5E34A828C899DCCF)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击**Attach Debugger to Process** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/gufYOL7sQv6bY_t-XRsJEg/zh-cn_image_0000002793023490.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A294456246DDEFC0D36AFC76207ED9A14655C393B979815281757808F4FB40D)启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/cVLiFNTpTkav_-tBcD9wmA/zh-cn_image_0000002792863520.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=14D863C095252637EF5FFA9A465C549B63B715D3BE9587395A42C4FB05456B2C)

2. 选择要调试的应用进程，若应用bundleName与当前工程不一致，则需勾选Show all processes。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/Q3nr8yD0R2yJweaVi6mjUA/zh-cn_image_0000002821823437.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5639B555F57C3C0761B08D44EB50D41005E9A54AEC02288E4953C0FF0F5CF6A)
   > 说明
   >
   > 正常情况下，attach调试仅支持debug签名的应用，从DevEco Studio 6.0.2 Beta1版本开始，PC/2in1上的应用，如果使用了release签名并且配置了ohos.permission.kernel.ALLOW_DEBUG权限，也支持被attach调试。

3. 选择需要使用的调试配置，或者使用默认配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/gb_onF2kSX6UbEwO5RzYtg/zh-cn_image_0000002821743419.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A91CC9B80C6549A410E834B96EE93798DF64B4ACD1CA4CDED622C58A5BB0B8C2)

4. 选择需要调试的Debug type，若选择已创建的Run/Debug configuration进行attach调试，此时Debug type不可改变，只可在Run/Debug configuration界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/DECdQsWcR_K3qTaI_l7V_Q/zh-cn_image_0000002793023476.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=07A5852FB8FE1E2C960B8220AA35F7CB575719D2B8E6AB5F6972D2EAE80C3E06)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/QTByeeNKT-yepgiPSzj1dA/zh-cn_image_0000002821743421.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=907050F5E94CA0391083A32EA3A206469C86C1841B3D437C1F267C01B0BE3DF8)

5. 点击**OK**开始attach调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/AE_Cy550RrSq_Duh29nHFA/zh-cn_image_0000002821823429.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9736D79E683DB6ADEB548516F3ACFB5777A05EA4E5B487492A0C96BF0DC287CA)

