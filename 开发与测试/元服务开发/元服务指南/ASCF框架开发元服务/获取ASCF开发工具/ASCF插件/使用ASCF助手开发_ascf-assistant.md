# 使用ASCF助手开发

为了方便使用VSCode的开发者，ASCF团队开发并维护了VSCode插件------[ASCF开发助手](https://marketplace.visualstudio.com/items?itemName=atomicservice.ascf-plugin-vscode)，提供了一键式项目创建快速转换及调试功能，帮助开发者开发元服务。
> 说明
>
> 在使用VSCode插件前，需要先安装DevEco Studio并配置好环境变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/lTgUllr1To-nNK5qjPDHrQ/zh-cn_image_0000002829117037.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=8302E8D4D371025AD024B410BD22CC56AE009BCE1B5A5F081B725A9560A4668E "单击放大")

## 安装使用

在VSCode中，点击"扩展"在应用商店搜索"ASCF Assistant"并选择安装，在侧边栏出现元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/us-QxmN5S5avQ0bN0fsHWA/zh-cn_image_0000002800717100.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F36B74D00E19E6DC87C04EA552DC21662F88DB8A692068121A726EE3392AB36)即安装成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/p5gS3nCXSGWhXYSV8XNTig/zh-cn_image_0000002829117021.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAB05ED069E6E549CAD2A56B61D06C384EF49CE9B2796425D535006A3FB0B03E)

点击元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/Y1QmGCoWSVuC5xXX2XCX3A/zh-cn_image_0000002800557166.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=42F988EB57652DDA9F932F224FE94259538208D3D0D208ED5C32451985A99534)即可使用ASCF助手开发。
> 说明
>
> ASCF助手1.0.7版本新增开发者主页功能，点击元服务图标点击元服务图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/ryGAakrMQnO2n3OPkGjK4Q/zh-cn_image_0000002829236973.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF7CEE8BF7BF67F2AC02BBFEEE77CDCD94F0BEAEB3DEBB751A0C2F4E35B21970 "单击放大")可打开开发者主页，方便开发者开发元服务。详细请参考[开发者主页](#开发者主页)。

## 新建/导入项目

### 新建项目

1. 点击新建项目按钮，打开新建项目页。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/iOrRBRT8Q8KcWprxVB52rA/zh-cn_image_0000002829117039.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=693D4DBB8C88CCA38AC60FFDBCA60D994199BF90022D525D958ABF694A330F8C)
2. 按提示配置项目信息并创建项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/famNOBoRSI6S8vM0Hnf8Zw/zh-cn_image_0000002800717102.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=5434DCA463464BF93F904A0448C0FE037D0D70BB1C3D33565577445E79F029B5)
3. 可以通过切换左侧的模板类型为行业模板，自行选择对应的行业模板进行体验开发。当前已提供教育、电商、新闻、阅读和外卖模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/92K_OtaNRhyjOic6_NHOkA/zh-cn_image_0000002800557168.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2BF2802F1BF50EE6DB478F8FB9B174BCE5F49137427341C54131839A936EDF5)
4. 填写项目配置相关信息，点击完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/Ibhvd1KkQh6wOua3NOXc3Q/zh-cn_image_0000002829236975.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5D570C8038E3FA6ED785E88D60A87CD3FE74391AF0212DD61745C7B2D71B6F4 "单击放大")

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
   > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/oNXU1we0SPa7kGgBTGcKqA/zh-cn_image_0000002829117041.gif?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=9700AA73400D552EC9CEC8AE44563B73153BB5A754B5FF5C021063A3382E1376 "单击放大")

### 导入ASCF项目

1. 点击打开ASCF项目按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Jv72SWZ3TgW0ypGyazd6pg/zh-cn_image_0000002800717104.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC3166FDA2E2A0A049D771E421C49B2D87F617192126EF75C6BEE1B62C366BFB)
2. 通过历史记录右键点击导入ASCF项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/FhB5FDItQoCmga72y6huUQ/zh-cn_image_0000002800557170.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BAF1130638B5919EC7EBE9998804F6248101CB0394FED396070D9868E3C7228)

