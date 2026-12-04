# 构建报错"input module releaseType is different"

**问题现象**

在打包APP时，如果提示"input module releaseType is different"，请检查输入模块的发布类型是否一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/Gdai035hSbaYENpsNLqt-g/zh-cn_image_0000002654837859.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=7158286A4C655EE5DDC1FCCA335F5C9973005F311010F14C9A515B2785126DE4)

**解决措施**

根据报错日志中的Warning信息提示的模块名称，检查模块间的apiReleaseType字段是否一致。

apiReleaseType字段由编译构建工具自动生成并保存在HAP/HSP包的module.json文件中。请确认各模块间该字段是否一致。如果存在不一致，需使用相同版本的SDK重新打包应用的各个模块，然后重新打包APP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/KIE_WrMrRGig8aukuiFRqw/zh-cn_image_0000002624478548.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF481B933CEC4516CC5B2335DEAB5C8B681B426801F28E0B7594B4ECA3E39211)

