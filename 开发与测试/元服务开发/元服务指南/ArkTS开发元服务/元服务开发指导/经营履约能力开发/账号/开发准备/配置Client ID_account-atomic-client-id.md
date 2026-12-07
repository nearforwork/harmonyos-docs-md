# 配置Client ID

## 获取Client ID和App ID

在HarmonyOS 开发者中心的[应用管理](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/app)中，选择对应的元服务，在"基础信息 > 基本信息"下，找到Client ID和APP ID。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/priU61qERQWZI1B01zTAiQ/zh-cn_image_0000002801310386.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=80FFA3FE74B58EA57C2B39F8353DBBDC988A06C8C316755EBB302BC2C01B4C34)

## 确认是否需要配置Client ID

如果上一步获取到的Client ID和APP ID相同，则无需配置Client ID，否则需要按下一步配置Client ID。

## 如何配置Client ID

在工程中**entry**模块的module.json5文件中，新增metadata，配置name为client_id，value为上一步获取的Client ID的值，如下所示：
> 说明
>
> 1.若工程中存在多个模块，需要在"type"为"entry"模块中的module.json5文件配置元服务的Client ID。
>
> 2.请确认获取的Client ID是**元服务**Client ID，错配成项目Client ID将导致接口调用报错。

```json5
"module": {
  "name": "<name>",
  "type": "entry",
  "description": "<description>",
  "mainElement": "<mainElement>",
  "deviceTypes": [],
  "pages": "<pages>",
  "abilities": [],
  "metadata": [ // 配置信息如下
    {
      "name": "client_id",
      "value": "xxxxx" // 将上一步获取到的Client ID赋值给value，请注意不要使用其他方式设置value值
    }
  ]
 }
```

