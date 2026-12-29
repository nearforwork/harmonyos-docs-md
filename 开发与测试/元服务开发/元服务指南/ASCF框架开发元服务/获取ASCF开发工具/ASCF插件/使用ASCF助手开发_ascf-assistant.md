# 使用ASCF助手开发

为了方便使用VSCode的开发者，ASCF团队开发并维护了VSCode插件------[ASCF开发助手](https://marketplace.visualstudio.com/items?itemName=atomicservice.ascf-plugin-vscode)，提供了一键式项目创建快速转换及调试功能，帮助开发者开发元服务。
> 说明
>
> 在使用VSCode插件前，需要先安装DevEco Studio并配置好环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/_ARe_HcBQLWmoj4Tyj8-KQ/zh-cn_image_0000002839205531.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE505932F101AEBE988FC5D111996B049C332A26AECB451D733627F4579F4D9A "单击放大")

## 安装使用

在VSCode中，点击"扩展"在应用商店搜索"ASCF Assistant"并选择安装，在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/hOIhjJjrRHOaIrDa8MIxbQ/zh-cn_image_0000002811005628.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=73FE9A00D0D83D940EC84B1B3D34CB3C34A861BB5B07C3041DBDF3ED30DF3D59)即安装成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/OomtLLBoQTOQsOFVm94H_Q/zh-cn_image_0000002839205515.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC0FB3BDA5CE097944E7AACF8F5C8750CEDAB22726AE98DD398C0441076D8E6D)

点击元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/yuRa1y-hScaPiJOE2B4Qcw/zh-cn_image_0000002811165598.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=E700BCCEE6250D86AB1F716C18B586951DDA78798B9C96A0FC4CA9BFB8DB3ADA)即可使用ASCF助手开发。
> 说明
>
> ASCF助手1.0.7版本新增开发者主页功能，点击元服务图标点击元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/8q3--K8gT120h0PFEo1IXw/zh-cn_image_0000002839125515.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=81E7D37B741FA14D5AC67523F8C6A19DFB790B2BF5872672833AAB2116A2116F "单击放大")可打开开发者主页，方便开发者开发元服务。详细请参考[开发者主页](#开发者主页)。

## 新建/导入项目

### 新建项目

1. 点击新建项目按钮，打开新建项目页。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/0rVdA1ISRYSP_yp2-NoqsA/zh-cn_image_0000002839205533.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B2EECE906D58F77575FB5B3CBA3C0DC04D154FE7EAD6697CEE2F676B448B7C0)
2. 按提示配置项目信息并创建项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/-LbbbtSgQsm6tkfNpuHMUA/zh-cn_image_0000002811005630.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=826E5F727272FAEEA54130C2826FBBA4AC432ADB65F0FC583FCA4F63398B4DCE)
3. 可以通过切换左侧的模板类型为行业模板，自行选择对应的行业模板进行体验开发。当前已提供教育、电商、新闻、阅读和外卖模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/n6YTvqG9RJWtTInrDWTdkA/zh-cn_image_0000002811165600.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=248EE68A2E165E281FB05C581A2EECD61CFC6077F1FF50FA7C9ACCD07888D1A8)
4. 填写项目配置相关信息，点击完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/oHrt3yHmQRufSSdkbxwu-A/zh-cn_image_0000002839125517.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=F735C4C8DBA4CB24A2F7D9EFE7E86187AE4DFC3A132C3E10DB84C2F3AAB24687 "单击放大")

   |项目信息|描述|
   |:-----|:---------------------------------------------------------------------------------------------------------------------------------------------|
   |App ID|可通过在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)上，可以通过"开发者管理"左侧 > ID、证书和Profile > APP ID，可查询元服务的appid。|
   |项目名|创建的该项目的项目名。|
   |项目路径|创建的项目保存的路径，请确保选择的路径文件夹为空。|
   |设备类型|可选择元服务可运行的设备类型，当前支持运行在手机/平板上。|

   > 说明
   >
   > App ID可以通过[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)查询，但是vscode插件目前不支持元服务生成签名，需要开发者将对应App ID的签名配置到新建项目根路径下的build-profile.json5文件signingConfigs字段中。其中签名配置可以使用DevEco Studio项目自动生成或者已有的签名。
   >
   > 例如：
   >
   > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/09XLewbIQdWyGwk6f8R8vg/zh-cn_image_0000002839205535.gif?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=191574ADC048F9126E5D92E9434C1DA6B8091E04BCB079E2669A6B134AF02FA8 "单击放大")

