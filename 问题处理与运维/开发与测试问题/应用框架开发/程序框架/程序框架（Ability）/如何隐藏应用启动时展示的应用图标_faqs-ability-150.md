# 如何隐藏应用启动时展示的应用图标

## 问题现象

应用启动时会先展示应用图标，然后再跳转至首页（如下效果图所示）。如何隐藏该应用图标呢？

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/VnIk0Q4NTDSxGbak1qgkbw/zh-cn_image_0000002628789248.png?HW-CC-KV=V1&HW-CC-Date=20261218T030513Z&HW-CC-Expire=31536000000&HW-CC-Sign=346A629D5D6BF317B2229F1F353721F31AC4361F881FF3733E89978BF71130B4 "点击放大")

## 背景知识

[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)描述UIAbility组件的配置信息，标签值为数组类型，该标签下的配置只对当前UIAbility生效。其中startWindowIcon指定当前UIAbility组件启动页面图标资源文件，startWindowBackground指定当前UIAbility组件启动页面背景颜色资源文件。

## 解决方案

1. 将entry模块的module.json5配置文件中abilities标签下的startWindowIcon字段设置为透明的空图片。

   ```json
   "startWindowIcon": "$media:startIcon1",// 将启动页面图标设置成透明的空图片
   "startWindowBackground": "$color:start_window_background",// 背景颜色
   ```

2. 对于浅色模式和深色模式下，可以分别在entry模块的两个color.json配置文件中配置两套color资源，startWindowBackground配置白色和黑色即可。其中浅色模式的color.json文件路径为"src/main/resources/base/element/color.json"；深色模式的color.json文件路径为"src/main/resources/dark/element/color.json"。 浅色模式：

   ```json
   {
     "color": [
       {
         "name": "start_window_background",
         "value": "#FFFFFF"
       }
     ]
   }
   ```

   效果预览：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/-OS808MkRey8QFm1PZQ6pg/zh-cn_image_0000002628629350.png?HW-CC-KV=V1&HW-CC-Date=20261218T030513Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC6BD845BD88E374020DE198AD55A7B411B23B65D9B291A15A0E3CAB45928078 "点击放大")

   深色模式：

   ```json
   {
     "color": [
       {
         "name": "start_window_background",
         "value": "#000000"
       }
     ]
   }
   ```

   效果预览：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/raKVtu_ARGqVWAHftk4-PQ/zh-cn_image_0000002658988571.png?HW-CC-KV=V1&HW-CC-Date=20261218T030513Z&HW-CC-Expire=31536000000&HW-CC-Sign=857940F987EF54B19D2C718BE417ABB4FE9C0CC892B50F07D7ECAED37E67722D "点击放大")

