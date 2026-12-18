# param工具

param是为开发人员提供用于操作系统参数的工具，该工具只支持标准系统。

## 环境要求

* 获取hdc工具，执行hdc shell。
* 正常连接设备。

## param工具命令列表

|选项|说明|
|:--------------------------|:-------------------------------------------------------------------------------------------------|
|-h|获取param支持的命令。|
|ls [-r] [name]|显示匹配name的系统参数信息。带"-r"则根据参数权限获取信息，不带"-r"则直接获取参数信息。|
|get [name]|获取指定name系统参数的值；若不指定任何name，则返回所有系统参数。|
|set name value|设置指定name系统参数的值为value。|
|wait name [value] [timeout]|同步等待指定name系统参数与指定值value匹配。value支持模糊匹配，如"*"表示任何值，"val*"表示只匹配前三个val字符。timeout为等待时间（单位：s），不设置则默认为30s。|
|save|保存persist参数到工作空间。|

## 获取param支持的命令

* 获取param支持的命令，命令格式如下：

  ```bash
  param -h
  ```

## 获取系统参数信息

* 显示匹配name的系统参数信息，命令格式如下：

  ```bash
  param ls [-r] [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/6tB5KeJ6Stiw5Jnsn1BEbA/zh-cn_image_0000002838524305.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=728055D3651763217F6AD3D113DA78C2B30FAE7E005236B3ABEB5A2841D8D6A0)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/dp6WPVTXSJaqmLXtET8LOg/zh-cn_image_0000002810524404.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=6431437500C2BB1A9753A4CF9827A61B857F5556FE30BB7608876440F1E5E101)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/u1kI9UIBQH-3FIBY211-eg/zh-cn_image_0000002838484337.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=755D9FB9405FE88522D2158F98728DE22A4E33F1D097D27A94A979DCD76FF76E)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/heI0VHkmSEWeK4ndKcqIAg/zh-cn_image_0000002810364410.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4FA9E7F4F651DF9A5ADB9F0EE499BAC4437BE791EB77F27B068D95F38CE8D22)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/5LHDR8QTTkqHG7l0mBxkaQ/zh-cn_image_0000002838524307.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D6329F5596A02AF8D2EA897386966A9F3E4B38DFAA05BE1C9B96011D716380A)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/p-GjuOZzTGGGaflxFTCT2g/zh-cn_image_0000002810524406.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F810B6AD3D02EA170C3572A95B14151EE0A892BDC71E32E4AFCD9C799039755)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/yJ-Pdl95QtqbIRt8ReLSeQ/zh-cn_image_0000002838484339.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=50A325E3D2C3B903F6F3D2A0CACF8F662542F6DF60CFD4076514ADBA328DFAED)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述