### 导入ASCF项目

1. 点击打开ASCF项目按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/6PpAcailS7us9UP-oTTYTw/zh-cn_image_0000002811005632.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAEB5579DD821E572A8333841C14337702D556E0AC072A9227106B028864FC5B)
2. 通过历史记录右键点击导入ASCF项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/HuXIvr7vRcSd2_PhZBr1qQ/zh-cn_image_0000002811165602.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D56FDDB311AB61C2F06EC3698125B478658BFBB53D44C00B0D17DCE5C9269D9)

## 转换小程序项目为ASCF项目

1. 打开新建的ASCF项目，删除其中的ascf/ascf_src目录。

2. 点击转换按钮，选择小程序项目(微信小程序/支付宝小程序)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/sY-s_IsSRLaLELxNgMkWww/zh-cn_image_0000002839125519.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3389A4D2970656C06CC5D00DCEA34FA9628B3A4125571E3BB02CFE9E7831909)

   转换成功后，可通过右下角打开转换报告查看转换信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/3J6nX1d4Rv2m3MHHz8gyiw/zh-cn_image_0000002839205537.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FF006C2761FEE0589E6011FB94E67BFE535CF180D41EAC9E69B43CCF154BA75)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/UcZRPgOvR5abE-O5hZ5SPw/zh-cn_image_0000002811005634.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=11B288B6EFE30390E3F2726E52205359AB3887BA4B06F24209E0E3B188A8AF9E "单击放大")

## 开发指导

在开发过程中，ASCF开发助手支持以下特性，能够帮助开发者更便捷、高效地开发元服务。

* ASCF开发助手支持一键创建页面、组件。

  通过在目录文件下右键，选择一键创建页面，即可快速生成页面所需的文件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/x3zHM289Rhe-bAtIiTzgcw/zh-cn_image_0000002811165604.gif?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=74CB73F45C52D7CAD6619CC50BFE4C835A38C52FE8CBF1194782D48D87867ACB "单击放大")
* 智能联想，接口补全。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/-SCQXjQdSf-JbwNOQJv3wQ/zh-cn_image_0000002839125521.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B781F29260FCD5CD9C8D8BB8951FE62A2DAA0CB5E15C55E70A1C127E0EAD135 "单击放大")
* 代码高亮，组件属性自动补全。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/iz6ddrRBSySUqk8M744bEQ/zh-cn_image_0000002839205539.gif?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=41359D05E92A8AFDCF9467380DD80AD6DD2E6DBA4C950733E69B60F3896B36C2 "单击放大")
* 一键生成元服务图标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/wmPHBAGRSD29vobmYKBe8Q/zh-cn_image_0000002811005636.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=66F73A1BCA8BDCA5A04902DCBB51BB9CEBD82DD82911F004AD90575A8A171A42)

  详细请参考[元服务图标生成工具](#元服务图标生成工具)。

### 支持TypeScript

从ASCF Toolkit 1.0.19版本开始，支持TypeScript：

* 可以使用.ts文件开发页面、组件和工具模块，编译时自动处理TypeScript语法。
* 引用文件时可以不写扩展名，工具链会优先查找.ts，不存在时回退.js。

旧项目需要在vscode执行init typings command,更新tsconfig.json配置文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/S8OVmoVeRG2K0AJ3tzIXHg/zh-cn_image_0000002811165606.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=A08BAD5BB722FED362D61F04E403EDB6493E6927D4EE0C22A2C9122CE036D38C)

