# 运行时出现Import DevEco Studio Settings弹窗

**问题现象**

问题出现包含两种场景：

场景一：首次运行DevEco Studio时，出现**Import DevEco Studio Settings**弹窗。

场景二：本地清理DevEco Studio缓存后再次下载安装运行时，可能出现**Import DevEco Studio Settings**弹窗。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/D2Jb8UZQQdKpsj_S6q3SmQ/zh-cn_image_0000002654837727.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=83540B96FB4265B1791E33A6205FFDCEF779716E6323326CCD64316F5A5F67C0)

**解决措施**

方案一：建议保持默认勾选项**Do not import settings**。

方案二：勾选**Config or installation directory**，上传配置项压缩包（settings.zip）。
> 说明
>
> * 点击**File** > **Manage IDE Settings** > **Export Settings**...将包含Ark插件等配置项导出，再次运行时可以将配置项直接导入。
> * DevEco Studio版本不同，支持导出的配置项不同。可导出的配置项需以具体版本为准。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/Jw3BSnMyTbWghhU5rgilig/zh-cn_image_0000002624478414.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6BF9759AB3A46D0300943F57482C0194BE3393ABD73DD10766639F0FEB6A40B)

