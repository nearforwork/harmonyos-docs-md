# 调用云存储业务接口失败，app日志提示""state":65"，upload进程日志提示"404 Not Found"

**问题现象**

通过"使用指定的实例"方式初始化云存储实例时，调用业务接口（如调用uploadFile接口上传文件）失败，出现如下错误提示：

* app日志提示""state":65"

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/J2hdc3RdShKpVWvyChY4JA/zh-cn_image_0000002829747907.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=898ADC4E82C2830C4B5EA45603C7304B174CFA200AE9855C85E29C9404418135)
* upload进程的日志提示"404 Not Found"（通过设置"No filters"模式、过滤"C01C50"关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/VyD4c1rnQYqFA2jGSkf5_A/zh-cn_image_0000002801148112.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=2893F4AE43AF26016A8E804D938B063378CB4E5B99EAD368806A339B8CD8D931)

**解决措施**

出现此问题，原因是当前云侧不存在该存储实例，或传入的存储实例名称错误。

请检查您传入的存储实例名称，确保云侧存在该存储实例，且传入的存储实例名称与云侧存储实例名称完全一致。

