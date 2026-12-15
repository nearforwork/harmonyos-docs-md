# 使用ASCF助手开发

为了方便使用VSCode的开发者，ASCF团队开发并维护了VSCode插件------[ASCF开发助手](https://marketplace.visualstudio.com/items?itemName=atomicservice.ascf-plugin-vscode)，提供了一键式项目创建快速转换及调试功能，帮助开发者开发元服务。
> 说明
>
> 在使用VSCode插件前，需要先安装DevEco Studio并配置好环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/-fRmlKOoSK2KywyO2cGauA/zh-cn_image_0000002807143198.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=66F5BC4C55BCAD6710A604581CFD946D38DCA2E02E2520FAFF9C3A42600339FA "单击放大")

## 安装使用

在VSCode中，点击"扩展"在应用商店搜索"ASCF Assistant"并选择安装，在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/qEfcFBa8RMy-6dCOZyFTUw/zh-cn_image_0000002807303132.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2015756754AEA404403F3228AC22AD8A05E4EBB08752AF37710775C151658CF4)即安装成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/j0w-X6wzQramY-JtLyiDXg/zh-cn_image_0000002807143182.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A01AD25C1EE2F5901150A25AC0D137CA8B87D59DA785E24DFA330F394684A84)

点击元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/mLZCve9iQ1qtNSqhKESodQ/zh-cn_image_0000002835422863.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=02003E5CD02CE2D0B421FA2E7F0E8D40071B938A34D99472F2FB93600D10A838)即可使用ASCF助手开发。
> 说明
>
> ASCF助手1.0.7版本新增开发者主页功能，点击元服务图标点击元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/Awi3W9MzR5mgy-cVB-8IGw/zh-cn_image_0000002835582845.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE21A48AB536C78062B439830D2B17795AA4396D29AB34E2741B1D3D9458500F "单击放大")可打开开发者主页，方便开发者开发元服务。详细请参考[开发者主页](#开发者主页)。

## 新建/导入项目

### 新建项目

1. 点击新建项目按钮，打开新建项目页。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/a5m5oLhYSN-maCD_fqsoZQ/zh-cn_image_0000002807143200.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EA01F2E09CF48FD156D70938290CE7D0FB4BEB19CB76555089D9C066AEDBCD9)
2. 按提示配置项目信息并创建项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/2Sw27VoMS7GszBXNMrfNJw/zh-cn_image_0000002807303134.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DEAC0603E14A43E8CC18CD35B7A3E55F8669BD0E59D70E4F3C02D0435F38F71)
3. 可以通过切换左侧的模板类型为行业模板，自行选择对应的行业模板进行体验开发。当前已提供教育、电商、新闻、阅读和外卖模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/IG5oMMpORzKcuaiSkm852A/zh-cn_image_0000002835422865.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9272D86D6E3C01DDA70A391E4182C89CC9C85A89DB676607DA1ADA177D29368C)
4. 填写项目配置相关信息，点击完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/bBeuHpKGTN24oA_c-U8dhA/zh-cn_image_0000002835582847.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=932B2EEBF4105019A8318CF1B192C8AB472C1814CE0650478C327CBF658D5CCB "单击放大")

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
   > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/wxMXU2GNT1m7vyEd-mTMqw/zh-cn_image_0000002807143202.gif?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=283230E94E94EA2C8AD5E73178E46444EA42F1F53AF6020D1F8C03F970C3AEDC "单击放大")

### 导入ASCF项目

1. 点击打开ASCF项目按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/39SL1rsAQ2qlvAVUb-AvMg/zh-cn_image_0000002807303136.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CD550167A6588914E9C6E1A5112478D41122C21DDC4E7A0C1D70E2DE53C9FDE)
2. 通过历史记录右键点击导入ASCF项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/SBSe0GgzQXWNmqKbCoxIUg/zh-cn_image_0000002835422867.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F2ED0D1D890629153329613CA5490B830F751B2FB89DB432F0E1AD65C2CCEE1)

