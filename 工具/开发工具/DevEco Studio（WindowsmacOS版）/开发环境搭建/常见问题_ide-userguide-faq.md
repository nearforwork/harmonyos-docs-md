# 常见问题

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile_commands.json"

**问题现象**

导入外部工程源码后，工程同步过程弹出"无效的JSON"报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/r04vCCTTSna3Rjom3PL9Gg/zh-cn_image_0000002793022712.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1C507D7A6DBA369BC544320AE13D335CA6D055E008A1D92A3D54A739E23F88D)

**可能原因**

compile_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build_ohos下的compile_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/ROjcIH4qS4WdkbPEQPMApg/zh-cn_image_0000002821822655.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC04FF1F1B807D190A0F0168310101C6A3D058637414F0D7887BA41D2841EC3A)

