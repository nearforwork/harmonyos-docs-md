# 调用云存储业务接口失败，app日志提示""state":65"，upload进程日志提示"404 Not Found"

**问题现象**

通过"使用指定的实例"方式初始化云存储实例时，调用业务接口（如调用uploadFile接口上传文件）失败，出现如下错误提示：

* app日志提示""state":65"

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/EFKj6x1eRJyy3CsIsXYO4A/zh-cn_image_0000002812585998.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=159D259F6C5C1A8F2F89C11F713DB248699492FBC0D62B3EA6A92E3D455D4FCF)
* upload进程的日志提示"404 Not Found"（通过设置"No filters"模式、过滤"C01C50"关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/c82COXY2Qw6siZwrvRgFWA/zh-cn_image_0000002840745845.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=523901DDBA19221785572D297AEF4E596CA2EC6C614515CCDD0AF9502839209B)

**解决措施**

出现此问题，原因是当前云侧不存在该存储实例，或传入的存储实例名称错误。

请检查您传入的存储实例名称，确保云侧存在该存储实例，且传入的存储实例名称与云侧存储实例名称完全一致。

