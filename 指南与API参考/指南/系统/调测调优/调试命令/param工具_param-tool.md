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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/0J5T0wkKRviBOyyVe0BzPg/zh-cn_image_0000002826512175.png?HW-CC-KV=V1&HW-CC-Date=20261202T085832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EC8B542192B0DCEF679A5D9B29495D6B3324BDDDBB98EC58FF7F17556F58CB3)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/2BMAXXGLSWuHw1SC6xY3wQ/zh-cn_image_0000002798152176.png?HW-CC-KV=V1&HW-CC-Date=20261202T085832Z&HW-CC-Expire=31536000000&HW-CC-Sign=741BEBE23469D57307A8F85BB6D52B29BCF19BE3A20D1FCC64EDD27A193CA301)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/1IL3Q84qQSOqbqtsNKJ3Tg/zh-cn_image_0000002797992250.png?HW-CC-KV=V1&HW-CC-Date=20261202T085832Z&HW-CC-Expire=31536000000&HW-CC-Sign=152B9F70DA4545C294162BB9B44F5DE97DB4719A96E170A1B57C73A0340E04E1)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/LtpXRMe4ROKo-ranGHCkJQ/zh-cn_image_0000002826632117.png?HW-CC-KV=V1&HW-CC-Date=20261202T085832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C5EBD2E9126744D8D0765D7C9F32E6BABA71E6130CFFFCCFC9DCA03D0C464C2)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/ePA31OIZRMeltExDvaaXDQ/zh-cn_image_0000002826512177.png?HW-CC-KV=V1&HW-CC-Date=20261202T085832Z&HW-CC-Expire=31536000000&HW-CC-Sign=231B2405BE812B682EF090FE2586F484CEC3341179B661E7FA97EA9BBEAA0878)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/dycU3W9qRpW4vjyoVaQWfQ/zh-cn_image_0000002798152178.png?HW-CC-KV=V1&HW-CC-Date=20261202T085832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3D563F1BEDB13843A0D64BA10433EB9E4F6323EF016727C1C7A88946FC36A90)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/sNRrapgYRkypqz52OwJiTw/zh-cn_image_0000002797992252.png?HW-CC-KV=V1&HW-CC-Date=20261202T085832Z&HW-CC-Expire=31536000000&HW-CC-Sign=3371931C7607778DEC6649F64C4AB2EC5F26B831979B4EDE3681251DD54CBE4E)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述