## 转换小程序项目为ASCF项目

1. 打开新建的ASCF项目，删除其中的ascf/ascf_src目录。

2. 点击转换按钮，选择小程序项目(微信小程序/支付宝小程序)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/dDgfTOL7RcyNvIx_Q1_XJA/zh-cn_image_0000002835582849.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DEDCB848E6B2EF7FF33CE085DA705F44D21880BC0956FBF05683AA130B7F0DB)

   转换成功后，可通过右下角打开转换报告查看转换信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/vRkMPsKeQaS_nUg-lNHr6Q/zh-cn_image_0000002807143204.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8C29A9AC314DBAF7595FA5C5543EFA0555F91A16C72FF2FCF79A2CD744ACECD)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/J1pxKs-RQ7CpqbTgRqT2xg/zh-cn_image_0000002807303138.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=66B781F3645BDDC885646C7CEB69171BE8FAB4A94791A08C51DDF76FAC29E225 "单击放大")

## 开发指导

在开发过程中，ASCF开发助手支持以下特性，能够帮助开发者更便捷、高效地开发元服务。

* ASCF开发助手支持一键创建页面、组件。

  通过在目录文件下右键，选择一键创建页面，即可快速生成页面所需的文件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/AQQH8E-GQU2ekMQI8IN1kg/zh-cn_image_0000002835422869.gif?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=18C287046807E3EDAF3CAC35D7E84D8F87021DE6C2206656A3DFDBEEBF41074F "单击放大")
* 智能联想，接口补全。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/LzcaezGcREWbJfmswIXmXA/zh-cn_image_0000002835582851.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=97E719B3C28027C902DEA812CD601C29D4A9715B88C256335CD8B3DFE568CD77 "单击放大")
* 代码高亮，组件属性自动补全。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/6w1xpJ41QBm1pIyphewQ2w/zh-cn_image_0000002807143206.gif?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E757C98BD1D43EE3767C07D83D39E87B49807138A866B5E56494928E40F87B5 "单击放大")
* 一键生成元服务图标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/K9RG6ROASo2k_7ERdDdvRQ/zh-cn_image_0000002807303140.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=59550B3E5BFDFCAD9AB186D5A3DDEB80D8E0C11CDF6E1D10899BC9DC22121D8B)

  详细请参考[元服务图标生成工具](#元服务图标生成工具)。

## 编译元服务

可以点击VSCode下方运行按钮，编译元服务。如果已连接设备，会自动在已选择设备上运行元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/QDYzScqKT_WSgydbP5_wkQ/zh-cn_image_0000002835422871.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5BE9D0F9F07A4B0326EB79A4948E5B16FAA230FDC4642D79C3DBCFD152AC6EA "单击放大")

启动构建后，会自动打开ASCF Assistant运行日志面板，可以点击旁边齿轮按钮进行日志级别查看。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/yLed5oK5RF-eKpwarqdJjQ/zh-cn_image_0000002835582853.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3326682182CDEDF472B7F3B8276D3DB1ADED6673CFC63FA90310BDA0FE4BEC9C "单击放大")
> 说明
>
> ASCF助手1.0.8及以上版本，支持HarmonyOS 4及以下设备上投屏功能，启动运行阶段自动开启投屏显示。
>
> 1、Mac OSX系统暂不支持投屏。
>
> 2、需要关闭运行时启动投屏功能，可以在setting > Ascf-plugin: Run And Start Screen Casting配置取消勾选即可。

## 功能按钮介绍

除了编译运行按钮之外，ASCF助手还提供了常用的功能按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/g_s1FeLpT6SqMFLT1TQIQQ/zh-cn_image_0000002807143208.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE445AB2DF56A54FAB50FCBB93A8202AA57C90AEECCAD4BDDF7EE254CDA9CF40 "单击放大")

### 选择设备

