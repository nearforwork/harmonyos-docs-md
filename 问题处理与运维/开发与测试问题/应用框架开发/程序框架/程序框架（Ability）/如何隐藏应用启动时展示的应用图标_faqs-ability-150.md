# 如何隐藏应用启动时展示的应用图标

## 问题现象

应用启动时会先展示应用图标，然后再跳转至首页（如下效果图所示）。如何隐藏该应用图标呢？

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/VnIk0Q4NTDSxGbak1qgkbw/zh-cn_image_0000002628789248.png?HW-CC-KV=V1&HW-CC-Date=20261225T062436Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A9E8DBB48CF6402A930D16C0C7DB42ECC1DCED5B2A4C7DF99E6CA6D3FDA2EB2 "点击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/-OS808MkRey8QFm1PZQ6pg/zh-cn_image_0000002628629350.png?HW-CC-KV=V1&HW-CC-Date=20261225T062436Z&HW-CC-Expire=31536000000&HW-CC-Sign=63C4999B4EDBFAFC3A28ED6439C719FC3C9BECCC8CC049381EEDCF8E59E6D70D "点击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/raKVtu_ARGqVWAHftk4-PQ/zh-cn_image_0000002658988571.png?HW-CC-KV=V1&HW-CC-Date=20261225T062436Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFB7E0E36769481DD481CD7AD9CA0F78D42940A8D94737EB7FE098C607A50DD4 "点击放大")