从ASCF助手1.0.12版本开始创建的新项目自动支持，无需额外配置。
> 说明
>
> 建议tsconfig.json保持target为es5，以兼容运行时的对象绑定与事件处理。
>
> 建议tsconfig.json保留types配置，确保ASCF API类型提示生效。

### 支持Eslint

在ascf/ascf_src使用如下命令安装Eslint依赖

```bash
npm i -D @atomicservice/eslint-config-ascf
```

在ascf/ascf_src目录下创建 eslint.config.mjs 使用方法如下：

```js
import ascf from '@atomicservice/eslint-config-ascf';

export default ascf;
```

或者可使用 eslint.config.js 使用方法如下：：

```js
const ascf = require('@atomicservice/eslint-config-ascf');
module.exports = ascf;
```

eslint插件内置了推荐的JS和TS检查规则，无需再额外引入核心规则包。可在自身配置中覆盖规则，例如：

```js
  import ascf from '@atomicservice/eslint-config-ascf';

  export default [
    ...ascf,
    {
      rules: {
        'no-console': 'off',
        'no-unused-vars': 'warn'
      }
    }
  ];
```

详细参考[eslint-config-ascf使用文档](https://www.npmjs.com/package/@atomicservice/eslint-config-ascf)

## 编译元服务

可以点击VSCode下方运行按钮，编译元服务。如果已连接设备，会自动在已选择设备上运行元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/Jr9-Yg3dSpy9IpMCA03sPw/zh-cn_image_0000002839125523.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB8E0277F07600498863A878828208B9E05C8D00F7CD7B6CC2AC7ADA5654404F "单击放大")

启动构建后，会自动打开ASCF Assistant运行日志面板，可以点击旁边齿轮按钮进行日志级别查看。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/k6oQnDKTRQGWMaWdO7W2Rw/zh-cn_image_0000002839205541.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7FB3900089750C44F5DDD9D0671FFF5A14C37F82BD4B5A1A67C806F11A41B82 "单击放大")
> 说明
>
> ASCF助手1.0.8及以上版本，支持HarmonyOS 4及以下设备上投屏功能，启动运行阶段自动开启投屏显示。
>
> 1. Mac OSX系统暂不支持投屏。
>
> 2. 需要关闭运行时启动投屏功能，可以在setting > Ascf-plugin: Run And Start Screen Casting配置取消勾选即可。

## 功能按钮介绍

除了编译运行按钮之外，ASCF助手还提供了常用的功能按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/IhcNPemvR6ecI3gnHE6Keg/zh-cn_image_0000002811005638.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAD48B23B6C079BF2A9A7C4315539181982F553C87925A3FC4744964FA465F26 "单击放大")

### 选择设备

