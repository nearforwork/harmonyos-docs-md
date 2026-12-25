# 编译报错"Property xxx does not exist on type 'typeof BuildProfile'."

**问题现象** **1**

使用自定义参数BuildProfile时，编译过程中未出现异常，但编译构建失败，提示"Property xxx does not exist on type 'typeof BuildProfile'"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/w5OFAGYrSxq0XYXedO054A/zh-cn_image_0000002624638386.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEAB1142CBC31A648FF9CD505DA150683379855F7D060B9998BCACC137639DDC)

**解决措施**

检查当前模块下build-profile.json5文件中targets>buildProfileFields配置的自定义参数的key值是否一致。如果不一致，请将targets内所有buildProfileFields的key值统一。

以下为导致编译报错的配置示例：

```json
"targets": [
  {
    "name": "default",
    "config": {
      "buildOption": {
        "arkOptions": {
          "buildProfileFields": {
            "targetName": "default"
          }
        }
      }
    }
  },
  {
    "name": "default1",
    "config": {
      "buildOption": {
        "arkOptions": {
          "buildProfileFields": {
            "targetName1": "default1"
          }
        }
      }
    }
  }
]
```

将targets内所有buildProfileFields的key值修改为一致，例如都修改为targetName。

**问题现象2**

使用了自定义参数BuildProfile并且编译器标红且构建失败，提示"Property xxx does not exist on type 'typeof BuildProfile'."。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/yZV2orZLSFSAnNM-8PHpmw/zh-cn_image_0000002654837791.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9898254C5CA237E4C884EEFA9CCDC3F2486AE051846EA9C436BF64DE8B4DE1F)

**解决措施**

检查当前模块下的 build-profile.json5文件，确保buildProfileFields中已添加所使用的自定义参数。

