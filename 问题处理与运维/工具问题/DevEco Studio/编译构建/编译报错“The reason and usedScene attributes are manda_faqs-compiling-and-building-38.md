# 编译报错"The reason and usedScene attributes are mandatory for user_grant permissions"

**问题现象**

DevEco Studio编译失败，提示"The reason and usedScene attributes are mandatory for user_grant permissions"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/nafZzBx9TM-GYIZLAukLGg/zh-cn_image_0000002654797867.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=0559EF63991AA91008F5F37830206FC8A6B988B273E7DC017DDB3E2298BC4D4C "点击放大")

**问题原因**

从DevEco Studio NEXT Developer Preview 2版本开始，新增规则：APP包中，所有entry和feature hap的module下的requestPermissions权限清单必须指定（可以为空，若非空则name必填；user_grant权限则必填reason和usedScene字段）。

**解决措施**

进入对应module.json5文件中，补齐requestPermissions字段下的reason和usedScene字段。如以下示例：

```json
"requestPermissions": [
  {
    "name": "ohos.permission.READ_IMAGEVIDEO",
    "reason": "$string:module_desc",
    "usedScene": {
      "abilities": [
        "EntryAbility"
      ],
      "when": "inuse"
    }
  }
],
```

