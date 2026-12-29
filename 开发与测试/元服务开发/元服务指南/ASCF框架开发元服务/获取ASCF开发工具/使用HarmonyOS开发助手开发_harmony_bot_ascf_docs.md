# 使用HarmonyOS开发助手开发

HarmonyOS开发助手是一款专为HarmonyOS应用和元服务开发者设计的AI插件，支持在VS Code上安装使用。它以自然语言对话为核心交互方式，提供一站式开发元服务功能。
> 说明
>
> HarmonyOS开发助手还支持更多功能，可通过[HarmonyOS开发助手主要功能](https://developer.huawei.com/consumer/cn/doc/start/hosdevassistant-intro-0000002588328126)了解。

## 环境要求

为保证功能正常运行，请确保您的电脑配置满足如下要求：

* 操作系统：支持 Windows、macOS 12+（Intel / Apple Silicon）。

* VS Code：最低版本VS Code 1.85.0，推荐版本VS Code 1.90+（建议使用近半年内的稳定版）。

  > 说明
  >
  > 支持VS Code及其衍生IDE（Cursor、码道、TRAE CN、CodeBuddy等）在"IDE模式"安装使用HarmonyOS开发助手。
* Node.js：最低版本Node.js 18.x，推荐版本Node.js 20.x LTS。

* DevEco Studio：需安装最新版[DevEco Studio](https://developer.huawei.com/consumer/cn/download/)。

## 安装使用

1. 打开VS Code，点击左侧活动栏的扩展面板按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/YCmydpUTRuGLQ4EMrnAWLg/zh-cn_image_0000002811165626.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=B717B6340E52E6C5AEBB7F730090C48C210A085CD754087C799B327BCA5C7453)
2. 在顶部搜索框中输入关键词"HarmonyOS Dev Assistant"，找到插件"HarmonyOS Dev Assistant for VS Code"，点击"安装"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/xhKlZSBnRPOQYhonYzE0EA/zh-cn_image_0000002839125543.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA75D4614246BDCE027B7BDD83971C9D8F68CE0FB4C8CC719A634F945155362F)
3. 点击"信任发布者和安装"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/3FXx9jwoRLalI4OGI-hRbQ/zh-cn_image_0000002839205561.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEA22A1ED2F333967DD2BF77BBEF6647A68B4EDAA708EF51EADBEEC9FC6B82EE)
4. 等待插件安装，完成后左侧活动栏将展示插件图标。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/x2bpoWJpS8escTqwjKKY5Q/zh-cn_image_0000002811005658.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B8018730D2774AADBD5D5FEEB9D18B166692C3DDB807F18F7CE87E43DFE6C0D)，点击图标，打开HarmonyOS开发助手登录界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/FNIj3trrSIGjMhpgr6LB7w/zh-cn_image_0000002811165628.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=D53742F630A43557BC4927B602DB0E968166A743D358CA10452C896BE1CEC63D)

## 登录插件

使用HarmonyOS开发助手，需要使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-verification-introduction-0000002752607793)的华为开发者账号登录。

1. 点击插件主界面"华为账号登录"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/3vQk2_jeTHuPhuEBQpDo-w/zh-cn_image_0000002839125545.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=003BEDCB96F9CE8E0A98CF13D3EB46B6488A44922922901C67E9BE61F24276F3)
2. 在弹出的账号登录页面，输入已实名认证的华为开发者账号信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/VqFN04VZSfmuCWc-KINxFg/zh-cn_image_0000002839205563.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0159BBF93EE199B839808BACE9680089CBA008EE1FC0B2244E091CA01D576E4)
3. 返回编辑器，此时若当前账号团队尚未签署插件相关隐私声明与使用条款，点击蓝色链接阅读协议内容后点击"同意"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/sQEwZ6XNRKuY4EC5ZiCcLg/zh-cn_image_0000002811005660.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=789F366659A36AD34CCF25F333A54D58FC7A339C35763903E1C4013BB8EEFA8F)
4. 进入主界面，接下来您需要先[对插件进行必要配置](#配置插件)，方可正式使用插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/GqbwDmLXStWeHMzwTaUFHA/zh-cn_image_0000002811165630.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B11449FEA452A31D3225DD7668905F38A03BA8B71A0B8F8133BDDC3263D6078)

## 配置插件

在正式使用插件前，您需要先配置AI模型与DevEco Studio安装路径。

### 配置模型

1. 首次登录插件，界面会提示您当前未配置模型，点击"去配置"链接，前往模型配置界面。

   > 说明
   >
   > 后续如需修改模型配置，可点击插件右上角设置按钮进入模型配置界面操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/qVhGt7N7Sk2CaiNMpUJJYQ/zh-cn_image_0000002839125547.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8F07154E68DC467B1B84ECB4AEA1964CB15428DA8036F4E1905E1E6C33FFAD7)