开发者可以点击"选择设备"（[功能按钮介绍](#功能按钮介绍)图中的标注①），选择已连接在电脑的设备。如果连接设备发生变化，需要重新选择。开发者可以点击"选择设备"（[功能按钮介绍](#功能按钮介绍)图中的标注①），选择已连接在电脑的设备。如果连接设备发生变化，需要重新选择。支持HarmonyOS 4及以下设备、HarmonyOS 5.0及以上设备上调试运行。在设备选择列表会展示设备名称和系统版本，选择对应的设备进行调试运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/i6UT4J1GQqyTEHGaMPIBLg/zh-cn_image_0000002811165608.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A1CC4E7FFCC8E26971B923F6A6DF535B7304996E0740FB76B9BFACA915CDCC7 "单击放大")
> 注意
>
> 切换连接设备后，需要在运行之前点击"选择设备"按钮切换设备。

### 切换编译环境

开发者可以点击"编译环境"（[功能按钮介绍](#功能按钮介绍)图中的标注②），切换编译环境。

支持调试/发布编译环境。

* 调试环境下使用调试编译，默认不分包，有sourceMap，支持调试。

* 发布环境下使用发布编译环境，将会对代码进行压缩混淆打包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/7yErvxtzQb6FECFVKUgV_A/zh-cn_image_0000002839125525.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9A8ED23CE4DD261D899EC51A71CB58BCC360601ED9BEB285AB3EA3ABE07849D "单击放大")

选择HarmonyOS 4及以下设备，元服务有以下产物：

* 选择编译环境：调试，不分包，产物为entry\build\default\outputs\default\entry-default-signed.hap；

* 选择编译环境：调试，分包，在ascf\ascf_src目录添加ascf.config.json文件并配置{ "disableSubpackages": false }，产物为ascf\build\name-default.zip；

* 选择编译环境：发布，产物为build\outputs\default\name-default-signed.app。

在HarmonyOS 4及以下系统设备上，需要[下载安装快应用加载器](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/faqs-quickapp-loader-manual-installation)调试运行元服务，可使用adb命令在快应用加载器上运行上述产物。

通过服务器的方式：在上述产物目录下启动服务器，${appid}替换为自己的appid，${app}替换为产物名。

```bash
http-server -p 3000
adb reverse tcp:3000 tcp:3000
adb shell am start -a android.intent.action.VIEW -d hap://app/com.atomicservice.${appid} -p com.huawei.fastapp.dev --es pkgUrl http://127.0.0.1:3000/${app}
```

通过本地推包的方式：path/to/app替换为上述产物的路径，${appid}替换为自己的appid，${app}替换为产物名。

```bash
adb push path/to/app /data/local/tmp/
adb shell am start -a android.intent.action.VIEW -d hap://app/com.atomicservice.${appid} -p com.huawei.fastapp.dev --es pkgUrl file:///data/local/tmp/${app}
```

### 热加载开关

开发者可以点击"热加载"（[功能按钮介绍](#功能按钮介绍)图中的标注③），选择是否开启热加载编译运行。点击运行按钮，即可启动热加载编译运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/-EwPn9PXQ0CmaDPrduB4xw/zh-cn_image_0000002839205543.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=467B6ECD289A08CC9AD3B3DA2BEFB7679ED8737BFC36FF1D424072186C79A18B "单击放大")
> 注意
>
> HarmonyOS 4及以下设备暂不支持热加载。

### 打开日志

开发者可以点击"打开日志"（[功能按钮介绍](#功能按钮介绍)图中的标注④），开发者可通过日志级别和搜索关键词来筛选日志信息，还可以使用日志导出、折行显示、清空窗口日志等功能。设备连接电脑后可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/KqR7lITBS_G4Br65xZ1NWw/zh-cn_image_0000002811005640.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=C75DE244B0C7903538A4A2D501B0AD7AF8F8DF3F50FF0A81EDD47D51B5DCAD87)启动日志功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/e0Y7B2KxR6SlngPAe8oXNQ/zh-cn_image_0000002811165610.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=A84E496508331D5A887522ABB31A5C41B187BF5D38CEB2EA31CF765FFC6ED053 "单击放大")

设备连接电脑，启动了ASCF元服务后，可以启动HiLog日志功能，查看对应级别日志。

HiLog日志窗口各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/KHoqmC6FRy2yJS7I4jKcVg/zh-cn_image_0000002839125527.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=C39919F3DBB02449AD4CDB47B0B8B8FD322AE7C45CC8927D04D50AA8DB644E88)单击该按钮可开启日志进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/4MgUhBqwT2WI3r_jyGsxig/zh-cn_image_0000002839205545.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=5288A8DA2DB1268775FBDBE7C38E374FDB3C14F10E41E211A93FF94B7FBB0B7A)单击该按钮可暂停日志输出。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/Vj_8zj2CRweTneHXyz0zMw/zh-cn_image_0000002811005642.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BD4293E3ABD528D981E58BDA60FD09FEC6D0509E1F1F8A974F836D7EEA96D09)单击该按钮可恢复日志输出。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/evLS_48WQ6CK0i4Bi1t6Mw/zh-cn_image_0000002811165612.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DF744BAACA2378A09BE4DDDE68C71ED90FEC23C7E82A776B85736EE22707C25)单击该按钮可以保存日志缓存到指定文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/Ef8PaeWCRfCIvkd5tQRg7Q/zh-cn_image_0000002839125529.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=00A7323AEA850E55D12552FD5DD98AAB5F45A4E13D1944B3916353F30C43DBAE)单击该按钮可以日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/v0kt492iSiy8RY1RuPlq4g/zh-cn_image_0000002839205547.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=C316395F0FDE7D3F9DC9585C8E69DC26C2BE900D255AACFDE47F7E8F3232627A)单击该按钮可退出日志进程。

