# app.json配置pages字段重复报错

**问题现象：**

工具链1.0.13版本开始，针对app.json配置中的pages字段加了重复性校验。如果pages字段有重复的元素，编译会报错，错误会提示具体哪两项重复。

编译报错如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/sdZicUJATNiBtuKVlhzXXQ/zh-cn_image_0000002835582929.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=82541D089385AE34529F7A917AE39ADD5C2815A27BC14E918416503456905F5B "单击放大")

**解决措施：**

根据错误提示找到重复的项，去掉重新编译即可。

