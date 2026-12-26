# 调用云存储业务接口失败，app日志提示""state":65"，upload进程日志提示"404 Not Found"

**问题现象**

通过"使用指定的实例"方式初始化云存储实例时，调用业务接口（如调用uploadFile接口上传文件）失败，出现如下错误提示：

* app日志提示""state":65"

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/namclY4ATTydleDO_aBP9g/zh-cn_image_0000002843778741.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=A375BD00E6F1B51CB3F2424277FB238BB8B91A0DF4E9E7BEAB4460B4227DBA51)
* upload进程的日志提示"404 Not Found"（通过设置"No filters"模式、过滤"C01C50"关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/ltyECqKERlCpsl7smrIpVA/zh-cn_image_0000002815578980.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E224FB7F9B35193FAA791EEDA5CC0A3A13A96215345AF9BF531D4D6965B4008)

**解决措施**

出现此问题，原因是当前云侧不存在该存储实例，或传入的存储实例名称错误。

请检查您传入的存储实例名称，确保云侧存在该存储实例，且传入的存储实例名称与云侧存储实例名称完全一致。

