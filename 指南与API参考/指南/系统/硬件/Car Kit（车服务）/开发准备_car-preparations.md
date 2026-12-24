# 开发准备

应用在使用Car Kit能力前，开发者需要完成的配置：配置编译模式、配置权限、配置能力。

## 配置编译模式

在打包应用时，请在DevEco Studio中，点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/XCf00F7tQqi-8vbg5TTQkw/zh-cn_image_0000002840625347.png?HW-CC-KV=V1&HW-CC-Date=20261221T083113Z&HW-CC-Expire=31536000000&HW-CC-Sign=914097BD3370772FCD597522962B6897C07FA18D15B0B49D2D0C137D903637A2)图标，将编译模式修改为"release"，然后点击右下角的"Apply"即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/_CXLsw5VREuaNNuNudwNQw/zh-cn_image_0000002812585490.png?HW-CC-KV=V1&HW-CC-Date=20261221T083113Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CFD130DADA09717CA2F3B5CBE1F6319F93B2423C9DA406B152A0BBD04986464)

## 配置权限

Car Kit为开发者提供了四类接口：导航类接口、出行互联类接口、车辆控制类接口和车机音频类接口，使用对应接口需要分别配置相应的权限。

* 使用导航类接口需要配置ohos.permission.ACCESS_SERVICE_NAVIGATION_INFO权限。

* 使用出行互联类接口需要配置ohos.permission.ACCESS_CAR_DISTRIBUTED_ENGINE权限。

开发者需要在entry/src/main路径下的应用配置文件module.json5中配置所需权限。示例代码如下所示：

```typescript
{
  "module": {
    "requestPermissions": [
      {
        "name": "ohos.permission.ACCESS_CAR_DISTRIBUTED_ENGINE"
      },
      {
        "name": "ohos.permission.ACCESS_SERVICE_NAVIGATION_INFO"
      }
    ]
  }
}
```

* 使用车辆控制类接口需要配置[ohos.permission.vehicle.CONTROL_INTERIOR_LIGHT](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehiclecontrol_interior_light)、[ohos.permission.vehicle.INTERIOR_LIGHT_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehicleinterior_light_info)、[ohos.permission.vehicle.STEERINGWHEEL_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehiclesteeringwheel_info)、[ohos.permission.vehicle.ACCELERATOR_PEDAL_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehicleaccelerator_pedal_info)、[ohos.permission.vehicle.BRAKE_PEDAL_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehiclebrake_pedal_info)、[ohos.permission.vehicle.DRIVE_INFORMATION_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehicledrive_information_info)权限。

开发者需要在entry/src/main路径下的应用配置文件module.json5中配置所需权限。示例代码如下所示：

```JSON5
"requestPermissions": [
      {
        "name": "ohos.permission.vehicle.CONTROL_INTERIOR_LIGHT"
      },
      {
        "name": "ohos.permission.vehicle.INTERIOR_LIGHT_INFO"
      },
      {
        "name": "ohos.permission.vehicle.STEERINGWHEEL_INFO"
      },
      {
        "name": "ohos.permission.vehicle.ACCELERATOR_PEDAL_INFO"
      },
      {
        "name": "ohos.permission.vehicle.BRAKE_PEDAL_INFO"
      },
      {
        "name": "ohos.permission.vehicle.DRIVE_INFORMATION_INFO"
      }
    ]
```

* 使用车机音频类接口需要配置[ohos.permission.ACCESS_CAR_AUDIO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissionaccess_car_audio)权限。

开发者需要在entry/src/main路径下的应用配置文件module.json5中配置所需权限。示例代码如下所示：

```JSON5
"requestPermissions": [
      {
        "name": "ohos.permission.ACCESS_CAR_AUDIO"
      }
    ]
```

## 配置能力

开发者需要在entry/src/main路径下的应用配置文件module.json5的abilities数组中配置导航流转能力或HiCar能力，具体步骤如下：

1. 在[skills](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#skills标签)中配置导航信息服务的actions。

   > 说明
   >
   > 生态应用如有其它skills配置，请避免直接修改现有的配置，需在skills数组内追加。

   ```typescript
   "skills": [
     {
       "entities": [
         "entity.system.default"
       ],
       "actions": [
         "action.navigation.infoservice"
       ]
     },
     // 其它 skills 配置
     {
       // ...
     }
   ]
   ```

2. 在元数据信息metadata中配置导航流转能力或HiCar能力。具体示例代码如下所示：

   ```typescript
   {
     "module": {
       "abilities": [
        {
           "name": "xxxx",
           "srcEntry": "xxxx",
           "description": "xxxx",
           "skills": [
             {
               "entities": [
                 "entity.system.home"
               ],
               "actions": [
                 "action.system.home"
               ]
             },
             {
               "entities": [
                 "entity.system.default"
               ],
               "actions": [
                 "action.navigation.infoservice"
               ]
             }
           ],
           "metadata": [
             {
               "name" : "carHopCapability",
               "value" : "carHopNavi,getOnCarNavi,insideCarNavi,getOffCarNavi"
             },
             {
               "name" : "hiCarCapability",
               "value" :"basicNavi,shortcutOper,multiScreenUI,mapUIOper,updateNaviStatus,searchPOI"
             }
           ]
         }
       ]
     }
   }
   ```

metadata的name可选值：carHopCapability、hiCarCapability。

* name取值为carHopCapability时，代表适配了导航流转的能力。对应的value值根据不同的业务场景取值如下：

  |value|场景|
  |:------------|:--------------------|
  |carHopNavi|碰一碰导航流转，不可与碰一碰地址流转并存。|
  |carHopAddress|碰一碰地址流转，不可与碰一碰导航流转并存。|
  |getOnCarNavi|上车导航自动流转。|
  |insideCarNavi|车内导航自动流转。|
  |getOffCarNavi|下车步行导航流转。|

* name取值为hiCarCapability时，代表适配了HiCar的能力。对应的value值根据不同的业务场景取值如下：

  |value|场景|
  |:---------------|:------------------------------------------------------------------------------------|
  |basicNavi|适配基础导航功能，对应指令： 1. START_NAVIGATION 2. STOP_NAVIGATION|
  |shortcutOper|适配快捷操作功能，对应指令： 1. GO_HOME 2. GO_TO_COMPANY|
  |multiScreenUI|多屏显示适配功能，对应指令： 1. START_MAP_LAYER 2. STOP_MAP_LAYER|
  |mapUIOper|地图UI控制功能，对应指令： 1. ZOOM_IN_MAP 2. ZOOM_OUT_MAP 3. CHANGE_THEME|
  |updateNaviStatus|适配地图状态和地图元数据，对应指令： 1. START_UPDATE_NAVIGATION_STATUS 2. STOP_UPDATE_NAVIGATION_STATUS|
  |searchPOI|适配地址搜索功能，对应指令： SEARCH_POI|

  关于指令的更多详情请查阅[CommandType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/car-navigationinfomgr#commandtype)。

