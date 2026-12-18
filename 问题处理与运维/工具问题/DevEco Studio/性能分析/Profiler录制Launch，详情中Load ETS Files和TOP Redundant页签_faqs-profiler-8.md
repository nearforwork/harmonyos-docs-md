# Profiler录制Launch，详情中Load ETS Files和TOP Redundant页签无数据

**问题现象**

Profiler录制Launch，将ETS文件监控时长配置为20000，录制成功后，详情中Load ETS Files和TOP Redundant页签无数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/9B-mkTFrRLyOEHMDlHnQKw/zh-cn_image_0000002654798177.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=231D950BBF6365AE932328F1EC9C24F6C093A91194DB2E847024A6F5139D5B54 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/xDFi6_uCSuGWiIvwn2wCdw/zh-cn_image_0000002624638718.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0E3B32BE3B37E1DB880A7E4A103262490E9AD510296CCB149425B381B672BF6 "点击放大")

**问题原因**

ETS文件监控时长配置为20000，需要在拉起应用20000ms之后，才能生成对应的ETS冗余打点文件。

**解决措施**

将ETS文件监控时长配置为20000后，录制时长一定要大于配置时长。