开发者可以点击"选择设备"（[功能按钮介绍](#功能按钮介绍)图中的标注①），选择已连接在电脑的设备。如果连接设备发生变化，需要重新选择。开发者可以点击"选择设备"（[功能按钮介绍](#功能按钮介绍)图中的标注①），选择已连接在电脑的设备。如果连接设备发生变化，需要重新选择。支持HarmonyOS 4及以下设备、HarmonyOS 5.0及以上设备上调试运行。在设备选择列表会展示设备名称和系统版本，选择对应的设备进行调试运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/v53JpZclTo6TqEEkpkbEHA/zh-cn_image_0000002807303142.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C337D9CF910B607C01564880349DE9238D68AA016B99D5C5A3D3E01CC6C0D2D "单击放大")
> 注意
>
> 切换连接设备后，需要在运行之前点击"选择设备"按钮切换设备。

### 切换编译环境

开发者可以点击"编译环境"（[功能按钮介绍](#功能按钮介绍)图中的标注②），切换编译环境。

支持调试/发布编译环境。

* 调试环境下使用调试编译，默认不分包，有sourceMap，支持调试。

* 发布环境下使用发布编译环境，将会对代码进行压缩混淆打包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/reI12obTRculbik9Jc7bXQ/zh-cn_image_0000002835422873.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F17A42F1F36D9D6B605ECBB0BAFB9045641BB27D8C8C4403B6537D79AFBA3251 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/uxjSZRKtSLqOVym0qCw9OQ/zh-cn_image_0000002835582855.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C3D4038B4773F6AF06951DC390A595F7F92054566058CEDF1D727E4C16AE3D3 "单击放大")
> 注意
>
> HarmonyOS 4及以下设备暂不支持热加载。

### 打开日志

开发者可以点击"打开日志"（[功能按钮介绍](#功能按钮介绍)图中的标注④），开发者可通过日志级别和搜索关键词来筛选日志信息，还可以使用日志导出、折行显示、清空窗口日志等功能。设备连接电脑后可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/9x0dzMfITeSoflzaU3lvqA/zh-cn_image_0000002807143210.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=06CD2E90FBC68C11DF6592F68894F2DB909B4958515BCD861A48465DEC6365DB)启动日志功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/V6T2n-_DTmuCvCIkYEolZA/zh-cn_image_0000002807303144.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=5818FD2BEAAE64499035E4E415D5244AFFE42191F48E90A6C3905DEB541C31F3 "单击放大")

设备连接电脑，启动了ASCF元服务后，可以启动HiLog日志功能，查看对应级别日志。

HiLog日志窗口各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/0rDm7BBGRQCqWVxy75laig/zh-cn_image_0000002835422875.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=869C6C9A9923C3C8292624CC05BD7C4D928832A3BD1365441F76ED1BCAD42699)单击该按钮可开启日志进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/s_m-lv-jR_y8XGYVS6kRJA/zh-cn_image_0000002835582857.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=038B3A9CB4330C770D6E515B82416002D0ED8C4B2DBBD32D7A09C13686F0D362)单击该按钮可暂停日志输出。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/gnaTbGNqSC-qFbarAvFD0g/zh-cn_image_0000002807143212.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9B85D274266DCA30057DCC60410CB67D05EC80522A1005F77EF38BD673A4C96)单击该按钮可恢复日志输出。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/lcqNR2S4R1CN_DdKMtvQCQ/zh-cn_image_0000002807303146.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E83A9E3FA702D976942847D7F354E90214B5B7F55649A896D29059C39FA4472)单击该按钮可以保存日志缓存到指定文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/VwQ_vniiTdiCR-76yNPxQQ/zh-cn_image_0000002835422877.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=310B50EC2EC1F2B6CF8015C25083FB461683F0F19EA7C0719F599EFC862FFECF)单击该按钮可以日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/rFmeHkHLTA6bwKoAAUWh1Q/zh-cn_image_0000002835582859.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=758EBE5BC53CBF1FEAF6E714861F1569422E7E849DA8032E0877E9E4047BC4C2)单击该按钮可退出日志进程。