## 转换小程序项目为ASCF项目

1. 打开新建的ASCF项目，删除其中的ascf/ascf_src目录。

2. 点击转换按钮，选择小程序项目(微信小程序/支付宝小程序)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/5Oa1VUL6Q0uNTAEpnOsN2Q/zh-cn_image_0000002829236977.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=B22E7D827FDAB0B2695BABC43949DAAECF588CCAD0FD73322C128A6448FDE3CD)

   转换成功后，可通过右下角打开转换报告查看转换信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/HEdFp-UEQw6GCL3QnANbTw/zh-cn_image_0000002829117043.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D459B34BA06120BD11BF9C501C4A7949A33FE46339DC0D7AF04A7E15013537B)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/aNwwgJwRS8mmYOHVjN6g9Q/zh-cn_image_0000002800717106.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6E70425E433125F07082DF4F29492016CD9144E3FF8AE656441A73B7A69C127 "单击放大")

## 开发指导

在开发过程中，ASCF开发助手支持以下特性，能够帮助开发者更便捷、高效地开发元服务。

* ASCF开发助手支持一键创建页面、组件。

  通过在目录文件下右键，选择一键创建页面，即可快速生成页面所需的文件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/tF2a40iCRfiBBFfZ-LASCw/zh-cn_image_0000002800557172.gif?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C8C65B2AA8078D4B322BF5CC2882AB868D37FC5EDA991BECA1E73ED158F0DE2 "单击放大")
* 智能联想，接口补全。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/eCxKKQCETECZsCj5DWlyhA/zh-cn_image_0000002829236979.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=64530C453BC7F8BB90A8E7A2761C44BDBA8BE48AB7AE05CE7F604BC20B3E1E0F "单击放大")
* 代码高亮，组件属性自动补全。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/wG3whW5HRmKpHcZlumwCtA/zh-cn_image_0000002829117045.gif?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=625F1800830BFD6FA5EE9E43B83C521429447162291C456A72081715B1DDED6E "单击放大")
* 一键生成元服务图标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/4rUOM_c0TRW2iY61ITLdTw/zh-cn_image_0000002800717108.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAFEB664F189C0DA47705E077075EFE88A86F484D8FF7D1DFF30C1AE41F0784B)

  详细请参考[元服务图标生成工具](#元服务图标生成工具)。

## 编译元服务

可以点击VSCode下方运行按钮，编译元服务。如果已连接设备，会自动在已选择设备上运行元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/CPC3ao4nRN6QbZpp9yvgJQ/zh-cn_image_0000002800557174.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABD47F32D24A6AFB672B0EC311265DFB908F2A710DCC3E144194E175023F2A83 "单击放大")

启动构建后，会自动打开ASCF Assistant运行日志面板，可以点击旁边齿轮按钮进行日志级别查看。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/bJsgLAe3RTWbfBOu22KWqg/zh-cn_image_0000002829236981.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=082DCABAADE81E63C1891F1169EFFCD4FE7C68C37976D3C6722BBFF28A35B0AA "单击放大")
> 说明
>
> ASCF助手1.0.8及以上版本，支持HarmonyOS 4及以下设备上投屏功能，启动运行阶段自动开启投屏显示。
>
> 1、Mac OSX系统暂不支持投屏。
>
> 2、需要关闭运行时启动投屏功能，可以在setting > Ascf-plugin: Run And Start Screen Casting配置取消勾选即可。

## 功能按钮介绍

除了编译运行按钮之外，ASCF助手还提供了常用的功能按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/H2TUlZ9gTkG_P01m2x6HYQ/zh-cn_image_0000002829117047.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=C65DCA02150B5C7A5528C83FE1BEDD1EAAB56A324821749E048805E81854322F "单击放大")

### 选择设备