2. 进入模型配置界面。通常您可以通过供应商添加常见的模型，如您需使用的模型不在供应商列表内，可通过URL添加。

   * 方式一：通过供应商添加

     1. 在"通过供应商添加"页签，点击"添加模型"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/hhpRfXOfRmqatd4kWObvNQ/zh-cn_image_0000002839205565.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CAE8DA9E5445CCA2BC6D30A5A05563C7C6BB04F8B01DF3A4DA7ED9BEF63E225)
     2. 选择供应商，并输入对应的API Key，点击"保存"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/Xt4o-if2QSSfkWbJ_v7o5A/zh-cn_image_0000002811005662.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=4619B4CA148EED023BD4C370528A272AC2970217CF31FF3F54512C883361B009)
   * 方式二：通过URL添加

     1. 在"通过URL添加"页签，点击"添加模型"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/tnhn2ST-RNqL9A5BJTeX4Q/zh-cn_image_0000002811165632.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=913594C47B2349384482AA38CE7F17BDF75C1CA7614AC14FF4B8BBB38354D904)
     2. 配置模型的名称、协议、URL、API Key和模型，点击"保存"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/Rj4_qccnQzq_uvwNzQd6mQ/zh-cn_image_0000002839125549.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=481CF163D676C43A62635EED038AD5677E71049C18AFE913A4808CF9A3EFF113)

   > 说明
   >
   > 多设备适配的多模交互验证功能可执行UI效果比对验证，显著提升适配效果，强烈建议您使用此功能。此功能要求配置多模态大模型（如Kimi-K3、MiniMax-M3）。

### 配置DevEco Studio安装路径

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/snS-mM7RTByO6LysmK6TsA/zh-cn_image_0000002839205567.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=8962E3C6E442ADE5505A99E8ED1A384C3C9F42F13597FE6F8172ED45E7324F85)
2. 在"基础配置 > 安装路径"栏，设置本地DevEco Studio的安装路径。

   > 说明
   >
   > Mac上可以手动复制DevEco Studio安装路径保存：打开Finder进入Applications应用列表，找到DevEco Studio图标，右键选择Show Package Contents，进入应用内部目录。选中Contents文件夹，按住option键并右键选择Copy Contents as Pathname，即可获取到DevEco Studio安装路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/LiLXzGSQSL6djDaVgFbS7Q/zh-cn_image_0000002811005664.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF6729AA79A4037C294B40DA2A3124084C6576BBEBD0A562C3B0EE07858323C7)

## 转换小程序项目为ASCF项目

### 前提条件

* 已[登录插件](#登录插件)。

* 已[完成插件的配置](#配置插件)。

* 如果需要运行到模拟器上，确保DevEco Studio已安装所需要版本的模拟器。

### 转换元服务

1. 在VS Code中打开待转换的工程的上一级目录。

   例如，待转换工程为"xiaochengxu"，则打开其上级目录"project"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/IKCULcNbT5yqdeHBI1xnXQ/zh-cn_image_0000002811165634.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=70C45C305A97D2AAF6333219F6B8B6434E3D7C3D9847FB0F19C81AB0FDA8EF6A)
2. 进入插件界面，在左下角切换模式为"元服务转换"，在对话框中输入类似下述提示词：当前是一个XXX小程序，帮我转换为ASCF元服务工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/7YA1GnedRPSxtcu6IuOXQA/zh-cn_image_0000002839125551.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACA95C8FDCACDF7291F95204BA0699ACF16543AFACD5D423594EB4382AF8669D)
3. 等待"待办清单"中各任务的执行完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/-MnVPcWeS2mKt4BpLHHFlw/zh-cn_image_0000002839205569.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAAAB70C3E2DD92B3072528F4DE80E2CD543997F45BDDBDB58E4BE5253D6ABF2)
4. 进入资源管理器界面，查看转换生成的元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/oZTx5yakQbOtfW5WXsPR_Q/zh-cn_image_0000002811005666.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3F9DFAC33232EA88D531711347EA34D0B82E1E3A6C2A72FC8BA4C6737D6F195)

