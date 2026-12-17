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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/jqlu8qcqQgqGAEECrbcyzw/zh-cn_image_0000002792863622.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=42EB371C7A34A4D0AB945EB929A5DA8EB5446F577D176DB6FA10F6C82FC1FB0D)

default模式下初始化的message为defaultMessage。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/G-rTn8_2TwWc96M5fl_uzA/zh-cn_image_0000002821743531.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=994C6E1BCDBE619C933E22AC4D98A515FF57A89F8E548C31A7A804F97CD0279F)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/d9ZncRzBTVuZAhn8_TNxGg/zh-cn_image_0000002821743529.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=66E95E0C47A03B0A69168AD108D224291F5FA780C542D7B02F3BC21FE9A64D29)

通过切换不同的product，可以使用不同的自定义参数来初始化message。

切换product为mirror。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/qjlbLky3SI-hj7JhvoN0NQ/zh-cn_image_0000002821823527.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=221D964DA3BB09F9A38C47CEF40D4040084EB46F21B18DD5E9ADC79053C9E4E2)

可以观察到初始化参数为mirrorMessage：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/GZRcr2ICREa-TN8u3tywwg/zh-cn_image_0000002821823539.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FBC45EFCCCBDD3FC6D9799730429F8CE8EEED3715485D92CF8F90DCC67EC1AC)

点击不同的Button，message会变为对应的自定义参数：

**图1**点击Button1   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/sjPX8WEjQBqfp7qMU_Ff_w/zh-cn_image_0000002793023594.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=4122BBEB40C8F021E2328C580FBD21E58F758EBE5F5AF4F925702E0DCFE7E150)

**图2**点击Button2   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/F0UM6AvrTP-HWQsRA_szfg/zh-cn_image_0000002792863618.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=07A13639984DC00981B514E02FE6AC02A33A8BB19CE5475ABA0DD500F4D1173F)