开发者可以点击"选择设备"（[功能按钮介绍](#功能按钮介绍)图中的标注①），选择已连接在电脑的设备。如果连接设备发生变化，需要重新选择。开发者可以点击"选择设备"（[功能按钮介绍](#功能按钮介绍)图中的标注①），选择已连接在电脑的设备。如果连接设备发生变化，需要重新选择。支持HarmonyOS 4及以下设备、HarmonyOS 5.0及以上设备上调试运行。在设备选择列表会展示设备名称和系统版本，选择对应的设备进行调试运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/nyawXLR7RtyhLM3MMGKZAQ/zh-cn_image_0000002800717110.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=897A2824D71E4E6D56522F95FE9D01403B6AC55CBAC2C6DF47B00FCE41968C3F "单击放大")
> 注意
>
> 切换连接设备后，需要在运行之前点击"选择设备"按钮切换设备。

### 切换编译环境

开发者可以点击"编译环境"（[功能按钮介绍](#功能按钮介绍)图中的标注②），切换编译环境。

支持调试/发布编译环境。

* 调试环境下使用调试编译，默认不分包，有sourceMap，支持调试。

* 发布环境下使用发布编译环境，将会对代码进行压缩混淆打包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/MfPEpwkQT6WZz34g75RJ-Q/zh-cn_image_0000002800557176.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=A436CCB0DF43B16BFAFBCD6A01759F02FB073A46B927026AA34FD98B9774396E "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/nQiUyrTTQ9CvrfhsuMc10g/zh-cn_image_0000002829236983.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=19B2F09030323C0633B715CDD41E45F9B0CCD149173BA7CD397EF2E358473487 "单击放大")
> 注意
>
> HarmonyOS 4及以下设备暂不支持热加载。

### 打开日志

开发者可以点击"打开日志"（[功能按钮介绍](#功能按钮介绍)图中的标注④），开发者可通过日志级别和搜索关键词来筛选日志信息，还可以使用日志导出、折行显示、清空窗口日志等功能。设备连接电脑后可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/TOmmAyVhS5uBUWwqX2f_Zw/zh-cn_image_0000002829117049.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=5208DB090EB2C01F44AFED53C99CD6F20994D9DDDBC0A8CE4B509DB288B8AC95)启动日志功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/f_EDHUYAQu2UrT2TOU_GPw/zh-cn_image_0000002800717112.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=420DB6ACBC54527673D29CFC55D7119B5D6CC354122F645017656EBDC1BBF4AA "单击放大")

设备连接电脑，启动了ASCF元服务后，可以启动HiLog日志功能，查看对应级别日志。

HiLog日志窗口各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/QfqeJuYGRY6SnkbeOh_V1A/zh-cn_image_0000002800557178.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=015CC543F6DC2789FC1190AB40F69D33F1F5BAB8D6401808A8434873A67EB53A)单击该按钮可开启日志进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/o6JhrSsSR7ipWj_09i7FUA/zh-cn_image_0000002829236985.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=198208BC62E7F5E91A139AE5F1648828C8776F10BF79C82D2CEA7533F4AFFE08)单击该按钮可暂停日志输出。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/-2-5Xo9RQ9amPu2GlU99oA/zh-cn_image_0000002829117051.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=C891C42B2B0CA86FE5A50738F6252C3420FFACF65EFFA1C94EAC90B3BA969C03)单击该按钮可恢复日志输出。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/8mIbXC1EQWifQvD2u-lLzg/zh-cn_image_0000002800717114.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AD301A93C0F8EB54F98635FBD1ACA61EEE5ECE933FA875E43F94605BF43A884)单击该按钮可以保存日志缓存到指定文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/WkYI7qI1TOudxg4L61vDFQ/zh-cn_image_0000002800557180.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=88C2CFCF4F092A1C523FA07EE8AC4C29EA9D7E3B0133F36F48E3CF3A69472185)单击该按钮可以日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/gPQSaWG_QyKFuw_q7BUMwA/zh-cn_image_0000002829236987.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=0881AE0C8980668A2B6BD9B130CF49C71B25AD96CF495F69E4641E51B74D904B)单击该按钮可退出日志进程。

