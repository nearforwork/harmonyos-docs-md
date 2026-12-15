# 调用云存储业务接口失败，app日志提示""state":65"，upload进程日志提示"404 Not Found"

**问题现象**

通过"使用指定的实例"方式初始化云存储实例时，调用业务接口（如调用uploadFile接口上传文件）失败，出现如下错误提示：

* app日志提示""state":65"

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/ZcDp8TeqSBC5wC9gc5bh5A/zh-cn_image_0000002805986384.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=129EDB6E2334E277A0DF1BBE8EADD954BC42B627DBAB54DBACAC21920E087416)
* upload进程的日志提示"404 Not Found"（通过设置"No filters"模式、过滤"C01C50"关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/ngnmRD_ESzO3PxBYstInHQ/zh-cn_image_0000002806146314.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=43CAA9DC524FB82A84BA3E48311D2FAFFED853FEB433EBD5B226CC7528491FA5)

**解决措施**

出现此问题，原因是当前云侧不存在该存储实例，或传入的存储实例名称错误。

请检查您传入的存储实例名称，确保云侧存在该存储实例，且传入的存储实例名称与云侧存储实例名称完全一致。

