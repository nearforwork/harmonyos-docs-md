# 常见问题

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile_commands.json"

**问题现象**

导入外部工程源码后，工程同步过程弹出"无效的JSON"报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/s3UeuNxeRo27iesRPSHl8w/zh-cn_image_0000002793022712.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=1332A66735210E69E99BE5BAAFF7FA5711D23A52AE55237DE57E7D0A6D980B55)

**可能原因**

compile_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build_ohos下的compile_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/xNGkUUC0TB6-JiBkJZQbcQ/zh-cn_image_0000002821822655.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=A405993BC95532F199CB2AF66D7D81216243F36ACEB7B913785326AF7BBA7BB2)