### 按运行中的元服务包名过滤日志

HarmonyOS 5.0及以上设备默认会根据项目的bundleName查询运行中的元服务的进程，查看该进程的日志。如果没有匹配到进程，自动选择"不限制"。如果需要查看启动日志需要先根据"不限制"启动日志，然后再运行元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/PaXaYql8QpupV9mevVNm8Q/zh-cn_image_0000002829117053.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=15CEC68839AA086D8D351BCE3755B1681BFF1EF3DABBA68A6A52E3AFBE03B769 "单击放大")

HarmonyOS 4及以下设备默认会查询运行中的元服务的进程，查看该进程的日志。如果没有匹配到进程，自动选择"不限制"。如果需要查看启动日志需要先根据"不限制"启动日志，然后再运行兼容版元服务。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/z1xW7HJ6SjeoBLAKCHP97Q/zh-cn_image_0000002800717116.jpg?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=8622B757F34BB9B3BACF982DC86CF0C9AE980CB99A290DF7EA9D25ABB1CBE807 "单击放大")

### 按关键字过滤日志

支持输入关键字过滤日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/1IrrvlV7SPWcANBFNhZ4rw/zh-cn_image_0000002800557182.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCB0137C22FC7FC59DC0AA778D80CD08ECD3C9984EF34CB908A843F17EAFF7F6 "单击放大")

### 按日志级别过滤日志

支持下拉筛选查看不同级别的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/99DO9YC5RZC17-3eU9IMBw/zh-cn_image_0000002829236989.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF09227B88788BCA8A0179550A3C7521A8C2691F2FE037E73E55F2EC8CDBD78F "单击放大")

### 按domain过滤日志

支持按domain查看日志。默认为0x006F（表示开发者元服务打印的业务日志）。配置空打印所有日志。支持多个逗号分隔（如：0x006F,0x8BF2）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/98VwzM9WS-i5tF_rUbe8NA/zh-cn_image_0000002829117055.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=8667FA788D99AC5805DCDB606236C90D32644426F66E657375FFACE4088E94DB "单击放大")

### 缓存最大日志数量

默认内存缓存日志最大数量为5000。可以按需配置为更大值。
> 注意
>
> * 较多日志数量可能会影响性能，请勿配置太大的值。
>
> * 修改完之后需要重启日志进程才可生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/krzxqAP7R-CeOQE7D39VGA/zh-cn_image_0000002800717118.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBF943953882B3973FAAE609910DFA6AA015CB18F81B75150376D29E23C59ACA "单击放大")

### debug调试

开发者可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/zxcd7GDFT_6k4RkIb-e6ew/zh-cn_image_0000002800557184.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=47A4A9FCE503564366E42C5E426923F2ABF6932F0FEEB297F97A4D6366EED974)，选择是否开启调试。点击调试按钮，即可启动debug调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/6olkLjCHR824kqY8B713Pg/zh-cn_image_0000002829236991.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=23643B25466AADA00027717F51FC23A3783B16AB227099C6CDAE0454CBDCFD01 "单击放大")