### 按运行中的元服务包名过滤日志

HarmonyOS 5.0及以上设备默认会根据项目的bundleName查询运行中的元服务的进程，查看该进程的日志。如果没有匹配到进程，自动选择"不限制"。如果需要查看启动日志需要先根据"不限制"启动日志，然后再运行元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/R62CgapsQdmevWgEJ9l5Zw/zh-cn_image_0000002807143214.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=18541BC177BAB276382AB869DB362DA9A621CCF63774B60DB96BDB66D2E001F3 "单击放大")

HarmonyOS 4及以下设备默认会查询运行中的元服务的进程，查看该进程的日志。如果没有匹配到进程，自动选择"不限制"。如果需要查看启动日志需要先根据"不限制"启动日志，然后再运行兼容版元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/_P0Iie0zQsuQIzGcRxu6Pw/zh-cn_image_0000002807303148.jpg?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C6B5C3D729B879F1CE99C8E42DE8114363A32180EE4F09EFB903287C558D9F4 "单击放大")

### 按关键字过滤日志

支持输入关键字过滤日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/fB9iJWfLREqNaAr9cILwhg/zh-cn_image_0000002835422879.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=4006A70A5899BA7B12A19E073CF33BCC7A226032CEE336FC50BD0D24F75AD87F "单击放大")

### 按日志级别过滤日志

支持下拉筛选查看不同级别的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/YNGeA-1pQ7qtxEtf2--I1w/zh-cn_image_0000002835582861.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=76B794BAF3C5BE65E96AE4950CE88AB87F816008813031257DCE28652D719A4B "单击放大")

### 按domain过滤日志

支持按domain查看日志。默认为0x006F（表示开发者元服务打印的业务日志）。配置空打印所有日志。支持多个逗号分隔（如：0x006F,0x8BF2）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/y3uqK5JOT7-NweSzzGxchg/zh-cn_image_0000002807143216.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9504CB03F9B74728D3AE750AC774D53E06393C3C160C89E7A89FFF32DB7E239A "单击放大")

### 缓存最大日志数量

默认内存缓存日志最大数量为5000。可以按需配置为更大值。
> 注意
>
> * 较多日志数量可能会影响性能，请勿配置太大的值。
>
> * 修改完之后需要重启日志进程才可生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/l2uhzAcIQ8GJ1TNRTfIZtg/zh-cn_image_0000002807303150.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE88C404EB0EE84A0F6D1266DE83BF9FDD28DABD4B36A751044C9628483C0F6B "单击放大")

### debug调试

开发者可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/CU64MZkZTQyKYOExx4wjOg/zh-cn_image_0000002835422881.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=469691BD9B63A9ECC74DF6A532D644161CFDF05235D32EAF47409BB8EEDF1057)，选择是否开启调试。点击调试按钮，即可启动debug调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/jNACCfPYR2SXV2ZKyqlbuQ/zh-cn_image_0000002835582863.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB152B3579C5EA712DCB84F77ACE1065458A11B434CD8580517A3008863D2D17 "单击放大")

