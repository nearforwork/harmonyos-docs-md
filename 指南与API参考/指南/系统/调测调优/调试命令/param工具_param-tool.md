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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/B5jUqfzKTeKGj8xW93HK2Q/zh-cn_image_0000002843778297.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7167C70B6FA60A5865137665A3828E8E34E6C682831BBE96FB3D6F5AF629DE5)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/VqcOvpfZQ7-_opnF5Aj2nw/zh-cn_image_0000002815738506.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2CAC30F81561DF9C8E76A85E97A0825C4A2AEADA496F0329F210A46B2204404)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/qPOCMFNaSrmMWEi6kbNeZw/zh-cn_image_0000002815578536.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D05B3DA90D3D651500EAA372EBDFD914585F303D642D47ADDDE3076660DB757)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/iwE1QWcrTT-TiOUe6YO81A/zh-cn_image_0000002843858279.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAB9F20A548A1C19161A049E48F86B6133DBF7EC6EF7E934AB39EDAC190EA662)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/h04FiccLTgm2Hy12YkFCfA/zh-cn_image_0000002843778299.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F033F094C8F1EA0945398C685A2E63C52EC5CDEF7D68C16A490C253F3947FDE)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/IZst5i8nTNajsG3sWWskrw/zh-cn_image_0000002815738508.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=51BF29324E1E470FF00D2648C47F554AABE1755AFD9AFFBD14609A0BC932A4F3)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/AnzRCs0rRd2U2GWjFljlbA/zh-cn_image_0000002815578538.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4A48794D24B9CC05570409F113E5FE22C0C0A201DC62CB288E294EC9AA74951)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述