详细请参考[ASCF助手调试](https://developer.huawei.com/consumer/cn/doc/atomic-guides/debug-ascf-code#ascf助手调试)。

## 元服务图标生成工具

元服务图标生成工具分为两部分：IDE工具和SDK。

**IDE工具**

和DevEco Studio中[生成元服务图标](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-service-icon-generation)的方式类似，在ASCF助手中开发也可以直接生成元服务图标。
> 说明
>
> ASCF助手1.0.5及以上版本支持使用元服务图标生成工具。

1. 在安装ASCF助手并打开ASCF项目之后，在项目中右键任意文件夹，点击"生成元服务图标"即可打开元服务图标生成工具，如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/R_RpX1B2T4K2Tn7pk4ls3A/zh-cn_image_0000002829117057.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA36882E0D41C7DE0C44421EB48AF1FAAD452262E64EF8B298F3F5740D18BFE9 "单击放大")
2. 打开元服务图标生成工具之后，按照提示，点击选择一张图片。图片具体格式参考：[元服务图标设计规范](https://developer.huawei.com/consumer/cn/doc/design-guides/ux-guidelines-overview-0000001900384976)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/vDuzRfx0QNOK3iVRzxMJPw/zh-cn_image_0000002800717120.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B0E28BA0B484B51D5FF47367E0FFA8984FB60034C300989E696C9F775F2D573 "单击放大")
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/ezqUoFNGSUyeR-5-N6w-kw/zh-cn_image_0000002800557186.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=01C8BF4F95B13B2C59809BB8845B0E3B06DB2E5691E8E3203FE12505D157EAF2 "单击放大")

当未打开ASCF项目时，点击元服务图标，如下图所示。点击图标可以新建、导入ASCF项目或者将小程序项目转换为ASCF项目。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/N95eLlfDQx2zx4uFJ0qYCg/zh-cn_image_0000002829236993.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=D335D0094A9715B7AC0D10478B182BB74BB5A8052474FC82B96D6307D248F5F7 "单击放大")

**元服务基础信息**

元服务基础信息模块有：元服务图标、AppName、AppID、签名配置、运行时版本五个部分。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/zT7arFSfQWCfwXACitRWFg/zh-cn_image_0000002829117059.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE5D5E854D34872AAB923CD8DAF3BEA1E5FDB01D96D58A3285C9D5F3505640A4 "单击放大")

1. 元服务图标

   开发者主页左上角图标即为当前元服务项目的图标，点击开发者主页左上角的图标，即可打开[元服务图标生成工具](#元服务图标生成工具)。点击元服务图标生成工具界面以外的地方或者点击工具界面下方的"关闭"按钮，可以关闭该工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/BF70OoufTpWf55Fo_wqiXw/zh-cn_image_0000002800717122.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CE7883EE92911079A1EBA30DF0D69254B2A088DE0F54D47D9FC4C719AE535BF "单击放大")
2. 元服务名称

   AppName即为当前元服务项目的名称，点击"编辑名称"按钮，在弹出的对话框中可以修改元服务名称，之后点击保存即可修改元服务名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/8oZ3PU83RsOrEi9gwSslrw/zh-cn_image_0000002800557188.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8BE76128571B952F7118CF83C7A20F01573FC87308DF597CC89878062B73460 "单击放大")
3. AppID

   当前元服务项目的AppID。
4. 元服务签名配置

   显示当前元服务项目是否配置debug或者release签名。
   > 说明
   >
   > 根据元服务项目根路径下的build-profile.json5的signingConfigs字段来显示签名是否配置，不支持开发者自定义的targets签名配置。

   点击"参考"，即可打开签名配置参考文档。点击"配置"，会打开build-profile.json5文件，开发者修改signingConfigs字段保存之后，开发者主页会自动刷新签名配置状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/sOggJ5nLROiGuP-JMpHTKg/zh-cn_image_0000002829236995.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4E07055A1F28B90F4B1183CCD080FE38FFED954295E96BE1C8A23B9DD676A8A "单击放大")
5. 运行时版本

   显示当前项目运行时版本。

**快捷操作**

