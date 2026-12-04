# 运行时出现Import DevEco Studio Settings弹窗

**问题现象**

问题出现包含两种场景：

场景一：首次运行DevEco Studio时，出现**Import DevEco Studio Settings**弹窗。

场景二：本地清理DevEco Studio缓存后再次下载安装运行时，可能出现**Import DevEco Studio Settings**弹窗。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/D2Jb8UZQQdKpsj_S6q3SmQ/zh-cn_image_0000002654837727.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B3500A6D276BD9A65D785A9F534F46FE20DBB8E0562CB9BBAA79048097D1CEE)

**解决措施**

方案一：建议保持默认勾选项**Do not import settings**。

方案二：勾选**Config or installation directory**，上传配置项压缩包（settings.zip）。
> 说明
>
> * 点击**File** > **Manage IDE Settings** > **Export Settings**...将包含Ark插件等配置项导出，再次运行时可以将配置项直接导入。
> * DevEco Studio版本不同，支持导出的配置项不同。可导出的配置项需以具体版本为准。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/Jw3BSnMyTbWghhU5rgilig/zh-cn_image_0000002624478414.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6734A5297E53C361944F234A38EA5DB0D8AFF6E31B854DA3463F4B88DD6EE65)