详细请参考[ASCF助手调试](https://developer.huawei.com/consumer/cn/doc/atomic-guides/debug-ascf-code#ascf助手调试)。

## 元服务图标生成工具

元服务图标生成工具分为两部分：IDE工具和SDK。

**IDE工具**

和DevEco Studio中[生成元服务图标](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-service-icon-generation)的方式类似，在ASCF助手中开发也可以直接生成元服务图标。
> 说明
>
> ASCF助手1.0.5及以上版本支持使用元服务图标生成工具。

1. 在安装ASCF助手并打开ASCF项目之后，在项目中右键任意文件夹，点击"生成元服务图标"即可打开元服务图标生成工具，如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/mj4oNSXYTNCmxGMD0DQlEg/zh-cn_image_0000002807143218.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E3B6047EE4D87BEC801D22699A657A75CC7D8D5EFCD15A8850E0B9CF758AEA1 "单击放大")
2. 打开元服务图标生成工具之后，按照提示，点击选择一张图片。图片具体格式参考：[元服务图标设计规范](https://developer.huawei.com/consumer/cn/doc/design-guides/ux-guidelines-overview-0000001900384976)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/QtSAhlz6ScmQV6lJUSTQ0g/zh-cn_image_0000002807303152.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=E502E09F07237DEDC8CF030C71D0C93BD7B0D7326F202A43FE2D240CA325192D "单击放大")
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/pofwZwJJTzSyWDYAdOehIg/zh-cn_image_0000002835422883.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAD1327334C05E02DD5170F9987317D30011CAC208B65B086C9FE22103DE6945 "单击放大")

当未打开ASCF项目时，点击元服务图标，如下图所示。点击图标可以新建、导入ASCF项目或者将小程序项目转换为ASCF项目。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/GAvvDyD5S9SNcFT9Lvkp8g/zh-cn_image_0000002835582865.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A8D4CB0A5B766AE90AE8CBA6F683E45ECD869655B3D558246DC4C2747F27A6F "单击放大")

**元服务基础信息**

元服务基础信息模块有：元服务图标、AppName、AppID、签名配置、运行时版本五个部分。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/jAdQYLvpTl-nhBzGfEfXeA/zh-cn_image_0000002807143220.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B467346A77E6D18E95DEF9DC695148B2E574A1DB2BD3F5BAFAC999C7139A639 "单击放大")

1. 元服务图标

   开发者主页左上角图标即为当前元服务项目的图标，点击开发者主页左上角的图标，即可打开[元服务图标生成工具](#元服务图标生成工具)。点击元服务图标生成工具界面以外的地方或者点击工具界面下方的"关闭"按钮，可以关闭该工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/yvbA_yx0TxGj9yspMZE1kg/zh-cn_image_0000002807303154.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F123864F38DC5C7ACF0C54ABC3B1147C7078EF43D2C3205AF4F52472CC78F14A "单击放大")
2. 元服务名称

   AppName即为当前元服务项目的名称，点击"编辑名称"按钮，在弹出的对话框中可以修改元服务名称，之后点击保存即可修改元服务名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/xc8Shd1JTkGAfSNeEmMU0w/zh-cn_image_0000002835422885.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=5110299203813F67F531392B22E4FA800DA895ED01FBC5B782305FB59E7C5963 "单击放大")
3. AppID

   当前元服务项目的AppID。
4. 元服务签名配置

   显示当前元服务项目是否配置debug或者release签名。
   > 说明
   >
   > 根据元服务项目根路径下的build-profile.json5的signingConfigs字段来显示签名是否配置，不支持开发者自定义的targets签名配置。

   点击"参考"，即可打开签名配置参考文档。点击"配置"，会打开build-profile.json5文件，开发者修改signingConfigs字段保存之后，开发者主页会自动刷新签名配置状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/GZVmgthTTdCyDyL_w19o7g/zh-cn_image_0000002835582867.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B77517BB22D732938D54A54F83A12AA36DDA0072D7A19886CB2B76F0911E2AFB "单击放大")
5. 运行时版本

   显示当前项目运行时版本。

**快捷操作**