1. 权限配置

   点击"权限配置"，即可打开权限配置窗口。
   > 说明
   >
   > 修改、申请权限弹窗中的申请原因和调用时机都不是必填项，具体使用参考：[声明权限-申请应用权限-应用权限管控-程序访问控制-安全-系统 - 华为HarmonyOS开发者](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/GJeZsmmtRqeMPnnz-apJLw/zh-cn_image_0000002829117061.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E7C6B1940EBCFE0B9CA2073EC57500E001918F9C40A7A98C0F9AEAD1675FC52 "单击放大")

   勾选下方"未获取权限"列表中的权限，然后点击"申请权限"按钮，在弹出的界面中输入申请原因和调用时机，点击"保存"按钮后即可添加权限申请配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/vAnCpAEfTqyQcpzZhylrFQ/zh-cn_image_0000002800717124.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D0F8E58BAB7879C131C5190B4F72BE1DE23A4D782AECFD3DA88CB1710FA4AF2 "单击放大")

   勾选上方"已获取权限"列表中的权限，然后点击"修改权限"按钮，在弹出的界面中修改申请原因和调用时机，点击"保存"按钮后即可修改权限申请配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/cbei1ipGTZ2o5LdcUutfxw/zh-cn_image_0000002800557190.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C0873CBE9B8D408ACEC70DC4D0F604FAD9AED397D8D203E4CE833E73DED9D46 "单击放大")

   在勾选权限之后，点击"删除权限"，可以删除不要的权限配置信息

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/cjuQ2s_0SDO-zXeSxOTGFQ/zh-cn_image_0000002829236997.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=60A56AA3CCAF7E29F6B402C9B464AA530011055E1EDDBAB98A436A8D53C9A41D "单击放大")
2. 分析包大小

   > 说明
   >
   > 使用分析包大小功能之前，请确保项目是可以正常编译的。

   点击"分析包大小"按钮，即可开始对当前项目的包进行多种维度的分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/wPP8TRQdT5yPzpv608SihA/zh-cn_image_0000002829117063.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=49811B0491A3757A00E220377C635BD401AA3BF6572A7A9A20B51BAA574F15B3 "单击放大")

   点击"关闭服务"，即可关闭包大小分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/BoM9WkGWTG6L3mEHTNtC5A/zh-cn_image_0000002800717126.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=A118036A6B37C9E2C1684691A9711DBDABF2E1DAA9FDC4693FDD8C5E3A241D5C "单击放大")

**基础配置**

1. 元服务域名管理

   点击"编辑域名"按钮，会在浏览器跳转打开华为开发者官网[配置服务器域名](https://developer.huawei.com/consumer/cn/doc/atomic-guides/agc-help-harmonyos-server-domain)指南页面，方便查看配置指南文档。
2. 开发能力

   点击"前往配置"按钮，会在浏览器跳转打开华为开发者官网[为HarmonyOS应用开启华为开放能力](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-create-app-0000002247955506#section1817619495251)指南页面，方便查看配置指南文档。

**资源中心**

点击"开发者文档"、"接口文档"、"服务商文档"、"鸿蒙小助手"、"元服务社区"这几个按钮，将在浏览器打开华为开发者官网相应的指导文档，方便查看相应的指导文档。

## VSCode顶部搜索框命令

如图所示，可以执行ASCF相关的命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/H7i5mexvT7O2jgte_1TQbQ/zh-cn_image_0000002800557192.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=B956F0D4D78B23CD5FEDDFCFF75BE60EDEB4123661EBA3B3F14AFAFEE62C97B0 "单击放大")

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

ASCF助手插件支持设置运行配置，可通过VSCode左下角齿轮按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/nyeKMY2mQVy42H9pYS6ayA/zh-cn_image_0000002829236999.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3132EB64E91C2B7A8E81F760BA80B005C35248878FC88DF2C50C6CBC46D1779)打开"管理"菜单 -> 选择"设置" -> 在搜索设置中输入ascf-plugin，可设置ASCF助手插件的行为。

|ID|描述|默认值|
|:-------------------------|:-----------|:-------|
|ascf-plugin.devecoSdkHome|DEVECO SDK位置|""|
|ascf-plugin.forceNewWindow|以新窗口打开新建项目|false|
|ascf-plugin.hilogDomains|Hilog关键字|"0x006F"|

如何配置插件请参考：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/c1Zb68xfSCWn-gZ6zo21XA/zh-cn_image_0000002829117065.gif?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9559EB4CCC5CF5D0DDB0E59CB6A01DD4A899D1AEFC45EC0F707040AE38602D7 "单击放大")