## 关联元服务

将生成的元服务工程与HarmonyOS 开发者中心上的元服务关联，支持通过对话关联已有的元服务，或通过工具面板关联元服务/新建一个元服务进行关联。

### 会话中关联元服务并配置签名

元服务构建编译过程中，插件会自动引导您进行签名配置。

1. 如当前元服务工程尚未与HarmonyOS 开发者中心上的元服务关联，则对话框会先弹出关联元服务卡片。

   * 如HarmonyOS 开发者中心已存在待关联的元服务，选择元服务所属的团队以及元服务名称，点击"提交"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/N61hiBEfQia69ekvQTSmFA/zh-cn_image_0000002811165636.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A41AB21A4D54071FC9DF212B08DEA2D17CF2B1A7DD9A5E94641ABF76F20B9E3)
   * 如需新建一个元服务进行关联，点击"新建应用"页签，选择团队、应用类型、应用名称和分类、项目，点击"提交"，新建应用成功且自动与当前元服务工程关联。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/QXCBHkadThWqyWimm-2q0A/zh-cn_image_0000002839125553.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CBF43769270B57D3FB7173446B948A514A793174357FDB89B649C1E89BE6A83)
2. 元服务关联成功后，插件会与您确认配置的签名类型（调试签名/发布签名）。

   * 如后续需将元服务推送至真机运行调试，建议选择"调试签名"，插件将为元服务配置调试签名。

     > 注意
     >
     > PC必须连接真机后才可配置调试签名。
   * 如后续计划直接打包元服务进行发布上架，建议选择"发布签名"，插件将为元服务配置发布签名。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/kjGpy3pwTnq-rE-v7GO3ZQ/zh-cn_image_0000002839205571.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=99DB6A32D197F2CF47B832401F01D5352E4EDB802923733489A110E9D90E5F09)

### 关联已有的元服务

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/vH4-CVo6SmGgyLW1Eo55IA/zh-cn_image_0000002811005668.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=8248F0F9089E6AB5D43B783C7ED3F61D48614A0AFB86AF7ECEF9828B55EE08C0)
2. 在"关联应用"页签，点击"关联应用"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/iH_rtc4cSbOzQnmH1B_3dQ/zh-cn_image_0000002811165638.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=45FCF1BE70DC4D99D30E7FDF5BC42B868745281FDD9F3E47574819D0583FAB70)
3. 选择HarmonyOS 开发者中心上元服务所属的团队以及元服务名称，点击"关联"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/AFkyQGodS9SsQUAAtbtRpQ/zh-cn_image_0000002839125555.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=9008A23E5709CB1312448FE4490F30829F51DC00CE9E319D0D1A987C7D2410F3)
4. 应用成功关联后，"当前应用"区域将展示应用的详细信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/ab2gQcUCRAywoqe0CknfTg/zh-cn_image_0000002839205573.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=41F8D827D11C55074DEBEC56AAE59FBF1F0453CD7F84C3F178574CF98749E775)

### 关联新建的元服务

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/9Mq8_az4ReW6MVMq5jS_0w/zh-cn_image_0000002811005670.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B3853DAD9E359D7EE9DCDBEF724B4AFC0FDDDB302343A9695E14F12DFFE42B0)
2. 在"关联元服务"页签，点击"关联元服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/FSYLuiOLRF-ADany-EKMUw/zh-cn_image_0000002811165640.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=F409FD3979C0DEFBB4997E9FE3E3610F30EB49E765784CD209E0057BC9C4F018)
3. 点击"创建元服务"，浏览器将打开HarmonyOS 开发者中心控制台页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/ZoA52hrrQxmg6DLKgr_wQw/zh-cn_image_0000002839125557.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=F499468EE9C8D82893293438DC1E1760F302ABF591E738E8A70E491C00313022)
4. 在"应用开发基础信息"页面，填写待创建的元服务名称，分类仅支持选择"应用"，完成后点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/JD3W8gXPReGlFJ7g6Yo2JQ/zh-cn_image_0000002839205575.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C4D7780C13FA0958078472D210134C9FC04881EE0713E94F71E388ADCB36264)
5. 进入"所属项目信息"页面，为元服务选择所属的项目后，点击"下一步"。

   * 如需将元服务添加到已有项目，点击下拉框进行选择。

   * 如需将元服务添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/Frwsx0F2ROat4DjCxwPKjQ/zh-cn_image_0000002811005672.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=D440094EF889B5B0B8F3C205D47C02218904BEC990B61C2191D327CCEED79EC5)
