# 常见问题

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile_commands.json"

**问题现象**

导入外部工程源码后，工程同步过程弹出"无效的JSON"报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/jfk0eox7Q0Wk1vroCiTIJA/zh-cn_image_0000002793022712.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=14EAA57942470914037E3F85038935AB19CAF0CC405DDC5DC77CE78CC270ACE3)

**可能原因**

compile_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build_ohos下的compile_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/m15UbvAqTSKRoIs5kzngQQ/zh-cn_image_0000002821822655.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D411ACD78C7532C0753A379B64AE6B46E487C8C8EC5AC56C545B75BD54E8383)

