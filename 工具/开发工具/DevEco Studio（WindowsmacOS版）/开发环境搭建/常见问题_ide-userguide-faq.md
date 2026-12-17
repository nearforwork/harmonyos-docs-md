# 常见问题

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile_commands.json"

**问题现象**

导入外部工程源码后，工程同步过程弹出"无效的JSON"报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/HOshFFIeSl2aHl0KuWzoeA/zh-cn_image_0000002793022712.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=D31B806B46B5BBC0E22BC05F298B774425BD12248518BFD98179A31DF61C8547)

**可能原因**

compile_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build_ohos下的compile_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/oJuicVM9RI2HyNLvGOso3Q/zh-cn_image_0000002821822655.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B5CC19C94C646D419F990BBEF2F5EE81FBCA4845F4884F9F2D1B515C9B51598)