### 按运行中的元服务包名过滤日志

HarmonyOS 5.0及以上设备默认会根据项目的bundleName查询运行中的元服务的进程，查看该进程的日志。如果没有匹配到进程，自动选择"不限制"。如果需要查看启动日志需要先根据"不限制"启动日志，然后再运行元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/e_w5DrqJS8CVGiOcGN9h7w/zh-cn_image_0000002811005644.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E8C8EE0091E87700D099DD804DCB35C89CFF87500D6BE2AD2101B8C5E6DFD4F "单击放大")

HarmonyOS 4及以下设备默认会查询运行中的元服务的进程，查看该进程的日志。如果没有匹配到进程，自动选择"不限制"。如果需要查看启动日志需要先根据"不限制"启动日志，然后再运行兼容版元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/JFhg8G7fRY23mAwmTPN5ng/zh-cn_image_0000002811165614.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E3365E4C7427C1FB692B4B485C1BBE3BA44646BE5C7589F0875CB3417209D02 "单击放大")

### 按关键字过滤日志

支持输入关键字过滤日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/wUoLf3bzThe0ycEU79f3Zg/zh-cn_image_0000002839125531.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=2736343AA0AF3A782EE59DF53E7664265A6498073EDB3E8F3EE8A29A48275651 "单击放大")

### 按日志级别过滤日志

支持下拉筛选查看不同级别的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/ypnixJS8S4mVEVdT7Js9xw/zh-cn_image_0000002839205549.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE46790763F074086F3C56BF37BF2AF3106B0AC34611CD091457A5A7FF374AE6 "单击放大")

### 按domain过滤日志

支持按domain查看日志。默认为0x006F（表示开发者元服务打印的业务日志）。配置空打印所有日志。支持多个逗号分隔（如：0x006F,0x8BF2）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/qwxlMqHhRgSstvOdf3WcJA/zh-cn_image_0000002811005646.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=E208F7721D1E6EADF0DE5863510C67782C9390DD61206A8F00C9831879160631 "单击放大")

### 缓存最大日志数量

默认内存缓存日志最大数量为5000。可以按需配置为更大值。
> 注意
>
> * 较多日志数量可能会影响性能，请勿配置太大的值。
>
> * 修改完之后需要重启日志进程才可生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/Y9EkTf_tS0S5NmFlsoLymA/zh-cn_image_0000002811165616.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=F315189D21F9BE3861EDCCEAC6EBE7BF051636A39405CD664EDCFE82E233F4E4 "单击放大")

### debug调试

开发者可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/GZ6vq9S4TpWdZyOuq22hwQ/zh-cn_image_0000002839125533.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B71DFCEE6E83C7F1E13A4D2E0DA82B000FEE640D310810ABBA95D17C248FDEE)，选择是否开启调试。点击调试按钮，即可启动debug调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/IYOVi-I0R121VE0Ngl-DTQ/zh-cn_image_0000002839205551.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=891FA692E6560AEB1EAEDE7D4B3C6FA3A568F5CE1C35B74EC1CB3157DBFE613C "单击放大")

