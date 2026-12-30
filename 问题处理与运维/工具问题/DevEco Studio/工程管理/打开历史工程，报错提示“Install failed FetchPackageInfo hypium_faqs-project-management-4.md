# 打开历史工程，报错提示"Install failed FetchPackageInfo: hypium failed"

**问题现象**

在DevEco Studio打开历史工程，依赖安装不成功，报错信息为"Install failed FetchPackageInfo: hypium failed"。

**解决措施**

导致该问题的原因是包名使用错误。在工程级**oh-package.json5** 中，将**devDependencies**字段下"hypium"修改为"@ohos/hypium"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/1AKbBeEvQra69tMx7euNrQ/zh-cn_image_0000002654837735.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=165BAACA5F65AB91E2CB776E536F882AD51EEF99C4433847156F3C7525FC80BD)

@ohos/hypium版本号可通过ohpm命令获取，在DevEco Studio中打开Terminal，输入**ohpm info @ohos/hypium**命令，输出结果中dist-tags下方即为版本号。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/R0UcvEYxT4-7Ly1--nbh7g/zh-cn_image_0000002624478424.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=E09B46B4F11DDC2CD4D4811C9EE17E111966C9AF2094E0688148343C17A7BF81)

