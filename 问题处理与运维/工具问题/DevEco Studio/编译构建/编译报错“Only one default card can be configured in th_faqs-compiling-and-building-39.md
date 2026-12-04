# 编译报错"Only one default card can be configured in the form_config.json file"

**问题现象**

DevEco Studio编译失败。提示：Only one default card can be configured in the form_config.json file。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/_zs_86DARXyHFUI03I5crA/zh-cn_image_0000002624638410.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=34EF9144BE22C143FCB4977F0ED8D4FA67DC01295D5C6682E60E07670DF65760 "点击放大")

**问题原因**

从DevEco Studio NEXT Developer Preview2版本开始，新增规则：卡片的配置文件中isDefault不可缺省。每个UIAbility有且只有一个默认卡片。

**解决措施**

进入对应module.json5文件，选择唯一默认卡片。将其他卡片的isDefault字段设置为false。

