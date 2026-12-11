# 编译报错"Property xxx does not exist on type 'typeof BuildProfile'."

**问题现象** **1**

使用自定义参数BuildProfile时，编译过程中未出现异常，但编译构建失败，提示"Property xxx does not exist on type 'typeof BuildProfile'"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/w5OFAGYrSxq0XYXedO054A/zh-cn_image_0000002624638386.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7D3A65EF60F42A9F04DE4CFB7228D46C8FE50917CB7810576152021874D33DF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/yZV2orZLSFSAnNM-8PHpmw/zh-cn_image_0000002654837791.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3A6E10A5E3291385FE31E1A9E3749071DA874AC75C75AC010D6F196D72BD65A)

**解决措施**

检查当前模块下的 build-profile.json5文件，确保buildProfileFields中已添加所使用的自定义参数。