详细请参考[ASCF助手调试](https://developer.huawei.com/consumer/cn/doc/atomic-guides/debug-ascf-code#ascf助手调试)。

## 元服务图标生成工具

元服务图标生成工具分为两部分：IDE工具和SDK。

**IDE工具**

和DevEco Studio中[生成元服务图标](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-service-icon-generation)的方式类似，在ASCF助手中开发也可以直接生成元服务图标。
> 说明
>
> ASCF助手1.0.5及以上版本支持使用元服务图标生成工具。

1. 在安装ASCF助手并打开ASCF项目之后，在项目中右键任意文件夹，点击"生成元服务图标"即可打开元服务图标生成工具，如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/Kjcbv35JSN2PnP8KEE2GDg/zh-cn_image_0000002811005648.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF49DAA54381E727CCE9C850F5FADE4C55FA551384512738C74F3330598BB957 "单击放大")
2. 打开元服务图标生成工具之后，按照提示，点击选择一张图片。图片具体格式参考：[元服务图标设计规范](https://developer.huawei.com/consumer/cn/doc/design-guides/ux-guidelines-overview-0000001900384976)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/RP3kjQBdQUSjbwb3-9aKQg/zh-cn_image_0000002811165618.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CB17CB6E89D641F69C5B76A705953B1ABB4DE0934797A035870FA63A728AC98 "单击放大")
3. 选择外圈颜色，点击按钮即可生成元服务图标。

**SDK**

为了满足服务商使用场景，ASCF提供了SDK版本，帮助服务商集成元服务图标生成能力。

1. 在前端项目中安装SDK。

   ```shell
   npm install @atomicservice/as-icon-generator
   ```

2. 使用SDK。

   ```js
   import { AsIconGenerator } from '@atomicservice/as-icon-generator';
   // 注意：srcImg既可以是url也可以为image对象
   const img = new Image();
   img.src = 'src/assets/test.jpg';
   const asIconGenerator = new AsIconGenerator({ srcImg: img });
   // 获取颜色
   const colors = await asIconGenerator.getColors();
   // 注意：需要界面中展示出来所有可选的颜色，方便用户能够根据颜色来选择合适的颜色
   asIconGenerator.setColor(colors[0]);
   // 生成图片， agc: true 表示同时生成agc中使用的图标
   const result = await asIconGenerator.generate({ agc: true });
   // result.outputImage
   // result.agcImage
   ```

> 说明
>
> 如果选择的图片存在跨域的问题，由源图片的服务器配置支持跨域。

## 开发者主页

开发者主页在ASCF项目中的默认效果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/WAomBY3dSDaIUuDwnhaU_g/zh-cn_image_0000002839125535.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=988094296F72D9F5FF9FE9B6E95426B8301A899C55386CEA792A80491E37C764 "单击放大")

当未打开ASCF项目时，点击元服务图标，如下图所示。点击图标可以新建、导入ASCF项目或者将小程序项目转换为ASCF项目。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/_GDnSC8FQtquA8m1fDK5Rg/zh-cn_image_0000002839205553.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=86D8F02DC1ED08BB98411EDE3EE5624FF335FF668BDC18AE8CA065B6DA25CE18 "单击放大")

**元服务基础信息**

元服务基础信息模块有：元服务图标、AppName、AppID、签名配置、运行时版本五个部分。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/e5uQjfXXTgqriwU4vLAD0g/zh-cn_image_0000002811005650.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=78B790F05476BB8BB4B4239D13B8A9CE8ACAF0500A68A2A0751730591B577B4C "单击放大")

1. 元服务图标

   开发者主页左上角图标即为当前元服务项目的图标，点击开发者主页左上角的图标，即可打开[元服务图标生成工具](#元服务图标生成工具)。点击元服务图标生成工具界面以外的地方或者点击工具界面下方的"关闭"按钮，可以关闭该工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/KsMQUpb7S6uhNeU7t1_8_A/zh-cn_image_0000002811165620.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=A04BD6CD01C046EFEB4B2BDBF5FBD0E634DD105626188279525E98902D2D995C "单击放大")
2. 元服务名称

   AppName即为当前元服务项目的名称，点击"编辑名称"按钮，在弹出的对话框中可以修改元服务名称，之后点击保存即可修改元服务名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/ZsSRUOqdT5qQIjQq5BRnQg/zh-cn_image_0000002839125537.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D24579987969B203BE6D62AB94A9F15F69E79F1EA4B460526E0247BD72F78CC "单击放大")
