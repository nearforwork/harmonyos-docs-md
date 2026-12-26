# 创建应用分身

应用分身能在一个设备上安装多个相同的应用，实现多个账号同时登录并独立运行。主要应用场景有社交账号双开、游戏大小号双开等，无需账号切换，从而省去频繁登录的繁琐。

创建应用分身之后，桌面上会出现多个相同图标的应用，其中带有下角标的应用图标表示分身应用。

主应用与分身应用之间的关系如下：

* 主应用和分身应用共享同一个应用。例如，当主应用更新/升级时，主应用与分身应用都会同步更新，包括应用的图标（icon）和名称（label）、应用的新特性等。
* 主应用和分身应用，其对应的使能和相关配置都是独立的，数据也是彼此隔离。
* 主应用被卸载时，所有分身应用也会同步卸载。卸载分身应用时，不会影响主应用。

以下图片展示了应用分身的效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/pZccCD-vQliv8fDADcF8rQ/zh-cn_image_0000002843856805.png?HW-CC-KV=V1&HW-CC-Date=20261225T101701Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1121AD3DFAB48C0B52C1FB2309EBE95AEFE3160D0910E95D6A40353D6FE3B20)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/dh3HqGh0R2amqprh7IoCEw/zh-cn_image_0000002843776825.png?HW-CC-KV=V1&HW-CC-Date=20261225T101701Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B0F7C66C8AC822D2C28BCD7B4EF49223DF2D6690335BD7FB36118D160A66B7B)
   * 然后打开设置>系统>应用分身，点击"创建分身"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/NZ1tyf_oRg2r1v4wCgJ3xg/zh-cn_image_0000002815737036.png?HW-CC-KV=V1&HW-CC-Date=20261225T101701Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DB2DF25B51CCC917A3C1AD9C5D97B7E82C00146FCE12AF50F02D63CA9FA91C1)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/lYTJJLY8SKW5w89BqY5-_g/zh-cn_image_0000002815577066.png?HW-CC-KV=V1&HW-CC-Date=20261225T101701Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF72A7ACBB3075DBD9DE57B9D980A91AE4F1DB05949C5E65DAEC4918B1F00333)
   * 返回桌面，检查创建是否成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/V_doUdTGSsG1YRSZmF9YuQ/zh-cn_image_0000002843856805.png?HW-CC-KV=V1&HW-CC-Date=20261225T101701Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C3C267738A6FCEB303BFBA9165CE18327009566B682347D8EB09BC52F686991)

     图中的三个应用的进程、运行、数据、通知等，都是彼此独立的。

