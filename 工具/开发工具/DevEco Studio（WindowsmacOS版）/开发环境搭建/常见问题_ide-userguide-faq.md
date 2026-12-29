# 常见问题

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile_commands.json"

**问题现象**

导入外部工程源码后，工程同步过程弹出"无效的JSON"报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/pOGJB1jSTmaB-XZ7jvMpow/zh-cn_image_0000002793022712.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0F81D88FF4F36F8E69CC3F57B9C09C08FD0092421504E85FDB0BAFB35E437E2)

**可能原因**

compile_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build_ohos下的compile_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/EDM85tvUTNWKsK3-7cqe-g/zh-cn_image_0000002821822655.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4005647B8DE6D41D2D8B5A829739E958766BECDEB0EB9517DE5F1D40BFFF6537)