3. AppID

   当前元服务项目的AppID。
4. 元服务签名配置

   显示当前元服务项目是否配置debug或者release签名。
   > 说明
   >
   > 根据元服务项目根路径下的build-profile.json5的signingConfigs字段来显示签名是否配置，不支持开发者自定义的targets签名配置。

   点击"参考"，即可打开签名配置参考文档。点击"配置"，会打开build-profile.json5文件，开发者修改signingConfigs字段保存之后，开发者主页会自动刷新签名配置状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/dINO8eOOTYKD2BLtkgsRcg/zh-cn_image_0000002839205555.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=B117309999F48BA70463E32AD5AD0183D000C0AA780C54699EFD20EA86DDD21C "单击放大")
5. 运行时版本

   显示当前项目运行时版本。

**快捷操作**

1. 权限配置

   点击"权限配置"，即可打开权限配置窗口。
   > 说明
   >
   > 修改、申请权限弹窗中的申请原因和调用时机都不是必填项，具体使用参考：[声明权限-申请应用权限-应用权限管控-程序访问控制-安全-系统 - 华为HarmonyOS开发者](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/PaNBeyV5SienevnjNG9nCA/zh-cn_image_0000002811005652.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=B277AA251F1C261717DDC5510491470ADC2A32FC5A22CCE0ADA4862484571F27 "单击放大")

   勾选下方"未获取权限"列表中的权限，然后点击"申请权限"按钮，在弹出的界面中输入申请原因和调用时机，点击"保存"按钮后即可添加权限申请配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/enuIFJ3mQkW2ZjSDiXGsfg/zh-cn_image_0000002811165622.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B071FCE0DEFEA2C9863523F698A179DC077081A0C7EB8396E230A1DEFCC3208 "单击放大")

   勾选上方"已获取权限"列表中的权限，然后点击"修改权限"按钮，在弹出的界面中修改申请原因和调用时机，点击"保存"按钮后即可修改权限申请配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/MHnnHg3aSzmfdqaX686piQ/zh-cn_image_0000002839125539.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6CC43245C6DF70F68141BB53C402865F53798F29CFD54ED977F798B3D0249BA "单击放大")

   在勾选权限之后，点击"删除权限"，可以删除不要的权限配置信息

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/ZipKGeBIQ0SO6RIJXahJgA/zh-cn_image_0000002839205557.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ADA10C29C58E3E76AF7A3426639C891328A1C679A0240ACC5F5E9022B4E3DA9 "单击放大")
2. 分析包大小

   > 说明
   >
   > 使用分析包大小功能之前，请确保项目是可以正常编译的。

   点击"分析包大小"按钮，即可开始对当前项目的包进行多种维度的分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/K3L2KPikTF-vvWs_HZ8qIg/zh-cn_image_0000002811005654.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=462907DAC07562EFA15A4CFA4662F05B931DD9F524895392CBCBD83D197E7024 "单击放大")

   点击"关闭服务"，即可关闭包大小分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/L4rLpGqKS6KNxDBndpHKHg/zh-cn_image_0000002811165624.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=5170C3F3CFAF139C99E7BAAAEE073EFF5F12B0F195C9E65603E3CC95F3050004 "单击放大")

**基础配置**

