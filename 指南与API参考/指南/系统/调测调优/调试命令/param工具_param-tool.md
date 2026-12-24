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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/e5dFqjlSSWGcxbanbxKbjA/zh-cn_image_0000002812585552.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=13CEBAAE5DA75B0C1F203CE842D95AE8906A2C37BB2B6ABBBCB1440035CECA82)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/iFFKnZJISliXeR1T1CUAgg/zh-cn_image_0000002812745556.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF557CB062899434B7EE1F1D5D914FCE85DC5FC16355B111BB0255C077575AFA)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/AOsoJAgbTVyIV40OtlvQ9A/zh-cn_image_0000002840745399.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=76C0F7065C1C22AA947E7BCAF7CF996083E791F47F2E063C000BE5F594BF815B)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Uzj2CUdyRM-mcuDMd8PP4g/zh-cn_image_0000002840625411.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=705BA9FAD9FCA169F8E3198B082753AA09EDD67CE71E8D1D85DC20E19E310C93)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/_GX4L8ylSAiytLU1YGh8ww/zh-cn_image_0000002812585554.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=717DBE58F81ECDF4ABC967953C6711DD3F837F26EE472FEE02D4C8213DA68A4F)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/WIFDWVtMTB2cvF87YOiTzA/zh-cn_image_0000002812745558.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=45C08FE7F6415B39D104C56FABAF619B4CC6A53A84D6758CF7EA169BBF72B9D8)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/ytKou_3lQkaJ-d3-PVybbQ/zh-cn_image_0000002840745401.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BE09864757F20CA589CFC3404ED27518B8B6C5FD72E90A76A0C18E3BE9EB8B7)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述

