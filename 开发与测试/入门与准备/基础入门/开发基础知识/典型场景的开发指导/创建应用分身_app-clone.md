# 创建应用分身

应用分身能在一个设备上安装多个相同的应用，实现多个账号同时登录并独立运行。主要应用场景有社交账号双开、游戏大小号双开等，无需账号切换，从而省去频繁登录的繁琐。

创建应用分身之后，桌面上会出现多个相同图标的应用，其中带有下角标的应用图标表示分身应用。

主应用与分身应用之间的关系如下：

* 主应用和分身应用共享同一个应用。例如，当主应用更新/升级时，主应用与分身应用都会同步更新，包括应用的图标（icon）和名称（label）、应用的新特性等。
* 主应用和分身应用，其对应的使能和相关配置都是独立的，数据也是彼此隔离。
* 主应用被卸载时，所有分身应用也会同步卸载。卸载分身应用时，不会影响主应用。

以下图片展示了应用分身的效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/d7NBn7nyR7K5Z0I8J0TJkw/zh-cn_image_0000002810522926.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=36D5B30CE29CC8F0DD7D462F67149A7BDA7F86227850FB238DC388792200DDEE)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/sO7HrVvXRTetW56sYQkYdQ/zh-cn_image_0000002838482861.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=F687D1E618E3F9DBBA043446787585A71D6D7FD61AEEB813A758E75794AEF925)
   * 然后打开设置>系统>应用分身，点击"创建分身"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/tNndUACHSRu7ZilP6E-1rg/zh-cn_image_0000002810362934.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F445E3EB36E533A440EB03601624F0B5DFF3495B96B6164870841962E0A0CA5)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/7aJ9hL4cQqeD-bTYazu-nw/zh-cn_image_0000002838522833.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=81CAFA16B7D6AEB17CB8445359A5323829A0D2A504CBBB06940C8D4C28409428)
   * 返回桌面，检查创建是否成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/KqKTppoKSbqtOulxkytMCw/zh-cn_image_0000002810522926.png?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=73D5F52CA9177F351C0712E03B70112102F45CB56988DDFE92DB960834D04EEE)

     图中的三个应用的进程、运行、数据、通知等，都是彼此独立的。