1. 元服务域名管理

   点击"编辑域名"按钮，会在浏览器跳转打开华为开发者官网[配置服务器域名](https://developer.huawei.com/consumer/cn/doc/atomic-guides/agc-help-harmonyos-server-domain)指南页面，方便查看配置指南文档。
2. 开发能力

   点击"前往配置"按钮，会在浏览器跳转打开华为开发者官网[为HarmonyOS应用开启华为开放能力](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-create-app-0000002247955506#section1817619495251)指南页面，方便查看配置指南文档。

**资源中心**

点击"开发者文档"、"接口文档"、"服务商文档"、"鸿蒙小助手"、"元服务社区"这几个按钮，将在浏览器打开华为开发者官网相应的指导文档，方便查看相应的指导文档。

## VSCode顶部搜索框命令

如图所示，可以执行ASCF相关的命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/gLMnD282QUGTgtsEkXpErg/zh-cn_image_0000002839125541.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD0CCA46C1F3693D1628709AD2110E6CF2740FD5F7EA0F2AB2D96AB5F1CDB3F6 "单击放大")

### 插件内置命令

|ID|标题|描述|
|:---------------------------------|:-------------------------|:----------|
|ascf-plugin.addProject|Create ASCF Project|创建ASCF项目|
|ascf-plugin.ascfBuild|Build ASCF|构建ASCF|
|ascf-plugin.ascfBuild.clean|Clean|清除|
|ascf-plugin.ascfBuild.install|Install dependencies|安装依赖|
|ascf-plugin.ascfBuild.stop|Stop build ASCF|停止构建|
|ascf-plugin.ascfBuild.sync|Sync|同步|
|ascf-plugin.ascfBuildAndDebug|Build and debug ASCF|构建并调试ASCF|
|ascf-plugin.ascfBuildAndDebug.stop|Stop build ASCF|停止构建|
|ascf-plugin.ascfBuildApp|Build ASCF App|构建ASCF App|
|ascf-plugin.ascfDebugger.start|Start Debugger|启动调试|
|ascf-plugin.ascfDebugger.stop|Stop Debugger|关闭调试|
|ascf-plugin.chooseDevice|Choose device|选择设备|
|ascf-plugin.createAscfComponent|New ASCF Component|创建ASCF组件|
|ascf-plugin.createAscfPage|New ASCF Page|创建ASCF页面|
|ascf-plugin.createServiceWidget|New ASCF Service Widget|创建ASCF服务卡片|
|ascf-plugin.deleteRecentProject|Remove recent ASCF project|移除最近的ASCF项目|
|ascf-plugin.hilog|Hilog|Hilog|
|ascf-plugin.hilog.stop|Stop Hilog|停止Hilog|
|ascf-plugin.importProject|Import miniprogram|转换小程序资源|
|ascf-plugin.initTypings|Init typings|初始化typings|
|ascf-plugin.openProject|Open ASCF project|导入ASCF项目|
|ascf-plugin.openSelectProject|Open ASCF project|导入ASCF项目|
|ascf-plugin.showConvertReport|Show convert report|显示转换报告|
|ascf-plugin.startAbility|Start ability|启动|
|ascf-plugin.startScreenCast|Start ScreenCast|启动投屏|

## 插件配置

ASCF助手插件支持设置运行配置，可通过VSCode左下角齿轮按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/emIa9D7oQx2pB0RXYf5H1w/zh-cn_image_0000002839205559.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2A12F278B7FE12DB0022455184505E86D5C758C6E111193F4FD6BD3ABDB6299)打开"管理"菜单 -> 选择"设置" -> 在搜索设置中输入ascf-plugin，可设置ASCF助手插件的行为。

|ID|描述|默认值|
|:-------------------------|:-----------|:-------|
|ascf-plugin.devecoSdkHome|DEVECO SDK位置|""|
|ascf-plugin.forceNewWindow|以新窗口打开新建项目|false|
|ascf-plugin.hilogDomains|Hilog关键字|"0x006F"|

如何配置插件请参考：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/gQCD3UR8ThORa-CTJJY2VQ/zh-cn_image_0000002811005656.gif?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=38C1ADD10637BF92BAA82A1DB8FB69EBFEEC0F4B44EFFA212E8DFFB928788435 "单击放大")

