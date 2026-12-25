# Profiler录制Launch，详情中Load ETS Files和TOP Redundant页签无数据

**问题现象**

Profiler录制Launch，将ETS文件监控时长配置为20000，录制成功后，详情中Load ETS Files和TOP Redundant页签无数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/9B-mkTFrRLyOEHMDlHnQKw/zh-cn_image_0000002654798177.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C9BEB9FB04275C5599C0D3FD2FCC9237205DAD257E5420382C2E4E76BB3AB2D "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/xDFi6_uCSuGWiIvwn2wCdw/zh-cn_image_0000002624638718.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=75D8E6C0152A41099C68A72A1E74D1036FC0E5BEB2E0BB1AD57B42AABDEE8E98 "点击放大")

**问题原因**

ETS文件监控时长配置为20000，需要在拉起应用20000ms之后，才能生成对应的ETS冗余打点文件。

**解决措施**

将ETS文件监控时长配置为20000后，录制时长一定要大于配置时长。

