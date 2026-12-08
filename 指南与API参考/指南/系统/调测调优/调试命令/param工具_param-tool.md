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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/dJBGbTf5Q_a4_DHd7Gc2WQ/zh-cn_image_0000002829747453.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F7551EB4E41EA92C3D53D7D7FB0136AF1924E1589B0D58684AC73DBDECC6F47)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/vG3DuRPbSQSvX9bzUqaQuw/zh-cn_image_0000002801307604.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F90802BF3EAAA9E17295BD0C09F5FC5414BD72E0F86D05C36DD4CF369796D24)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/Q-SJc1yqSu6zmxJq0-3rOA/zh-cn_image_0000002801147656.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=801C0D1E4641AB61944EB2B21C9D1B6E5422361B803853AB17AA409EBEB6CD27)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/Q8kK13wYTiuKB_K0OUqMNw/zh-cn_image_0000002829707515.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=72322E894558F4444066801367354F4B651B93D090BCAB07F68528A0F96CC339)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/os9MY9FdTTihQEww2Ef4vw/zh-cn_image_0000002829747455.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=138C8CBE68CFF9E3F63C108A523931719DC3B14623FB462E9270D5215F8E88C8)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/c12Kzx80QqiHiOT896Oi2Q/zh-cn_image_0000002801307606.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2A1C046B20C267C663FB2034B55BB80B3D7CF77C66AF052CE6CEF0706BE1E79)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/nf9Sc31VTBKiB-mt5cvlqQ/zh-cn_image_0000002801147658.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=23212E8DEB44ED41A5A73E5D8FCCB980A22D691B233BDAF8E14B8CE6F899F90C)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述

