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

1. 选择预置模拟器：在设备选择框中，选择预置的模拟器。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/sd7JJkVESf2cs16dbH65Wg/zh-cn_image_0000002821822081.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CDF29370D91ACD5E48DA51B9EA4065EC1A6A9E7A2ADBD538C6B551B5E4A70B9)

2. 下载镜像：首次使用时需要下载模拟器镜像，可通过以下任一方式完成。
   * 方式一：点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/6i3khHZjTTKhN_yUtY50Eg/zh-cn_image_0000002792862202.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB2771262A252F466BD98496CE842483D6D77B2CC42EDADB097F7DAC6923B787)，根据界面提示下载镜像。
   * 方式二：点击菜单栏**Tools > Device Manager** >![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/wsO9LrGlTEqf-FCJqZSBhw/zh-cn_image_0000002821742089.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E7024F54B7C6CE74D0BFB3FAAB015C372C0EDBD4EFB2F2462865BEDFB0F49A9)下载镜像。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/q3mqzVhNQ16zJj8QAaKEcQ/zh-cn_image_0000002821742125.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=48F988A485CA87390AFD61C68EAE93DA97E1C802E88FF201FE0BEDEC14ECA0B2 "单击放大")
3. 运行使用：镜像下载完成后，点击运行按钮，即可一键完成启动模拟器、编译构建、推包运行操作。

## 创建新的模拟器

> 说明
>
> 创建模拟器时，如果无法选择模拟器支持的设备类型，请排查当前电脑环境或华为账号是否在模拟器支持的国家/地区内，或DevEco Studio是否升级到对应版本，模拟器支持的国家/地区、设备类型的起始版本号请参考[设备支持类型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-devicetype)。

1. 点击菜单栏的**Tools > Device Manager** ，点击右下角的**Edit** 设置模拟器实例的存储路径**Local Emulator Location**，Mac默认存储在~/.Huawei/Emulator/deployed下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Emulator\deployed下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/aYlV2MGiRyK-7ZwWQ_BnAA/zh-cn_image_0000002792862124.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBCFB162341630B4531F336AC8EF1C48AF96A3E28A5A3FD9FB3387FD98B273FB "单击放大")

2. 在**Local Emulator** 页签中，单击右下角的**New Emulator**按钮，创建一个模拟器。

   在模拟器配置界面，可以选择一个默认的设备模板，首次使用时需点击设备右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/RLPJ2cfVTpygAmZQ7gLcaQ/zh-cn_image_0000002821742061.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=79011424E839EA36B2A021CDF417D0B3EE880AAEAF794835D7470115A0468FFC)下载模拟器镜像，您也可以在该界面更新或删除不同设备的模拟器镜像。

   单击**Edit**可以设置镜像文件的存储路径。macOS默认存储在~/Library/Huawei/Sdk下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Sdk下。
   > 说明
   >
   > 如果配置界面显示异常，例如设备列表为空等，可先关闭DevEco Studio，并进入~/Library/Huawei（Windows路径为C:\Users\xxx\AppData\Local\Huawei）目录，删除DevEcoStudiox.x文件夹（如DevEcoStudio6.0，具体文件夹名称和安装的DevEco Studio版本相关）以清理缓存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/auZtLcITRFqkbn_JPi3UPQ/zh-cn_image_0000002793022168.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B5922DCC6D6123FBF5F685A7609C564C44D24C8C6277E69827493D33E325C94)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/jqzkCYgoS56qh1rx1BhlAA/zh-cn_image_0000002821742101.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=C64BBF79A24DAD13DA9EF86BF1260D9BFD5E56F02C221226ADFD66298A7BBB1D)

4. 启动模拟器，有两种方式。

   * 从DevEco Studio 6.1.0 Beta2版本开始，创建后的模拟器会展示在设备列表中（最多10个），选择模拟器后，点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/55KI6wC1T9eSqGMlOLZiEA/zh-cn_image_0000002792862214.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=16A0ED1345C8B9FC37EB2E4C7AB1E3B2BA06C37FC9806BF5DFDEA64C4ED23B7A)，即可一键完成启动模拟器、编译构建、推包运行操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/jPkKSutKRu-zCtOUNduLXA/zh-cn_image_0000002821822069.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=E37011470613720F7C317F5DF795B46A482AB8E7F03DB574F5D24B7E306000F4)
   * 在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/3v3y1VN2TgSS-djYVLSkxQ/zh-cn_image_0000002792862092.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC8AA48870984BCE9DB7DB2EE10DF33E34F0E7DE4FD57D34F56A3750AED16352)启动模拟器。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/549vaMn9ReCCv40ovbIwjw/zh-cn_image_0000002793022156.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=E61D8699FDF2F7C3DBEC7DEEC180D85E29B9683FF470D643435095EC24F9B943 "单击放大")

5. 单击DevEco Studio的**Run > Run '模块名称'** 或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/R_-R09hbTjS8P9OtgUNkeQ/zh-cn_image_0000002821742015.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A264BE288C66DBE4F550FDA5268B0E270E3513D4CBDB5B6B0D9330AA64599FD0)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/E_T-m1f-Rce-tvIVwfPkYg/zh-cn_image_0000002793022096.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA8BD5432D0052EF977731BE380561E07FB2A4D8F134A971431896928DDF9510)

6. DevEco Studio会启动应用/元服务的编译构建与推包，完成后应用/元服务即可运行在模拟器上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/OsYUrEpFRkWSdLOmlqA8hA/zh-cn_image_0000002793022060.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5689CFCCF36B06E488698F3973C926BB26A755382242AFD505D67ACD855FA39)

