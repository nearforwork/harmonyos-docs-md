# 地图不显示

**现象描述**

无法加载地图。

**可能原因**

1. 无网络。

2. 应用身份校验失败或地图权限未开通。

3. 未完成基本准备工作。

**处理步骤**

1. 检查是否存在日志：get network status error, code: 201, message:Permission denied。日志存在，说明应用缺少获取网络状态的权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/wQscHCsSSuiYii8G-F5oKA/zh-cn_image_0000002812586188.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=9049E3F041016916CF078D7F3AC5011C5D3F8AD4146140D188F8B2DB732582D2)

   请在应用的module.json5文件中配置获取网络状态的权限。

   ```typescript
   {
     "module" : {
       // ...
       "requestPermissions": [
         {
           "name": "ohos.permission.INTERNET",
           "usedScene": {
             "when": "always"
           }
         },
         {
           "name": "ohos.permission.GET_NETWORK_INFO",
           "usedScene": {
             "when": "always"
           }
         }
       ]
     }
   }
   ```

   请检查应用日志中是否存在日志：The network is unavailable。日志存在，说明设备网络存在问题，请检查网络状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/SmNTrdjjTTaeu5APNFbtNg/zh-cn_image_0000002812746192.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=08E0AFFF687C7BD97399D3C81638E44A59D846BC2B67423D6D44CB5D8A81F3AE)
2. 请检查应用日志中是否存在日志：The app does not have map permission。日志存在，说明应用身份校验失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/DCBQvrVcRbe-37V0PQyHug/zh-cn_image_0000002840746035.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=157B3114D07A55D5650B3C7948C0E92CF436C9FFE6BAE85D37905664A83ADB5E)

   查看com.huawei.hms.mapservice进程日志，检查是否存在该日志：App authentication failed. code: 1002600003。参考[1002600003](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-map#section1002600003-应用身份校验失败)完成应用身份校验。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/uZxv24IwQBelwY3WEbcTiA/zh-cn_image_0000002840626045.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=D28781202961E18706BFA6A87FCB925D33272EEFF18A8CEE32FFE56AE839DE35)
3. 请参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"检查是否完成基本准备工作。

