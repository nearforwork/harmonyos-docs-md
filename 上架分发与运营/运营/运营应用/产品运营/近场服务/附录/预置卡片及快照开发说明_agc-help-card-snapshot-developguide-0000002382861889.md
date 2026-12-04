# 预置卡片及快照开发说明

## 卡片属性

选择意图名称后，需要配置如下三部分卡片信息：

* moduleName：应用模块名。
* abilityName：应用能力名。
* formName：卡片名。

配置完成后，可在右侧"预览效果"处查看配置是否有误。

若您提前在EntryCard目录下配置了卡片快照，预览效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/vqcmj_j1Q_umUjO5SFWxlQ/zh-cn_image_0000002748610271.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A225F1DA0E29994F3A26E0B4FB24976061B5619FA9274CB92F66C878B831FF3)

若您未创建卡片快照，则在配置应用卡片属性后，右侧预览效果将为空，并且提示您"未获取到快照内容"，如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/merfreXNT16xQ1xpxVdvjQ/zh-cn_image_0000002748530195.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=78129CAC54B2A9D3D0C9589B0234C3AE85811BCBB1880930A308658BA3CCD5F5)

## 开发说明

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/fnTITUXPTYWngXFKstHtcQ/zh-cn_image_0000002718930376.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E197697139236EBC2780241ED597D4D68C0B9FB45F5EB171AA58F04AD819274D)

为保证配置应用卡片属性后，预览效果与现网真实展示效果一致，如上图所示，请您在应用开发过程中，提前设计好每一张服务卡片的快照图，并保证对每一张服务卡片均按照下图中的EntryCard目录创建了对应的文件夹。快照图片命名遵循格式"卡片名称-2x2.png"，例如当存在widget 2x2卡片时，快照图片命名为：widget-2x2.png。将每一张服务卡片的快照图拷贝到对应服务卡片的snapshot目录下，若存在默认图片则将其删除。

若工程中无EntryCard目录，请参考[创建服务卡片](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-service-widget#section111689357301)在工程中补充服务卡片的快照图，并升级应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/f0y4YofKQ4yAXZoXD9RZuw/zh-cn_image_0000002765299011.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F2082052E5C4CDD03E6C177CCED059A192A0615BBAF676C5E16745FFBA697CC)

