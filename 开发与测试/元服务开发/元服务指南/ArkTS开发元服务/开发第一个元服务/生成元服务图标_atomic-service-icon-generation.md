# 生成元服务图标

DevEco Studio支持Image Asset功能，帮助开发者生成统一的元服务图标样式。
> 说明
>
> DevEco Studio 5.0.3.800及以上版本支持使用元服务图标生成能力。

1. 在工程中选中模块或文件，右键单击**New > Image Asset**，进入图标配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/nFjy1R4mQ0mj6_49hjx7cA/zh-cn_image_0000002152570048.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7998C95EF2D2B37CCCFC87BBBA5A86E0D10A2C87A41DB4F825F7C8E52AE5670)

2. 在Path中选择本地图片路径。图片尺寸及要求如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/TUTrVi2xT2yHbq4A_zGntg/zh-cn_image_0000002188008905.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0DA4AC86998C0204636FE099A017A4E6B161D3E260B6823DA500381C8FE7373)
   * 图标格式：.png、.jpeg、.jpg格式的静态图片资源；
   * 图标尺寸：1024 x 1024 px （正方形）；
   * 图标背景：不透明；
   * 质量要求：图标内容需清晰可辨，避免存在模糊、锯齿、拉伸等问题。详见[元服务图标设计规范](https://developer.huawei.com/consumer/cn/doc/design-guides/ux-guidelines-overview-0000001900384976)。

3. 在预览界面可以配置图标颜色、名称、保存路径等。

   * **Color**：推荐使用的图标颜色。选择不同颜色，右边图标预览区域可查看相应的效果。
   * **Name**：生成的图标名称。
   * **Res Directory**：生成的512px*512px尺寸图标在工程中的保存位置。
   * **Save to**：生成的216px*216px尺寸图标需要指定本地文件夹的保存位置。后续在AppGallery Connect上架元服务时，需使用该图标。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/z-FMQo5TQKKuaNC2PkKCGA/zh-cn_image_0000002188087185.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC9F42DAEC2F14543568A608D9CE3DD8A4ADA1E000071C35475E51F2C0710946)

4. 点击Finish，保存配置并在相应模块目录**src > main > resources > base > media**路径下生成元服务图标。可在模块级module.json5中的icon字段中配置元服务图标。

