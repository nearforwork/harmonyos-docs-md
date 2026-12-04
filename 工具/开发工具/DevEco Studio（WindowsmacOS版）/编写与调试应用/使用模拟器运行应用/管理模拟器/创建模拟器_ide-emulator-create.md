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

1. 选择预置模拟器：在设备选择框中，选择预置的模拟器。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/y5e4mX5XTEKQSbfNvWfM7g/zh-cn_image_0000002821822081.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDC2DDCABEF3F4C1EB8BBCF7621C7B63BECEE3772731110A895FC09F07FC2335)

2. 下载镜像：首次使用时需要下载模拟器镜像，可通过以下任一方式完成。
   * 方式一：点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Tf26o0TGR163KWGULwrWpQ/zh-cn_image_0000002792862202.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C436FF095048B60F855C1073BA02DE69BB9AFB429A641A80F71C46A14B26A51)，根据界面提示下载镜像。
   * 方式二：点击菜单栏**Tools > Device Manager** >![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/Z5WjG_WhQgmm9nDmMboS-A/zh-cn_image_0000002821742089.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BD13624D903D897E4D54FD9FCE2019CAB1CB5C0C682CBF8BA077DA8E4363366)下载镜像。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/vMSgUZm9R6-RD2NncH-29g/zh-cn_image_0000002821742125.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=7447C2AC062F2D67B71AB6CB84B204190740E5DEA00A6A8072E343F8B87C3E78 "点击放大")
3. 运行使用：镜像下载完成后，点击运行按钮，即可一键完成启动模拟器、编译构建、推包运行操作。

## 创建新的模拟器

> 说明
>
> 创建模拟器时，如果无法选择模拟器支持的设备类型，请排查当前电脑环境或华为账号是否在模拟器支持的国家/地区内，或DevEco Studio是否升级到对应版本，模拟器支持的国家/地区、设备类型的起始版本号请参考[设备支持类型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-devicetype)。

1. 点击菜单栏的**Tools > Device Manager** ，点击右下角的**Edit** 设置模拟器实例的存储路径**Local Emulator Location**，Mac默认存储在~/.Huawei/Emulator/deployed下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Emulator\deployed下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/xRTL4WlLRXanHJCzMUCy2g/zh-cn_image_0000002792862124.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=53ACF7AB53F2AD4F14C1E138785FA0217944676592F5332C857B7F8FC6BBD1CE "点击放大")

2. 在**Local Emulator** 页签中，单击右下角的**New Emulator**按钮，创建一个模拟器。

   在模拟器配置界面，可以选择一个默认的设备模板，首次使用时需点击设备右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/KIWxSb2nQza4ebL-S_6neg/zh-cn_image_0000002821742061.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2A21ECB998E492F408CE99927A6E46E4A14E2C349E935013E5DA40655602A02)下载模拟器镜像，您也可以在该界面更新或删除不同设备的模拟器镜像。

   单击**Edit**可以设置镜像文件的存储路径。macOS默认存储在~/Library/Huawei/Sdk下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Sdk下。
   > 说明
   >
   > 如果配置界面显示异常，例如设备列表为空等，可先关闭DevEco Studio，并进入~/Library/Huawei（Windows路径为C:\Users\xxx\AppData\Local\Huawei）目录，删除DevEcoStudiox.x文件夹（如DevEcoStudio6.0，具体文件夹名称和安装的DevEco Studio版本相关）以清理缓存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/MkA5mmmzTiyUbA6J3f_Ofw/zh-cn_image_0000002793022168.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9DC364C3690F991FB620465A74BBE260A4C834C07CD91BA0D21436BA2A47614)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/CKLIyz9QSdGYm1cbizXPLA/zh-cn_image_0000002821742101.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=17206C54A6006331B019E8546D9EA5BF23AC0D15E6ECE295A7050CC49C81EBA9)

4. 启动模拟器，有两种方式。

   * 从DevEco Studio 6.1.0 Beta2版本开始，创建后的模拟器会展示在设备列表中（最多10个），选择模拟器后，点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/WNPahk0BS8CfVDgUr4FjlQ/zh-cn_image_0000002792862214.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=188FDEFEA54C48F4567EB3F182865C3D6405546CC493CE6E284AB12F6C0E10CA)，即可一键完成启动模拟器、编译构建、推包运行操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/7Uq50beNQqSfxOGbfqJqgg/zh-cn_image_0000002821822069.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=09839DBDA06C1511021C60DB65D7A6CA028E5C99CC37ABD45BA9AA999C4EC095)
   * 在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/rB85xWjCTmeId9fhVAAlog/zh-cn_image_0000002792862092.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DC32B2AA82C99956EFC3C082C0659DE48856EEA8769875EDEF011B108030E11)启动模拟器。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/yIh6wDDZS-ixjeuaeXMaLA/zh-cn_image_0000002793022156.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=0755DDEF824CCFD578DF1C42D51B108B9CF38979C24771475629D370DAF8CD56 "点击放大")

5. 单击DevEco Studio的**Run > Run '模块名称'** 或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/k2uROlqBQ-mg-phSorfbQw/zh-cn_image_0000002821742015.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=4436B6FE32D594E0638D563E3C82D79DBF69A8DF567E01FC32CF40360BBA92EB)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/UvhNn_uqT_-lwIEK2-koTQ/zh-cn_image_0000002793022096.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BCBADB4BF2B719997EAD91157C5C597F817B48006C8E3BCAE58464F9CFD39C0)

6. DevEco Studio会启动应用/元服务的编译构建与推包，完成后应用/元服务即可运行在模拟器上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Ek1PP_cIRXC66esTOAKCfQ/zh-cn_image_0000002793022060.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D088A4D361DE11C907D42D689D06A1B030393BA1C15E748AF3CA28E45D024C7)

