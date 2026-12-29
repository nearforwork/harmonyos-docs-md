# 创建模拟器

有网络环境可参考以下步骤创建模拟器，如果是无网络环境，请查看[离线部署模拟器](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-no-network)。
> 说明
>
> 在macOS中，您可能在活动监视器中发现模拟器进程占用的内存超过设置的内存。实际上，活动监视器中的**Memory** 并不代表模拟器进程实际使用的物理内存，更多详情请参考[本地模拟器启动与运行问题排查常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/app-running-faq-0003)。

## 使用预置的模拟器

从DevEco Studio 6.1.0 Beta2版本开始，如果本地没有模拟器，DevEco Studio会预置模拟器，开发者无需创建即可快速使用。
> 说明
>
> 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

1. 选择预置模拟器：在设备选择框中，选择预置的模拟器。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/hel2LzWRRjuLMY_e6XemNQ/zh-cn_image_0000002821822081.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E639329CE4E216C22E900CB0941AB6E8E3B6CF65C31E2A5ABF9906E41F8813C)

2. 下载镜像：首次使用时需要下载模拟器镜像，可通过以下任一方式完成。
   * 方式一：点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/zVSlEx8GQHmxPA7vlr1qMg/zh-cn_image_0000002792862202.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=129DDE03B3EA74B7A8687AA80B4EF06928F7598F0A2A925683A59E72BB32BCB7)，根据界面提示下载镜像。
   * 方式二：点击菜单栏**Tools > Device Manager** >![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/QGtJPoqtQdK5DrhFvASBJA/zh-cn_image_0000002821742089.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=80DC71AEB9DB72B910E8FCE48F77793315661B414403AD2457FF3DC09847A171)下载镜像。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/7DcY73R2S8eUCLdqnTR0Tw/zh-cn_image_0000002821742125.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AAFD9317FAB70E7843C5FC7416B34968E312E3615ECA0BD3083F18ACF90FC5E "单击放大")
3. 运行使用：镜像下载完成后，点击运行按钮，即可一键完成启动模拟器、编译构建、推包运行操作。

## 创建新的模拟器

> 说明
>
> 创建模拟器时，如果无法选择模拟器支持的设备类型，请排查当前电脑环境或华为账号是否在模拟器支持的国家/地区内，或DevEco Studio是否升级到对应版本，模拟器支持的国家/地区、设备类型的起始版本号请参考[设备支持类型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-devicetype)。

1. 点击菜单栏的**Tools > Device Manager** ，点击右下角的**Edit** 设置模拟器实例的存储路径**Local Emulator Location**，Mac默认存储在~/.Huawei/Emulator/deployed下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Emulator\deployed下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/R_JgtaK_RXWW5q9OyWF6Dg/zh-cn_image_0000002792862124.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE1C282BDC18D308BC33AEB6AB36B1A68A74BBB71EB51CD13160B42FE0A02EEE "单击放大")

2. 在**Local Emulator** 页签中，单击右下角的**New Emulator**按钮，创建一个模拟器。

   在模拟器配置界面，可以选择一个默认的设备模板，首次使用时需点击设备右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/eVqPx1h8QTm6usvD4Bh-KQ/zh-cn_image_0000002821742061.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=B448008AD8F4050A3B585B174CF73725F94E5918B5C210661922847DB235F474)下载模拟器镜像，您也可以在该界面更新或删除不同设备的模拟器镜像。

   单击**Edit**可以设置镜像文件的存储路径。macOS默认存储在~/Library/Huawei/Sdk下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Sdk下。
   > 说明
   >
   > 如果配置界面显示异常，例如设备列表为空等，可先关闭DevEco Studio，并进入~/Library/Huawei（Windows路径为C:\Users\xxx\AppData\Local\Huawei）目录，删除DevEcoStudiox.x文件夹（如DevEcoStudio6.0，具体文件夹名称和安装的DevEco Studio版本相关）以清理缓存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/iFiNqQvnQqeT-eSiw52irg/zh-cn_image_0000002793022168.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8B064D94A4EF734D3C94220DB664699299138445726AA7D9806971D4AEB3412)

3. 单击**Next**，设置设备相关的参数。

   * **Name**：设置模拟器的名称。
   * **Screen Profile** ：从DevEco Studio 6.0.0 Beta1版本开始，部分设备支持选择预置的机型配置或自定义屏幕配置，具体支持的设备请参考[自定义屏幕配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-customize-screen-configuration)。可点击下拉框选择预置的机型配置，也可点击**Customize** 自定义配置，在自定义配置的情况下可以对屏幕尺寸、分辨率和DPI进行修改，取值范围参考界面提示。

     如果是Car设备，还支持新增或删除屏幕，关于多屏能力的介绍请参考[Car设备多屏能力](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-more-features#section5710121118389)。
     * **Screen size：**屏幕的对角线长度，单位为inch。
     * **Resolution**：分辨率，包括宽度和高度，单位为px。
     * **DPI**：像素密度，DPI 越高，UI组件占用的像素点越多，从而提供更精细的显示效果。
   * **Boot options** ：模拟器启动方式。从DevEco Studio 6.1.0 Beta1版本开始支持。
     * **Cold boot**：冷启动，以开机启动的方式重新启动。
     * **Quick boot**：热启动，启动时加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。
   * **Memory**：设置模拟器的内存。
   * **Storage**：设置模拟器的存储空间。

   确认所有参数后，点击**Finish**创建模拟器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/H91i1vbqSba0cdyQ541I7Q/zh-cn_image_0000002821742101.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=673B99C6A68A8D83C5EA9116AB5D195BCDBB4A11841611917D5D17E8C18AE2E3)

4. 启动模拟器，有两种方式。

   * 从DevEco Studio 6.1.0 Beta2版本开始，创建后的模拟器会展示在设备列表中（最多10个），选择模拟器后，点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/_aOpKYH1T9yjcZ8Y06vasw/zh-cn_image_0000002792862214.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=77CCD8831F2886A41BEEB1E44617F3E57D404BF3DA2B9C1941977BA5528ED324)，即可一键完成启动模拟器、编译构建、推包运行操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/W-Pub46oTJyUosN1hgaZiw/zh-cn_image_0000002821822069.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=013288A2E782297D6AD702D9C8F1095CE6AC113EF874EACF532724E4A442254F)
   * 在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/XO-zwJP4QAqkISuYb-g-5A/zh-cn_image_0000002792862092.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF58BC34849D9DDA72B46B1412C9477E4C0A6C1ABCDD99C2DFBB2DA442001280)启动模拟器。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/qgwUIXO8RKmc_P4IfJqMUg/zh-cn_image_0000002793022156.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C7236AE999B7C4C11BD5B9AECF7AB0ADBB31EFAEDB6746DB095DDEBCEADBC1D "单击放大")

5. 单击DevEco Studio的**Run > Run '模块名称'** 或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ZBK58FdATzGVCGVeLbJooA/zh-cn_image_0000002821742015.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=D537674EC0AA2BD6AAC8CE55A3901F80D467936189AF34D54EB3BE70FE2ECE94)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/RqDiATDBSSWxm7W9-FuxGg/zh-cn_image_0000002793022096.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E23676014C044004D4321B1890429BCCAD94263CB5D00D380AFBF3C9B5368AF)

6. DevEco Studio会启动应用/元服务的编译构建与推包，完成后应用/元服务即可运行在模拟器上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/LpyKKSI_SNyuENBm3C_GVg/zh-cn_image_0000002793022060.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3F48D5EECEA13B1AFB6970C378C37856DAA4DC9231692E94861D97047F2E807)

