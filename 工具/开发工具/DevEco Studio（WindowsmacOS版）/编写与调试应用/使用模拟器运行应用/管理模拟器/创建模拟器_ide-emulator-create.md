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

1. 选择预置模拟器：在设备选择框中，选择预置的模拟器。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/gQyBQrTaRei0byr1421hOQ/zh-cn_image_0000002838589713.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=01DA3CF63DFF2000BD7ED386B88CF6132BD7A4D6B1177C23163D6A511180E89A)

2. 下载镜像：首次使用时需要下载模拟器镜像，可通过以下任一方式完成。
   * 方式一：点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/KbhsPEddQc-cmK9wk15Y5A/zh-cn_image_0000002838709639.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA89A04FFE29B122D421245E0525F029926DFCA6CB4378BDB921BAC19082B155)，根据界面提示下载镜像。
   * 方式二：点击菜单栏**Tools > Device Manager** >![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/0qnv-di0Qtm9l_l6AqnlxQ/zh-cn_image_0000002838709625.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=62D3C09945882C35F61B24D42D9A221F458F4B1558DE164F628AE12872E3FD53)下载镜像。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/HHuilcUqRBW8gCzwge2RTQ/zh-cn_image_0000002838589653.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=C87E4457A744553001E7E99457B31DF9DD7B946F3E0B41F74C91D0587E7110A5 "单击放大")
3. 运行使用：镜像下载完成后，点击运行按钮，即可一键完成启动模拟器、编译构建、推包运行操作。

## 创建新的模拟器

> 说明
>
> 创建模拟器时，如果无法选择模拟器支持的设备类型，请排查当前电脑环境或华为账号是否在模拟器支持的国家/地区内，或DevEco Studio是否升级到对应版本，模拟器支持的国家/地区、设备类型的起始版本号请参考[设备支持类型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-devicetype)。

1. 点击菜单栏的**Tools > Device Manager** ，点击右下角的**Edit** 设置模拟器实例的存储路径**Local Emulator Location**，Mac默认存储在~/.Huawei/Emulator/deployed下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Emulator\deployed下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/arQJxcb7SVqP3PT1k3Rutw/zh-cn_image_0000002838589631.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6267DA943020FF913BA021384F45C52B9ED843B7C559ABCCDD3B9878C2AE47D "单击放大")

2. 在**Local Emulator** 页签中，单击右下角的**New Emulator**按钮，创建一个模拟器。

   在模拟器配置界面，可以选择一个默认的设备模板，首次使用时需点击设备右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/VrJ-D0NMTJeMv4I_kYJt-A/zh-cn_image_0000002838709711.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB62A7A09A1EA5B8BB731AAB2DEAD8F3C38CCEB73CEFA8D04F236642D2577564)下载模拟器镜像，您也可以在该界面更新或删除不同设备的模拟器镜像。

   单击**Edit**可以设置镜像文件的存储路径。macOS默认存储在~/Library/Huawei/Sdk下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Sdk下。
   > 说明
   >
   > 如果配置界面显示异常，例如设备列表为空等，可先关闭DevEco Studio，并进入~/Library/Huawei（Windows路径为C:\Users\xxx\AppData\Local\Huawei）目录，删除DevEcoStudiox.x文件夹（如DevEcoStudio6.0，具体文件夹名称和安装的DevEco Studio版本相关）以清理缓存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/i2mlLkiVRCyqbXD2V3rLHg/zh-cn_image_0000002810589740.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADA5CC4EAFB9EEF09E16B47A87DBD741868C850F148D9C6FDBBFDEEEEAD17B06)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/DW2iJ3KhRTie9qxWErtNbA/zh-cn_image_0000002838589617.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=B45F8D7D7851DE2B776CB876771424E80AEA37860079F7114B888097D25DDF02)

4. 启动模拟器，有两种方式。

   * 从DevEco Studio 6.1.0 Beta2版本开始，创建后的模拟器会展示在设备列表中（最多10个），选择模拟器后，点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/tTUzRqWDTdqcnGdGDBXwVQ/zh-cn_image_0000002810589776.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=41CEE16C00E3AEE1D0F1E1A9C10985886E01529A8069F30C210385507402E7BD)，即可一键完成启动模拟器、编译构建、推包运行操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/OWcL2VkvT2uKXmJvsKZnGQ/zh-cn_image_0000002838709693.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=9937B5E92E10ECB8E7A0DDD1E5A192A360C2E29A63184313C1D2A0F1D0621325)
   * 在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/tjLB4X_2R-6vKIdcE-5EmA/zh-cn_image_0000002810429792.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=87CFE2AB40EA49430F02D6CBF6AB649E2EB5C5F0AA307A3A1A83364F33E8F845)启动模拟器。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/nDV3MUH9QueEdREVM2zxSQ/zh-cn_image_0000002838589639.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C909A97879178309326494C23AA904D79630E9E1CC96761DB40F6561EE18643 "单击放大")

5. 单击DevEco Studio的**Run > Run '模块名称'** 或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/ZiGubhnFTcOXDsNn8GIUlQ/zh-cn_image_0000002810429748.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CA2449F724A40CDB59C1DAD606E58A222EA55C70E95295C16CA0E4499BEB00C)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/VtF1GLRqQ4udeXh3nZJ13A/zh-cn_image_0000002838589671.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D13D0C41043849CB68C8E6D6DFFB66A09E681CDCA4F983E9B7425282A01DF05)

6. DevEco Studio会启动应用/元服务的编译构建与推包，完成后应用/元服务即可运行在模拟器上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/XGCYvFaVTjaMGBPObu_70w/zh-cn_image_0000002838589701.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=D67F06FEA9F1FF04A3E73CD1E64FD2DC453783091973A78DFB33383ECAC0EA05)

