# 数据备份

数据迁移或者版本升级之前请务必进行数据备份，以免重要数据丢失，无法回滚。备份的内容包括**ohpm-repo** 中**<deploy_root**>部署根目录内的数据、db元数据以及store三方包数据。

## 备份deploy_root部署根目录

> 说明
>
> <deploy_root>：ohpm-repo部署根目录，默认的路径为：
>
> * windows系统：~/AppData/Roaming/Huawei/ohpm-repo
> * 其他操作系统：~/ohpm-repo

ohpm-repo在版本1.1.0之前不支持配置<deploy_root>，都采用默认值，若您的ohpm-repo支持且配置了<deploy_root>，请找到对应目录，并使用常用的压缩工具打包备份该目录。

如果配置文件中db，storage，logs和uplink的存储路径可配置，且存储位置不在ohpm-repo部署根目录<deploy_root>中，请找到对应目录进行数据备份。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/yWp0ZWvSSLWsjaJv1QMS_Q/zh-cn_image_0000002821823517.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=C46202E79413CBA20DB3F44A1DCFC3BBDEEF22FAFF8E28780357C7BE8E0729EA "单击放大")

## 备份<包存储目录>和<mysql>

> 说明
>
> 如果您使用的是本地存储（配置文件中db为filedb本地存储，store为fs本地存储），在备份<deploy_root>时已经完成db和store的备份，请忽略该步骤。

* 如果您的配置项db使用了mysql存储，请根据配置的数据库名，备份结构和数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/oeFrMNKCQka96LMmIMIE6A/zh-cn_image_0000002821823513.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=241D45F893FED791AE8D52DD2874D79FE1A1976DE424D76B3DB6CE50BA74D1C6 "单击放大")


* 如果您的配置项store使用了Sftp存储或自定义存储插件存储，请根据配置的存储目录，进行备份（图片以sftp存储举例）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/9EBVfodwSJO13oSREFzSNQ/zh-cn_image_0000002792863596.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=36B33C06E00890FAA5D79CC3D7E458755DB8DB4ED8E07DB2A947A1BD51F73760 "单击放大")

