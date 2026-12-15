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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/yXISe3CuRYKdIL3NXoyKVw/zh-cn_image_0000002805985932.png?HW-CC-KV=V1&HW-CC-Date=20261215T061733Z&HW-CC-Expire=31536000000&HW-CC-Sign=51822E96415235E98B24EBF2DA20B48E4482A4634CD1E688F9C28BE05F6F6346)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/N4xoHwnjSQG-JE6aJHW8rg/zh-cn_image_0000002834465615.png?HW-CC-KV=V1&HW-CC-Date=20261215T061733Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E569CAF17E86297534DF520DED6FF7741F93E5887E24172D545D0B29B3A546)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/4y44UuwXTLWRRlr3Veaqew/zh-cn_image_0000002806145866.png?HW-CC-KV=V1&HW-CC-Date=20261215T061733Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E52010843F7BB4154F583D46710CB32B5A6EB81E6F619B65F9685447057D5A6)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/EkZRr5NpQW6fZwbAzdj3qg/zh-cn_image_0000002834385625.png?HW-CC-KV=V1&HW-CC-Date=20261215T061733Z&HW-CC-Expire=31536000000&HW-CC-Sign=2974B457BCB78CC10A10B542CD474DD991E487B0EAA6BF8344792C733AD5E17B)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/L9FoYEd3QaabdNAl1LhpUQ/zh-cn_image_0000002805985934.png?HW-CC-KV=V1&HW-CC-Date=20261215T061733Z&HW-CC-Expire=31536000000&HW-CC-Sign=11CF61A1DD6FAD8F0CE0C33F73C5919B748A2FC676C94C215D289C475EECF260)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/t70Aa4q1SVeKxCgtXL-Vbw/zh-cn_image_0000002834465617.png?HW-CC-KV=V1&HW-CC-Date=20261215T061733Z&HW-CC-Expire=31536000000&HW-CC-Sign=C37C87C626D68000B55B609089BAF3D0187483E37C4494A46D0C2D9834325859)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/7DgCsBqwRX6Av-gJbKO7WA/zh-cn_image_0000002806145868.png?HW-CC-KV=V1&HW-CC-Date=20261215T061733Z&HW-CC-Expire=31536000000&HW-CC-Sign=D613DB06A47011060C608A02FEBE7A7D9E5C98F0142309FF31ED60F08ECC443A)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述

