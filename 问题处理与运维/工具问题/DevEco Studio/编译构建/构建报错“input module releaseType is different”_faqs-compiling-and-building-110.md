# 构建报错"input module releaseType is different"

**问题现象**

在打包APP时，如果提示"input module releaseType is different"，请检查输入模块的发布类型是否一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/Gdai035hSbaYENpsNLqt-g/zh-cn_image_0000002654837859.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBA5EDD77DC13E104F7D4B6D9B631BEDB26BC4BB36D3870B92C23D331C247C79)

**解决措施**

根据报错日志中的Warning信息提示的模块名称，检查模块间的apiReleaseType字段是否一致。

apiReleaseType字段由编译构建工具自动生成并保存在HAP/HSP包的module.json文件中。请确认各模块间该字段是否一致。如果存在不一致，需使用相同版本的SDK重新打包应用的各个模块，然后重新打包APP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/KIE_WrMrRGig8aukuiFRqw/zh-cn_image_0000002624478548.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4DD19956B7D83B054BB808FC55544E1BF80D2147EBB272CFC91EA91810A4E70)