6. 进入"云开发数据处理位置"页面，设置或管理项目的数据处理位置。

   * 如项目尚未设置数据处理位置：

     * 点击"启用"。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Lmrutp71S5WFlwaMN5y-Rw/zh-cn_image_0000002811165642.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=6606CCC536CC07BB8472255FFE2B353400A5C20C4666932F90BA72A11466EE92)
     * 在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/PYi2DN-eSJmgmdiwsON_uw/zh-cn_image_0000002839125559.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDD43A6BD78244DA4BF29BBB5FDE4249DEA0961EA138851EA9B8365F314E3EB5)
   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/UTAaKE7yRtSErNcH7qfVpA/zh-cn_image_0000002839205577.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BBBF7E5EB104029827EC097AAFBAE74D9FD3C990D566982FD83D881280EA446)
7. 点击"确认"，元服务创建完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/p4XQ02bJQiOSyRHplowzDw/zh-cn_image_0000002811005674.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECF7FF4D2FA71ECA7322098E863F4D048A146ED3454BAB00AFD3D8927BBD5986)
8. 返回HarmonyOS开发助手界面，点击"关联元服务"，选择正确的团队和刚刚创建的元服务，点击"关联"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/GdV71OiYQPSTIEJIPEfirQ/zh-cn_image_0000002811165644.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FF94DA68DEFE99375ACA8ED4C8B69FDBEF26A503B64F22EB2BC7FECE41BE056)
9. 界面展示元服务的详细信息，表示元服务已成功关联。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/IDajIKy2QgWPWs_q4kfYmA/zh-cn_image_0000002839125561.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DC7E0F8872DB7845C2D9C4DF65B48FCC62814C909B4984C9DE5EE41FB99F298)

## 运行元服务

### 在模拟器上运行元服务

1. 在插件对话框中输入类似下述提示词：将包推送到模拟器上运行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/QRukLJH2R2KOIQI4AwU-_w/zh-cn_image_0000002839205579.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=3849E0B10CD16E20033A6C56913E4E484FC0AE6906083152AB5E793B64B230DD)
2. 插件将拉起DevEco Studio中的模拟器运行元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/dmEFUS-uTHe1nuJoq5xlAQ/zh-cn_image_0000002811005676.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=402A1C29B92EA154F85120FE7FFE7A353BF6ABC0E2B254497E6C7355598F3E0F)

### 在真机上运行元服务

1. 确保真机已与PC连接，且真机上已安装ASCF引擎（在负一屏或华为应用市场搜索"元服务ASCF示例"，点击运行，系统会自动安装）。

