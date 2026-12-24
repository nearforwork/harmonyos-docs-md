# 创建应用分身

应用分身能在一个设备上安装多个相同的应用，实现多个账号同时登录并独立运行。主要应用场景有社交账号双开、游戏大小号双开等，无需账号切换，从而省去频繁登录的繁琐。

创建应用分身之后，桌面上会出现多个相同图标的应用，其中带有下角标的应用图标表示分身应用。

主应用与分身应用之间的关系如下：

* 主应用和分身应用共享同一个应用。例如，当主应用更新/升级时，主应用与分身应用都会同步更新，包括应用的图标（icon）和名称（label）、应用的新特性等。
* 主应用和分身应用，其对应的使能和相关配置都是独立的，数据也是彼此隔离。
* 主应用被卸载时，所有分身应用也会同步卸载。卸载分身应用时，不会影响主应用。

以下图片展示了应用分身的效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/n88ZWF_iTH69kotrvFvCWg/zh-cn_image_0000002812744084.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D37DD79D46C84F364FAE9E3E35A89E62BABC69733250692337DCE05D7F5811D)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/y9p67x3TTMSBTAcf7f-k3Q/zh-cn_image_0000002840743927.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=96067F0B3B48F9476164880FC33D1D58645A633ABA6A9AA3E1E968398A700E43)
   * 然后打开设置>系统>应用分身，点击"创建分身"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/tNx-xQUoTQm-5ANxX8LxYw/zh-cn_image_0000002840623933.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A58613BB26AC4B794E7B7FFFB4DE57283EDED754ABF88CF22E4F78E7742C9A7)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/7IqmVbvHSSCje5ZAEVCV5Q/zh-cn_image_0000002812584084.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E739C5EFB8AC27125CDB7579D2C5555081934F07F1F27E8FBB053FDA4676554)
   * 返回桌面，检查创建是否成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/XoBjeMSpRr-nk6FiJg8QGQ/zh-cn_image_0000002812744084.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=8792D533A7C26C144E628EE68C0BB6EF985CE7EAFD3F396381669D6456318FD2)

     图中的三个应用的进程、运行、数据、通知等，都是彼此独立的。

