# 创建应用分身

应用分身能在一个设备上安装多个相同的应用，实现多个账号同时登录并独立运行。主要应用场景有社交账号双开、游戏大小号双开等，无需账号切换，从而省去频繁登录的繁琐。

创建应用分身之后，桌面上会出现多个相同图标的应用，其中带有下角标的应用图标表示分身应用。

主应用与分身应用之间的关系如下：

* 主应用和分身应用共享同一个应用。例如，当主应用更新/升级时，主应用与分身应用都会同步更新，包括应用的图标（icon）和名称（label）、应用的新特性等。
* 主应用和分身应用，其对应的使能和相关配置都是独立的，数据也是彼此隔离。
* 主应用被卸载时，所有分身应用也会同步卸载。卸载分身应用时，不会影响主应用。

以下图片展示了应用分身的效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/b6EpiU0YSbiXriIKVF9vJA/zh-cn_image_0000002829706035.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F48C83D957971C3AB2F5AFB463665451D0369855395EF63584C00CAF85978E8)

## 约束与限制

输入法应用配置分身无效，无法创建应用分身。

## 应用分身的开发步骤

1. 配置应用分身的方法。

   在工程项目中对AppScope/app.json5配置文件配置[multiAppMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file#multiappmode标签)字段。具体配置如下：

   ```JSON5
   {
     "app": {
       // ...
       "multiAppMode": {
         "multiAppModeType": "appClone",
         "maxCount": 2
       }
     }
   }
   ```

2. 创建分身应用。

   * 首先将已配置好的工程编译打包安装到设备上。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/dpMblMJDSqSXMhZJMOP0CQ/zh-cn_image_0000002829745979.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2D7FF4579DF1A19F9915D71576FF42C703BA130AE27819684DC3CA254892391)
   * 然后打开设置>系统>应用分身，点击"创建分身"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/tEgOK__2TgOkSl0u5ZJ1hg/zh-cn_image_0000002801306124.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3A0CF97C7278B2B8CD2AE507D9AE897D773381F445DFC9E11338F55089531DE)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/TgRcAUSmSdy8DOZf_PA_tQ/zh-cn_image_0000002801146178.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=734D2DB9F79167AD0861D34AB50077069426C2BBF9517B958AE0CAA052BEBEEF)
   * 返回桌面，检查创建是否成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/UcyuUUoET9SbLrEtzszujQ/zh-cn_image_0000002829706035.png?HW-CC-KV=V1&HW-CC-Date=20261208T060749Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BEFADDD11D7D0A90B64C50B66E489466E535FFC815DBDE5370CA3DFE9D189B7)

     图中的三个应用的进程、运行、数据、通知等，都是彼此独立的。

