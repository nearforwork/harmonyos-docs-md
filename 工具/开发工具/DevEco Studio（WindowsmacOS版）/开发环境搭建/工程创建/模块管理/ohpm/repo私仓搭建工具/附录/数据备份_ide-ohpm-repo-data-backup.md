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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/WZATjU9UQqCiTiBZr0EHZg/zh-cn_image_0000002821823517.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A119E8D66EF7FBBB6E5806826613C465C5B423DF84AEE011305E790B23A5581 "单击放大")

## 备份<包存储目录>和<mysql>

> 说明
>
> 如果您使用的是本地存储（配置文件中db为filedb本地存储，store为fs本地存储），在备份<deploy_root>时已经完成db和store的备份，请忽略该步骤。

* 如果您的配置项db使用了mysql存储，请根据配置的数据库名，备份结构和数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/JrzR6nrySYeuas7x8B7eKA/zh-cn_image_0000002821823513.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E68895C2C1AE358F89BABE3427E640F5A0793E7D28B7D9D59B2E9B0D10C182A "单击放大")


* 如果您的配置项store使用了Sftp存储或自定义存储插件存储，请根据配置的存储目录，进行备份（图片以sftp存储举例）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/MhaWmgzITXavmVVue9Z07Q/zh-cn_image_0000002792863596.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3955A5BE86D8C802B096AB8F684B02BBEFD42CF7C6676B0F3D494973BDDFB3F "单击放大")