2. 配置应用签名。

   * 打开插件配置界面，在"关联元服务"页签点击"添加签名"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/OQGR9ERFRFGqaQOygCb9ug/zh-cn_image_0000002811165646.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1474B570AC81D7E34C3F0E5B26D4F335326B10FB96E1E0204E4B08D72C54875)
   * 输入签名信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/r_jJoTAQT5euuFOGT2fsiw/zh-cn_image_0000002839125563.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=C30C9F9F65A2860F044698FA63FBB17F9E2F9F306A19C999C99F41D0AF8E6E17)

     |参数|说明|
     |:----------|:-------------------------------------------------------------------------------------------|
     |密钥名称|输入密钥名称。|
     |密钥密码|输入密钥密码，必须由大写字母（A-Z）、小写字母（a-z）、数字（0-9）和特殊符号（`~!@#$%^&*()_+|[];:'",<.>/?）中的两种以上字符的组合，长度为8-32位。|
     |签名类型|选择调试签名。|
     |调试设备|选择已在HarmonyOS 开发者中心注册的设备。如需使用本地设备调试，可点击"使用本地设备"，当前连接的真机设备将被添加到调试设备列表。之后，您可以在列表中勾选该设备。|
     |证书名称|输入证书名称。 **说明：** 每个账号仅支持创建3个调试证书。|
     |Provision名称|输入Provision名称。|
     |签名存储地址|选择签名存储地址，默认存储在当前工程的.cert文件夹下。|

* 在对话框中输入类似下述提示词：已完成签名，帮我运行到真机上。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/gFhRs-lFROiwIfVJAq1MjA/zh-cn_image_0000002839205581.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4EE0772DA76C14E1F0022D1B5852338B4E7C2ED7D968673A8DB6AE30F9ACC58)

* 插件将元服务推送到连接的真机上运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/6d3lxKgkSquu-IPOElDdvQ/zh-cn_image_0000002811005678.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BF429921BD7200618689F03F10BD88A9FF2D69EEC05F0080ED2889F901742F8)

## 上架自检

1. 为元服务配置发布签名。

   * 打开插件配置界面，在"关联元服务"页签点击"添加签名"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/M6qnOPjjR46kbRQmKhbVqw/zh-cn_image_0000002811165648.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF71B37CD19605FD3C691B6DF720D96D99D4B03D5CB153CFB8E034DE77653395)
   * 输入签名信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/aPqcGa_ZSPGnzzfqfJsMOQ/zh-cn_image_0000002839125565.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CEFDB6D1143539140A0D71C4E7678D98709DF4066AD3AB8A044FD3ECF865126)

     |参数|说明|
     |:----------|:-------------------------------------------------------------------------------------------|
     |密钥密码|输入密钥密码，必须由大写字母（A-Z）、小写字母（a-z）、数字（0-9）和特殊符号（`~!@#$%^&*()_+|[];:'",<.>/?）中的两种以上字符的组合，长度为8-32位。|
     |签名类型|选择发布签名。|
     |证书名称|输入证书名称。 **说明：** 每个账号仅支持创建3个发布证书。|
     |Provision名称|输入Provision名称。|
     |签名存储地址|选择签名存储地址，默认存储在当前工程的.cert文件夹下。|

2. 在插件对话框中输入类似下述提示词：帮我打包用于最终上架。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/Q9L3-5meSwa2zroPeuCnBw/zh-cn_image_0000002839205583.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1B80B96C176A79A39AF47DD2D6966BBD37F9AC98DFEC282A9A9C9DAF14164BF)
3. 等待"待办清单"中各任务的执行完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/HDRA7PEbSrqSw0dUjZnZXQ/zh-cn_image_0000002811005680.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E3740043E0F42ECED2C0FA41CE8959853E57B895ACEA80CF8DF98D4C786B965)
4. 进入资源管理器界面，在"build > outputs > release"目录下获取带签名的元服务软件包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/JBkjamsDQpS3frjTLnKn1A/zh-cn_image_0000002811165650.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCDF9297CD24BD3AD1CE352A281BFE390868C74C804050130B1D4C7F1CE0CD4D)
5. 打开插件配置界面，在"关联元服务"页签的"上架自检"区域，点击文件选择按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/y17bGvQLTM6WgWM0PL0Vzw/zh-cn_image_0000002839125567.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CACB4EB4B6E38D74F94A95F5D81158C2B89E7EE31527AF45A04FEA0553DDE97)
6. 选择刚刚编译生成的带签名的元服务软件包，点击"提交自检"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/xtl9tiskTYGS_NqHKDqfaw/zh-cn_image_0000002839205585.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=C17E963F668C8C10CBBD0C26ABBA039FBC75478B8837FE92149E1E6D58BA5F79)
7. 等待自检结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/sKpxocrKQI-6kjeRyRemFQ/zh-cn_image_0000002811005682.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=631F17F8722C4011DA4105785962EB54D33AFF799226470A1DDDD21648241E10)
8. 报告生成后，点击"报告"可查看详细信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/Kk7Z8ISWT8GiXd5YxsgNRA/zh-cn_image_0000002811165652.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=A74B7958D520CA3D15C2CD37626FFCA25A3DD55D0CD05F4ADC51564F25BBF092)

