# 实践说明

示例：配置工程级和模块级的自定义参数并通过切换product来展示不同的message。

## 新建工程并创建一个har模块

在工程级build-profile.json5使用以下配置，是为了实现在所有模块中都可以使用到productMessage自定义参数。

通过切换不同的product从而使用到对应的productMessage值。

```json5
{
  "app": {
    "products": [
      {
        "name": "default",
        "signingConfig": "default",
        "compatibleSdkVersion": "26.0.1",
        "runtimeOS": "HarmonyOS",
        "buildOption": {
          "arkOptions": {
            // 工程级自定义参数
            "buildProfileFields": {
              "productMessage": 'defaultMessage'
            }
          }
        }
      },
      {
        "name": "mirror",
        "signingConfig": "default",
        "compatibleSdkVersion": "26.0.1",
        "runtimeOS": "HarmonyOS",
        "buildOption": {
          "arkOptions": {
            // 工程级自定义参数
            "buildProfileFields": {
              "productMessage": 'mirrorMessage'
            }
          }
        }
      },
      {
        "name": "product",
        "signingConfig": "default",
        "compatibleSdkVersion": "26.0.1",
        "runtimeOS": "HarmonyOS",
        "buildOption": {
          "arkOptions": {
            // 工程级自定义参数
            "buildProfileFields": {
              "productMessage": 'productMessage'
            }
          }
        }
      }
    ],
    "buildModeSet": [
      {
        "name": "debug",
      },
      {
        "name": "release"
      }
    ]
  },
  "modules": [
    {
      "name": "entry",
      "srcPath": "./entry",
      "targets": [
        {
          "name": "default",
          "applyToProducts": [
            // 关联到多个product
            "default",
            "product",
            "mirror"
          ]
        }
      ]
    },
    {
      "name": "har",
      "srcPath": "./har"
    }
  ]
}
```

在har模块的build-profile.json5使用以下配置。

```json5
{
  "apiType": "stageMode",
  "buildOption": {
    "arkOptions": {
      // har模块的自定义参数
      "buildProfileFields": {
        "targetMessage1": 'this is target buildProfileValue1',
        "targetMessage2": 'this is target buildProfileValue2'
      }
    }
  },
  "buildOptionSet": [
    {
      "name": "release",
      "arkOptions": {
        "obfuscation": {
          "ruleOptions": {
            "enable": true,
            "files": [
              "./obfuscation-rules.txt"
            ]
          },
          "consumerFiles": [
            "./consumer-rules.txt"
          ]
        }
      },
    },
  ],
  "targets": [
    {
      "name": "default"
    }
  ]
}
```

在har模块的MainPage.ets中添加以下代码。

```ts
import BuildProfile from "../../../../BuildProfile"

@Preview
@Component
export struct MainPage {
  // 默认赋值为工程级别BuildProfile自定义参数配置的productMessage
  @State message: string = BuildProfile.productMessage
  build() {
    Row() {
      Column() {
        Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Start, justifyContent: FlexAlign.SpaceAround }) {
          Button("Button 1").width("40%")
            .onClick(() => {
              // 点击展示自定义字段targetMessage1
              this.message = BuildProfile.targetMessage1;
            })
          Button("Button 2").width("40%")
            .onClick(() => {
              // 点击展示自定义字段targetMessage2
              this.message = BuildProfile.targetMessage2;
            })
        }.margin(20)
        .width(315)
        Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Start, justifyContent: FlexAlign.SpaceBetween }) {
          Text(this.message)
            .textAlign(TextAlign.Start)
            .fontSize(12)
            .border({ width: 1 })
            .padding(10)
            .width('100%')
        }.height(600).width(350).padding({ left: 35, right: 35})
      }
    }
  }
}
```

在hap的oh-package.json5中引用本地的har模块。

```json5
{
  "name": "entry",
  "version": "1.0.0",
  "description": "Please describe the basic information.",
  "main": "",
  "author": "",
  "license": "",
  "dependencies": {
    "har": "file:../har"
  }
}
```

在hap的Index.ets文件中引用该har包并且使用MainPage方法。

```ts
import { MainPage } from "har"

@Entry
@Component
struct Index {
  build() {
    Row() {
      MainPage()
    }
  }
}
```

## 执行预览或签名后推包到设备调试

选中har模块后点击以下按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/xuGszXMET8uCVvErX8Isow/zh-cn_image_0000002792863622.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D3E1DA2EB48C5107EFEE59323776EFF8B3E21BDC3CF7A8F2D11B9043FB362ED)

default模式下初始化的message为defaultMessage。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/SnCcXAmOSnOCkCEa5rCPAw/zh-cn_image_0000002821743531.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=717110D605B2A1F31243DC78FBA6CB9DFECFFBD40D24906D10D7211A59212756)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/S-hn3irQQPSE4GAPraKzXg/zh-cn_image_0000002821743529.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=29EF8ACBAAB0EE1FFD1E0D22FF603DF4D4B8F3A838B4952D4C6175472BB854A9)

通过切换不同的product，可以使用不同的自定义参数来初始化message。

切换product为mirror。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/TYRdb1xRQb2CUbm1iQplgw/zh-cn_image_0000002821823527.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=777C9B6F5BF5F3633148645FB2FE221ECFEA93A83392E3517929DF98DA21CD8F)

可以观察到初始化参数为mirrorMessage：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Z6GLYwMIRlWQKuHs4Q9bcQ/zh-cn_image_0000002821823539.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=48C83AA731F94628569E33461D2AFFCA0BE59B4A1190BC01D253CE8F1DF58219)

点击不同的Button，message会变为对应的自定义参数：

**图1**点击Button1   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/1cSSNRnrTYOnY7HdLYu5Cw/zh-cn_image_0000002793023594.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=91934B06421070C19F10410BC9B42EBBAEAE0AB9728BEAA5744629CEEB096FC1)

**图2**点击Button2   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/U3Ofs84vTSi4F1SVm3R-9g/zh-cn_image_0000002792863618.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=76170BE8B56F910BE5005219E49145E27F232D2F9F43BE8A0B7A5EE1012E9E08)

