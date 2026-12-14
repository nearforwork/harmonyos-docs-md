# 集成SDK

使用联机对战服务相关功能，必须集成联机对战SDK。

## 开发准备

您可选择下列引擎之一进行开发：

* Cocos Creator：2.4.4及以上版本
* 白鹭：5.4.1版本
* LayaAir：2.12.2版本

## 开发步骤

目前，联机对战服务JS SDK支持[Cocos Creator](#section151784012910)、[白鹭](#section205145111117)、[LayaAir](#section27087503112)游戏开发引擎进行游戏开发。

### Cocos Creator

1. 打开您的Cocos Creator工程，其目录示例如下。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/NfcNQm6mQQSEMynS03FbOw/zh-cn_image_0000002395350761.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=58FCBE54963AC52DBA454361AB3178C373985608A91346D8A1319657CC699C50)

2. 下载联机对战服务[SDK脚本](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Library/gameobe-sdkdownload-jssdk-0000001226603167)，建议单独创建目录用于存放SDK脚本。
3. 在资源管理器中，点击存放联机对战SDK脚本目录（如示例中的GOBE目录）中的js文件，并勾选"属性检查器"中的"导入为插件"，点击右上角的"应用"，将js脚本设置成"导入为插件"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/97yxqEExRg26aSaKFupH_A/zh-cn_image_0000002361510960.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=C96B8F8C74F26E3392ABA19A8BE71AC8379EEB90B27EE786713BF0FA858B7DF5)

4. 在项目任意目录下，新建一个后缀名为.js或.ts的文件，用于后续实例化Client对象。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/J0Zc8iuETQmJtZxe8MLu0g/zh-cn_image_0000002395190909.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2E251899B3DBE9851A02B908FEEFDD8D3586BA03C9A05CF7025078B4552E15A)

5. 若需要使用Cocos Creator引擎发布Android/HarmonyOS 5.0及以上游戏，则需要从JS SDK包体中取出endpoint-cert.cert证书，放到Cocos Creator工程目录下，然后在实例化Client对象时需传入对应的平台类型和证书路径（如下示例中，JS SDK提供的证书放在了resources目录下）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/tXINenuhQGOHzBhB7325uA/zh-cn_image_0000002361670828.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=3820111E02C36BF549DF43CC120418C8A3BF546614B9D6F4D96C8C435146F93F)

### 白鹭

> 说明
>
> 由于Wing长期未更新，旧的环境可能引入不可预期的问题，因此推荐您使用VSCode + Chrome开发调试。

1. 打开您的Egret项目，其目录示例如下。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/GxBUys9uTbizqcoUOK0Yfg/zh-cn_image_0000002395350781.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3603C3751E837B605BF1BFD6172915B6527F8513912BCF8A0A5825C482634F0)

2. 下载联机对战服务[SDK脚本](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Library/gameobe-sdkdownload-jssdk-0000001226603167)，在./libs目录下创建GOBE文件夹，将GOBE.js、GOBE.d.ts拷贝到GOBE文件夹，同时创建GOBE.js的副本并重命名为GOBE.min.js，用于发布时使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/bKIdqPHDRbWbFWtN5w1LzA/zh-cn_image_0000002361510964.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=163BFA6EADB8E707702C006A75F10C159A49E6A6EDD845263AC360228C1AC7AF)
3. 编辑egretProperties.json文件，在modules数组中新增GOBE库的描述。

   ```screen
   { 
       "name":"GOBE", 
       "path": "./libs/GOBE" 
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Xa9HNdOjTeOvaCIkgk96Jw/zh-cn_image_0000002395190913.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=B70C907A2EBCF7DA03B6FD743D9D99475C1DDB2C80854B1112D8F80FEA828D12)
4. 使用如下命令编译或直接运行项目，完成联机对战SDK导入。
   * 编译

     ```screen
     egret build GOBE
     ```

   * 运行项目

     ```screen
     egret run -a
     ```

### Laya

1. 使用VSCode打开您的LayaAir工程，其目录示例如下。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/UqCYQuVOS2C4RmEO5na4Eg/zh-cn_image_0000002361670832.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E1EFCC8CD2A919899A4733B6AB4C007F99478F18CC22BB172E1ED304F4766F2)

2. 下载联机对战服务[SDK脚本](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Library/gameobe-sdkdownload-jssdk-0000001226603167)，并将下列不同文件拷贝到对应目录下。
   * 将**GOBE.d.ts** 拷贝到**./libs** 目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/vSHO-qoUQkeEwpOqtMKGMw/zh-cn_image_0000002395350785.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=E784B96F6701FFF56B3698422105552C5067ACA3C9898A3A59F62D78802D726F)
   * 将**GOBE.js** 拷贝到**./bin/libs** 目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/mojN8QHCThKPmuHLAXQq5w/zh-cn_image_0000002361510968.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=40B10D1A33E2EA257AEBE9262000D918F1DBA6E06ACFC5D80E701251F0E0D596)
   * 同时创建**GOBE.js** 的副本并重命名为**GOBE.min.js** ，然后将**GOBE.min.js** 拷贝到**./bin/libs/min** 目录下，用于发布时使用。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/GMzVmEAXTH2a2-_nTBxVlw/zh-cn_image_0000002395190917.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC4F2112D0921C231A6B8A3D066E2391F9684D536005989180A7F83AD22C3FEE)
3. 在LayaAir IDE界面按F9打开"项目设置"，选择"类库设置"，勾选"GOBE.js"并点击"确定"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/089odNN5T-uGJbQlU2GLxw/zh-cn_image_0000002361670836.png?HW-CC-KV=V1&HW-CC-Date=20261214T084232Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9A8DDCC32C0CFBA76CCE111D26D17654913409B80815ECA02D753AB06DF4EFB)