1. 权限配置

   点击"权限配置"，即可打开权限配置窗口。
   > 说明
   >
   > 修改、申请权限弹窗中的申请原因和调用时机都不是必填项，具体使用参考：[声明权限-申请应用权限-应用权限管控-程序访问控制-安全-系统 - 华为HarmonyOS开发者](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/l6fJGF0JT1uVuzptg4HHyw/zh-cn_image_0000002807143222.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C0154ADFBE2458C0786ADFD0883E3AF1219FCE5EC5D2D40B676BC5AC0EEE535 "单击放大")

   勾选下方"未获取权限"列表中的权限，然后点击"申请权限"按钮，在弹出的界面中输入申请原因和调用时机，点击"保存"按钮后即可添加权限申请配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/qzKxz4tGSNeDHbFJrBNaNw/zh-cn_image_0000002807303156.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=98ECDD62A4C85B03DC504263CAB2164A9055956ECD5EB7E8A7013640424A7655 "单击放大")

   勾选上方"已获取权限"列表中的权限，然后点击"修改权限"按钮，在弹出的界面中修改申请原因和调用时机，点击"保存"按钮后即可修改权限申请配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/hAMh2svvRbKd3dRfCn32Mg/zh-cn_image_0000002835422887.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F42566D72F40FA25BA55C955096A14133F33B1E7B79F1E1A9644E1F74D81F16 "单击放大")

   在勾选权限之后，点击"删除权限"，可以删除不要的权限配置信息

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/2YdwdnqkQ7GAyI8ipKm5xQ/zh-cn_image_0000002835582869.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=C013220181511E4668C023BA32C0A6F1B1FDF4EEE4267ED125BB59A2C6DD686B "单击放大")
2. 分析包大小

   > 说明
   >
   > 使用分析包大小功能之前，请确保项目是可以正常编译的。

   点击"分析包大小"按钮，即可开始对当前项目的包进行多种维度的分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/TC2YRjIiT9ysCn3IbFTw5Q/zh-cn_image_0000002807143224.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEAA1A54273859F2EBCF44DA74F8C790131AD5FBAF4BFD9CEC6FCEC706E821FE "单击放大")

   点击"关闭服务"，即可关闭包大小分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/jqFmH1leT-qV1mSIX8Licg/zh-cn_image_0000002807303158.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DBE200C9960E9F474CA34B17AC400B79AC97ED9AFBF0E2491938A697337CD08 "单击放大")

**基础配置**

1. 元服务域名管理

   点击"编辑域名"按钮，会在浏览器跳转打开华为开发者官网[配置服务器域名](https://developer.huawei.com/consumer/cn/doc/atomic-guides/agc-help-harmonyos-server-domain)指南页面，方便查看配置指南文档。
2. 开发能力

   点击"前往配置"按钮，会在浏览器跳转打开华为开发者官网[为HarmonyOS应用开启华为开放能力](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-create-app-0000002247955506#section1817619495251)指南页面，方便查看配置指南文档。

**资源中心**

点击"开发者文档"、"接口文档"、"服务商文档"、"鸿蒙小助手"、"元服务社区"这几个按钮，将在浏览器打开华为开发者官网相应的指导文档，方便查看相应的指导文档。

## VSCode顶部搜索框命令

如图所示，可以执行ASCF相关的命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/CvWW_FjhTmG5_brYljDgog/zh-cn_image_0000002835422889.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A42F10A09E7EE8A80907CE424DB68242231C0E80C287A413ED644C94D8B0F27 "单击放大")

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

ASCF助手插件支持设置运行配置，可通过VSCode左下角齿轮按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/irXFBaGcSMOQ3amIJiXEgg/zh-cn_image_0000002835582871.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=949E9961EC2669BBF41709328EC09FCF70358C85DEEEA425754210345A6EDC57)打开"管理"菜单 -> 选择"设置" -> 在搜索设置中输入ascf-plugin，可设置ASCF助手插件的行为。

|ID|描述|默认值|
|:-------------------------|:-----------|:-------|
|ascf-plugin.devecoSdkHome|DEVECO SDK位置|""|
|ascf-plugin.forceNewWindow|以新窗口打开新建项目|false|
|ascf-plugin.hilogDomains|Hilog关键字|"0x006F"|

如何配置插件请参考：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/KILI5HDVTAW9-UJUKIzRWA/zh-cn_image_0000002807143226.gif?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=30647C5B5FB0452DE46F059090724B62693C9AAFD95AB7BF93661C78DDFFADD7 "单击放大")

