# 编译报错"The reason attribute are mandatory for user_grant permissions."

**错误描述**

针对Har和Hsp模块，配置user_grant权限时必须包含reason属性。

**可能原因**

在module.json5文件中配置user_grant类型的权限时，必须包含reason属性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/VAbObV3qQIS8m3AjF_ZJhQ/zh-cn_image_0000002624638548.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE9CAB118D4260A58726894400F537D81A60CF3C9B8FC0EAAFDAE8C7BB664FAD)

**解决措施**

hap模块的module.json5文件中添加reason和usedScene字段。

在module.json5文件的requestPermissions中添加reason字段，用于har/hsp模块。

示例：

```json
"requestPermissions": [
      {
        "name": "ohos.permission.READ_IMAGEVIDEO",
        "usedScene": {
          "abilities": [
            "FormAbility"
          ]
        },
        "reason":"$string:location_permission_reason"
      }
    ]
```

