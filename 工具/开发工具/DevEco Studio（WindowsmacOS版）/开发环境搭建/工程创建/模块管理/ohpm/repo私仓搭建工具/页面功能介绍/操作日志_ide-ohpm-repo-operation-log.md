# 操作日志

操作日志界面显示用户通过ohpm-repo管理界面进行的所有操作，以及通过ohpm命令行工具执行publish，unpublish和dist-tags等相关命令所记录的日志。操作日志界面分为两个部分：第一部分为筛选条件，第二部分是展示符合筛选条件的数据。

操作日志的数据每隔一天会定时清除，默认保留100天内的操作日志数据，数据保留时间可通过config.yaml中配置项[operation_log_retention](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo-configuration#li38847353322)设定。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/ND99O32_R9Wq6fGPGuJOUw/zh-cn_image_0000002793023496.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA3FBC22A131CFB30CBD59BF48FB7BBD1CD2B179E52A18E65F3D28B980ED173D "单击放大")

数据筛选：操作日志的数据筛选类别有五类，分别为：用户类型，事件类型，操作类型，操作时间区间和操作对象的用户名。

* 用户类型：分为系统管理员用户和普通用户，当选中普通用户时，只会显示普通用户的操作日志信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/yD7R7Z2gTbOuVwhiveNLcw/zh-cn_image_0000002821823447.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=9355C64DB66165DCA9108E1D2339CDE1BD64E60D1C852E80C69ADFED767A54DA "单击放大")

* 事件类型：六种事件类型包括用户管理、仓库管理、包权限管理、认证管理、组织管理、系统设置。通过选择事件类型进行日志的筛选。
  * 例如当事件类型选择用户管理中的新增用户时，操作日志界面仅显示事件类型为新增用户的日志信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/0A6PmpLYQ2e3qpOueKXS2A/zh-cn_image_0000002821743431.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D191475E3EA72E552E6984C1F9BD8123292D90A23472A58D8F9FE35F270E73B2 "单击放大")

  * 事件类型具体内容见下表：当选择一级事件类型时，将自动包含所有二级事件类型和三级事件类型；当选择二级事件类型时，自动包含所有三级事件类型。

    |一级事件类型|二级事件类型|三级事件类型|
    |:-----|:---------------------|:-------------|
    |用户管理|新增用户|-|
    |用户管理|编辑用户|  |
    |用户管理|删除用户|-|
    |用户管理|修改用户角色|-|
    |用户管理|重置用户密码|-|
    |仓库管理|管理仓库|新增仓库|
    |仓库管理|管理仓库|删除仓库|
    |仓库管理|管理仓库|更新代码仓|
    |仓库管理|管理仓库|上架资源包|
    |仓库管理|管理仓库|批量上架资源包|
    |仓库管理|管理仓库|下架资源包|
    |仓库管理|管理仓库|批量下架资源包|
    |仓库管理|uplink|更新Uplink代理|
    |仓库管理|uplink|添加Uplink|
    |仓库管理|uplink|修改Uplink|
    |仓库管理|uplink|删除Uplink|
    |仓库管理|tag|增加Tag|
    |仓库管理|tag|更新Tag|
    |仓库管理|tag|删除Tag|
    |仓库管理|权限管理|编辑包可见性|
    |仓库管理|权限管理|新增包白名单用户|
    |仓库管理|权限管理|删除包白名单用户|
    |包权限管理|新增包所有者|-|
    |包权限管理|删除包所有者|-|
    |包权限管理|转移包所有者|-|
    |包权限管理|新增包维护者|-|
    |包权限管理|删除包维护者|-|
    |认证管理|证书认证|添加发布公钥|
    |认证管理|证书认证|删除发布公钥|
    |认证管理|Access Token|生成Access Token|
    |认证管理|Access Token|删除Access Token|
    |组织管理|组织|添加分组|
    |组织管理|组织|修改分组|
    |组织管理|组织|删除分组|
    |组织管理|组织成员|添加组成员|
    |组织管理|组织成员|删除组成员|
    |组织管理|组织管理员|添加组管理员|
    |组织管理|组织管理员|删除组管理员|
    |系统设置|更新oh-package.json5检查规则|-|
    |系统设置|重置系统密钥|-|
    |系统设置|更新系统安全配置|-|


  * 操作结果：选择成功/失败进行筛选。如操作结果选择失败，操作日志页面结果如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/benRUHwyS8mlHjbnoPiK6Q/zh-cn_image_0000002821743445.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=217835F5726B7CC8BC1B2FCF8B399980FC49FAAE57D5DECDD0288303FC26CAFA "单击放大")

  * 操作时间区间：选中操作时间的区间进行筛选。如区间时间选择在2026.6.27到2026.7.4，操作日志页面结果如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/MEAZ38nnQn-IYBaKTm_IRw/zh-cn_image_0000002793023506.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=48FA6D1E6D510B40018D76AA7C3CC641E924187A16C8E3D0AA3AD1620914D57D "单击放大")

  * 操作对象用户名：输入操作对象用户名进行筛选。如输入用户名为user，操作日志页面结果如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/s_P6SaiZTMSmb05rUWZeQQ/zh-cn_image_0000002792863524.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=735FD1BE4361A1E6FDC0619154EE268959EDAB6B5E3BD0C2F61D92EE3EA73A8F "单击放大")

