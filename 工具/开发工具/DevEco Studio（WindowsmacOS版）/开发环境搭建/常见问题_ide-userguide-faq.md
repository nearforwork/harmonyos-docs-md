# 常见问题

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile_commands.json"

**问题现象**

导入外部工程源码后，工程同步过程弹出"无效的JSON"报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/g8NoyBbRRkCeM0NKRfnsjw/zh-cn_image_0000002793022712.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D1C0CE9BB560E52C4A9902691916FA6DA99C2FF037A493D15B7DBFEB2F30A0F)

**可能原因**

compile_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build_ohos下的compile_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/37uYJUdwTRycCEfUnsRUtA/zh-cn_image_0000002821822655.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9895948151E8DADA51CCE13E6852D8C33B7AAB7CF8F0A53CCFAC12B5C7F604A)

