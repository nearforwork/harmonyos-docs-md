# 如何在应用内共享HSP

如需在应用内共享HSP，请将HSP共享包上传至私仓。动态共享包HSP不能直接发布在私仓内，需要先转换为.tgz包。请按以下操作编译生成*.tgz包。

1. 将编译模式设为release。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/gbHC1v87Rz6BO7RHOXwngQ/zh-cn_image_0000002654835175.png?HW-CC-KV=V1&HW-CC-Date=20261201T073107Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBD9AD2B2A5938EB2C1DE0EDD0ADB76B222614D627C2EE7334CE95BA275E484B "点击放大")

2. 选中HSP模块的根目录，点击Build > Make Module {libraryName}，启动构建。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/jcGHoysfSqqqX2Yn__w8jg/zh-cn_image_0000002654795239.png?HW-CC-KV=V1&HW-CC-Date=20261201T073107Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B74D6742245F742D2C1CE4055416B11CB72D7F9E801F560432E6F656C2F712E "点击放大")

3. 构建完成后，build目录下生成HSP包产物，其中.tgz用来上传至私仓（请参考[将三方库发布到 ohpm-repo](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-ohpm-repo-quickstart#section1710514092415)）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/8cjOtj46Qe-m8caI02LLFw/zh-cn_image_0000002624635772.png?HW-CC-KV=V1&HW-CC-Date=20261201T073107Z&HW-CC-Expire=31536000000&HW-CC-Sign=95105781A0FA4E0BB825797965DFD9D327848FD5D58BE8FE7C1EB940A40CADA9 "点击放大")
4. 上传到仓库，然后使用 `ohpm install` 命令将依赖安装到工程的oh-package.json5文件的dependencies字段中，即可查看对外共享的 HSP 方法。

**参考链接**

[创建HSP模块](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hsp#section79378499185)

