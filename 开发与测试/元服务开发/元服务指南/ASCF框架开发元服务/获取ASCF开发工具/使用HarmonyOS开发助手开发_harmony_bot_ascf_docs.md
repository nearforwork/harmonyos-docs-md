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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/M-Wox90bS1WtTvv5y5ZIiw/zh-cn_image_0000002797159508.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFF849A8CFCE645EC207105269A962422DD2E068DC9EA69E2F89391C19A4ADF2)
2. 在顶部搜索框中输入关键词"HarmonyOS Dev Assistant"，找到插件"HarmonyOS Dev Assistant for VS Code"，点击"安装"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/2fIB7M-KTzmdjm1a1ia4CQ/zh-cn_image_0000002796999568.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4ABFB69D2B27C9FA10E3BE1826661C3BF3373BE99D27B3A4649E852E1CF16A1)
3. 点击"信任发布者和安装"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/kYDRXL2NTFmDFk79cM2WuQ/zh-cn_image_0000002825599475.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=4305A74B3905CD4E20D12A824D366CDE2A064D4BBD1FA1E9ED24E14EAB45512A)
4. 等待插件安装，完成后左侧活动栏将展示插件图标。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/AGDnp2BARBy1afv3qG7bLA/zh-cn_image_0000002825519509.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=14BF54528C4BFDF8655B02BA60080E70FFDA7397F9C257153689FE0EEFA8C2AF)，点击图标，打开HarmonyOS开发助手登录界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/1dznMeWhTo2e0-O2bdYg2Q/zh-cn_image_0000002797159510.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C6B2D14A849040280D13665F89FAA9AE5F77CD905E367EF0CC57D3FE2064002)

## 登录插件

使用HarmonyOS开发助手，需要使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-verification-introduction-0000002752607793)的华为开发者账号登录。

1. 点击插件主界面"华为账号登录"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/2kFLbaI2TByBzyD_IXa6pQ/zh-cn_image_0000002796999570.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=5780F413E85BE644B0A1FAF011F0332A0EA26F04266B8A8D45D26F13FAF109D2)
2. 在弹出的账号登录页面，输入已实名认证的华为开发者账号信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/LDiTwFSuQ16LJvr_ZzBiLg/zh-cn_image_0000002825599477.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=00CEC74427970569D4CCE2ACC8A34B37932D9D442FB6AA380C87F058332A3920)
3. 返回编辑器，此时若当前账号团队尚未签署插件相关隐私声明与使用条款，点击蓝色链接阅读协议内容后点击"同意"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/-RKIiRP4THGPPoGiMUxCZw/zh-cn_image_0000002825519511.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0F0117B460652B5EFB7473FCB6CD46FBD1996E59087AC9A72A5AB87139F73A5)
4. 进入主界面，接下来您需要先[对插件进行必要配置](#配置插件)，方可正式使用插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/FlkdofBOQQCzC7R0UPbfjg/zh-cn_image_0000002797159512.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=E48ED728750E9EFB658205D448619682DE2FB33347F5BFAAE84F7FAD278D9913)

## 配置插件

在正式使用插件前，您需要先配置AI模型与DevEco Studio安装路径。

### 配置模型

1. 首次登录插件，界面会提示您当前未配置模型，点击"去配置"链接，前往模型配置界面。

   > 说明
   >
   > 后续如需修改模型配置，可点击插件右上角设置按钮进入模型配置界面操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/8XButLbeR2iNaqs4SDaomw/zh-cn_image_0000002796999572.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=461AB2E1370C8C75ECEC27E920B11CA91BED2B558E9A167A1DE5E47945578FD2)
2. 进入模型配置界面。通常您可以通过供应商添加常见的模型，如您需使用的模型不在供应商列表内，可通过URL添加。

   * 方式一：通过供应商添加

     1. 在"通过供应商添加"页签，点击"添加模型"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/NXiGunlQQ5KKhN8ACtcIqw/zh-cn_image_0000002825599479.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=C250AB19DC89608212E55F04C729143BE2C6B3DDEC221E0FCCE7AE5984AF4AFB)
     2. 选择供应商，并输入对应的API Key，点击"保存"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/lSlt407tSTOBjGm_py6uTg/zh-cn_image_0000002825519513.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DAC889306DBDA67F2A4037E9290D7B11399ACDE9915367B01912A019513B27B)
   * 方式二：通过URL添加

     1. 在"通过URL添加"页签，点击"添加模型"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/sx_cNxWMS7iBQgSBCmYamQ/zh-cn_image_0000002797159514.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=F78E8E53D17761A9406BC3E7C68BAC66C1D3783BD4061D7D5F774922DB81B60F)
     2. 配置模型的名称、协议、URL、API Key和模型，点击"保存"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/0PVbfU1kTnWNnxCXvOZRIg/zh-cn_image_0000002796999574.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B4E59D15DE90AE4B67BD73A91E988A7FBFB0A4784656B8D1C8E271B78AD3303)

   > 说明
   >
   > 多设备适配的多模交互验证功能可执行UI效果比对验证，显著提升适配效果，强烈建议您使用此功能。此功能要求配置多模态大模型（如Kimi-K3、MiniMax-M3）。

### 配置DevEco Studio安装路径

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/6O5rGck3QwuJUdUTCXn8HQ/zh-cn_image_0000002825599481.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB3F5444ECF8483329E6A53409B15967291B5892E7BC28B1B1DB161C62D22C45)
2. 在"基础配置 > 安装路径"栏，设置本地DevEco Studio的安装路径。

   > 说明
   >
   > Mac上可以手动复制DevEco Studio安装路径保存：打开Finder进入Applications应用列表，找到DevEco Studio图标，右键选择Show Package Contents，进入应用内部目录。选中Contents文件夹，按住option键并右键选择Copy Contents as Pathname，即可获取到DevEco Studio安装路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/lWKaBKcFQZKngWZ9oXRy1g/zh-cn_image_0000002825519515.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=478331AE555D369619C927EDB4FAAF085350B2C3DF7290C651811D0185F9FD41)

## 转换小程序项目为ASCF项目

### 前提条件

* 已[登录插件](#登录插件)。

* 已[完成插件的配置](#配置插件)。

* 如果需要运行到模拟器上，确保DevEco Studio已安装所需要版本的模拟器。

### 转换元服务

1. 在VS Code中打开待转换的工程的上一级目录。

   例如，待转换工程为"xiaochengxu"，则打开其上级目录"project"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/AMN1vBuYQGOQ_yNAhEBHvw/zh-cn_image_0000002797159516.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=43543478C8311064A6A433489F27D8536ACB6C1759A7B0F905D43B34067D3498)
2. 进入插件界面，在左下角切换模式为"元服务转换"，在对话框中输入类似下述提示词：当前是一个XXX小程序，帮我转换为ASCF元服务工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/OwOcxbk0RN6vbQ57QBUSnA/zh-cn_image_0000002796999576.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=97DF23CCA9B4020185E5AE4B103D6AB15601D4DCD854E2BF7F19F9BE7915FA3C)
3. 等待"待办清单"中各任务的执行完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/QXUwY_BIRcSgl_LE4UNk3Q/zh-cn_image_0000002825599483.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DBE9DCA0E6816A125CBD4A3C5FD2E374254913CDA3F7689A2C8E7E5133B7FAA)
4. 进入资源管理器界面，查看转换生成的元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/EK8QonwhSWuaesL7KpkgKw/zh-cn_image_0000002825519517.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD9BC034B4E05DA67875CD3DA1EB6AB746ECEB4CD68E24ED76BF256BE85F6561)

## 关联元服务

将生成的元服务工程与HarmonyOS 开发者中心上的元服务关联，支持通过对话关联已有的元服务，或通过工具面板关联元服务/新建一个元服务进行关联。

### 会话中关联元服务并配置签名

元服务构建编译过程中，插件会自动引导您进行签名配置。

1. 如当前元服务工程尚未与HarmonyOS 开发者中心上的元服务关联，则对话框会先弹出关联元服务卡片。

   * 如HarmonyOS 开发者中心已存在待关联的元服务，选择元服务所属的团队以及元服务名称，点击"提交"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/uSAv5bRQTRaKCez6oFZFig/zh-cn_image_0000002797159518.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9F1AE0B6C756DC68786E53361FBEC030812CC76EE834844BD7E7EE7E2B54EA0)
   * 如需新建一个元服务进行关联，点击"新建应用"页签，选择团队、应用类型、应用名称和分类、项目，点击"提交"，新建应用成功且自动与当前元服务工程关联。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/yHZ5rAibRj-duZYjFc9hGw/zh-cn_image_0000002796999578.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=996AAC1DFA5001CF2784D2E5C834950DB70BABC99C6DCD49B8C7FCCCBE7CB62E)
2. 元服务关联成功后，插件会与您确认配置的签名类型（调试签名/发布签名）。

   * 如后续需将元服务推送至真机运行调试，建议选择"调试签名"，插件将为元服务配置调试签名。

     > 注意
     >
     > PC必须连接真机后才可配置调试签名。
   * 如后续计划直接打包元服务进行发布上架，建议选择"发布签名"，插件将为元服务配置发布签名。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Yf5pr9pZT3mll-OuBajk-w/zh-cn_image_0000002825599485.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=2335772C02D1F5596A8027AD4C78065E4B1C8907F644A3B66FEE4DFDFAA0DB40)

### 关联已有的元服务

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/DG0fcOCfQzCms4f8Q76UfQ/zh-cn_image_0000002825519519.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=C402FF6D322CB611B5E81F23073E759E6980F29FA458ACF7FEA5F5EF56CCDBE1)
2. 在"关联应用"页签，点击"关联应用"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/QYUEAyCLRMuiBQ6MnkE3pg/zh-cn_image_0000002797159520.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=F49604E88745DDFAAEAD87A6E24159B9B300E25FD6484E01C13145B7319DAFD1)
3. 选择HarmonyOS 开发者中心上元服务所属的团队以及元服务名称，点击"关联"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/0QeZ-kH2TDy5SYEfJ0RnCg/zh-cn_image_0000002796999580.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=2320B85FF81E8B0D57BE95708537AA2F24BCE0C1980EE7E6F2868790422E9484)
4. 应用成功关联后，"当前应用"区域将展示应用的详细信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/gQnXSsKQR0yjemqT3m67bA/zh-cn_image_0000002825599487.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C169D5A2E3AEE6548202102D010A2066EFBF3C4DCB8645C8882FB8F30D4772B)

### 关联新建的元服务

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/qE3NIE7sQwGhPLCkr4ePGw/zh-cn_image_0000002825519521.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=9927D89B8FBCFD53F5841ACF13019DDC9A88384CA7CAC51FB5DDE488FA0DA4FC)
2. 在"关联元服务"页签，点击"关联元服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/XyHJSEXISyWwnI2Ze7vEXQ/zh-cn_image_0000002797159522.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7B99593BDD9EBC684CAA2DF4B815E5D03156632FA7FD7910789A825A5F9B4D9)
3. 点击"创建元服务"，浏览器将打开HarmonyOS 开发者中心控制台页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/KDw3yVp_QhulSFy3615hzA/zh-cn_image_0000002796999582.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BEFD6AC5EA2056BB8284FC10A5F739F174A71A3271CE237E444F8C1769BD0BB)
4. 在"应用开发基础信息"页面，填写待创建的元服务名称，分类仅支持选择"应用"，完成后点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/ur5fRWeRTT65vTQJ9Ghvqw/zh-cn_image_0000002825599489.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2943E3DE969F6D1BBEED7FA1282EB892BEA03739BF8EA804A3FA54A4D13CEF6)
5. 进入"所属项目信息"页面，为元服务选择所属的项目后，点击"下一步"。

   * 如需将元服务添加到已有项目，点击下拉框进行选择。

   * 如需将元服务添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/xBCKsUFVQ-eRHunyYDplbw/zh-cn_image_0000002825519523.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B2851689925C5B48677424F1191512DDEE7D01980E734D1E123A1151CE07ED7)
6. 进入"云开发数据处理位置"页面，设置或管理项目的数据处理位置。

   * 如项目尚未设置数据处理位置：

     * 点击"启用"。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/6HgRVuUdSKSb-280__h56Q/zh-cn_image_0000002797159524.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCEE748A23C41126D2B19546A06A84D891F8CCC268734084C9889D89EBF7C893)
     * 在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/O2cQ1QyfTLmm5cT_XXm8nw/zh-cn_image_0000002796999584.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDDD5AC781024924E081099C645DD3060FAFB2D3CDE662FC2FB666DB443F5534)
   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/TEmif8PQSuq-Lpy1CaWVHA/zh-cn_image_0000002825599491.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CC8C948FC749B328DBF9EC4220DD04CB2873043D61AAEFF2913EA59F25A057C)
7. 点击"确认"，元服务创建完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/MsOt58UCST6yRISbDpy8FA/zh-cn_image_0000002825519525.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AF630484FCBCA3437611CBAE37FFCE44FB378CFFAC05ADCFB9CB96336552594)
8. 返回HarmonyOS开发助手界面，点击"关联元服务"，选择正确的团队和刚刚创建的元服务，点击"关联"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/lyIOyZGcQqiM6KgwfX2XZA/zh-cn_image_0000002797159526.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=725834CC65060CB78F89391B7135CFEABFD7F622306E0A4F28206EE27BF29C16)
9. 界面展示元服务的详细信息，表示元服务已成功关联。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/YIlk8_jSTwqyADrKo0GMtw/zh-cn_image_0000002796999586.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B5965EEA71BAE1CD3574FB3DF484FAC93E7B4BC6F02F020C8B133A63DECCE2A)

## 运行元服务

### 在模拟器上运行元服务

1. 在插件对话框中输入类似下述提示词：将包推送到模拟器上运行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/37yOeW39RlWW5hcs5FW1xA/zh-cn_image_0000002825599493.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=115A2AE89612DCA73617D1CB4CDB6E8D6D83EEF614A6BFC271A7A382F8806AD6)
2. 插件将拉起DevEco Studio中的模拟器运行元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/w3BGwVXARyihFuc4pP0PqQ/zh-cn_image_0000002825519527.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D64A3FE38FE63785043346B52DD21ABA30E13777C6355F42D0A67BC63CCE9D9)

### 在真机上运行元服务

1. 确保真机已与PC连接，且真机上已安装ASCF引擎（在负一屏或华为应用市场搜索"元服务ASCF示例"，点击运行，系统会自动安装）。

2. 配置应用签名。

   * 打开插件配置界面，在"关联元服务"页签点击"添加签名"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/ZWKXGOvrSK-YI9ttgJWOCA/zh-cn_image_0000002797159528.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=971570D9A9E91F2236A908A6F12AE6F534D4A0710BF95D01F70D71FE0C06E6DD)
   * 输入签名信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/t3Gs9Rt-SsyWyCvYIxL_cQ/zh-cn_image_0000002796999588.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=737BE0D950226D9EC9BB6F5CBAC614CC2DCB507AD8B33E673DCBAB2CBB32D454)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/7aVpm87ORTinDOCT5PHa9w/zh-cn_image_0000002825599495.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAA6174631E4C24B6134361C056FC0D0FD8E03148A7444A43E013ABC0AABF571)

* 插件将元服务推送到连接的真机上运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/xd_9hR8kQ9eveyBBCXdkXw/zh-cn_image_0000002825519529.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C191AD1294217ABBDE47ECA7D7330E0FF49554AC8334B5E90D0D17B815A3819)

## 上架自检

1. 为元服务配置发布签名。

   * 打开插件配置界面，在"关联元服务"页签点击"添加签名"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/wQRIZaYVRVuY0KgyKvbL1g/zh-cn_image_0000002797159530.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=9846D921132F9720576812740229A94FC98EE7A9E68334AD0E9979BB4148E0AB)
   * 输入签名信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/sv_XCBZ8SSi9QQkRYZwWLA/zh-cn_image_0000002796999590.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=D415570AC05BD49D049974F81FA04FF935E76F5E056AFA0483FCE6517BBED568)

     |参数|说明|
     |:----------|:-------------------------------------------------------------------------------------------|
     |密钥密码|输入密钥密码，必须由大写字母（A-Z）、小写字母（a-z）、数字（0-9）和特殊符号（`~!@#$%^&*()_+|[];:'",<.>/?）中的两种以上字符的组合，长度为8-32位。|
     |签名类型|选择发布签名。|
     |证书名称|输入证书名称。 **说明：** 每个账号仅支持创建3个发布证书。|
     |Provision名称|输入Provision名称。|
     |签名存储地址|选择签名存储地址，默认存储在当前工程的.cert文件夹下。|

2. 在插件对话框中输入类似下述提示词：帮我打包用于最终上架。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/c-75CdsURqiByynde02aGg/zh-cn_image_0000002825599497.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BF6E02876B2600A54E68A1817AAD9FC8246BB965E9C192C80F6FD151656CB0F)
3. 等待"待办清单"中各任务的执行完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/KdSA0vHsRZO6p43GE5PXag/zh-cn_image_0000002825519531.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0EE11DF813920829FACF9B7A3E97063DE2129A49595508D49C964CDA0D002CC)
4. 进入资源管理器界面，在"build > outputs > release"目录下获取带签名的元服务软件包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/bYuXQmhyTzWG2K1iQkeYxA/zh-cn_image_0000002797159532.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=027B358B73030F1B49AEF55FD3A3AA56BB3F0CD5E550549F925494E42321B3B5)
5. 打开插件配置界面，在"关联元服务"页签的"上架自检"区域，点击文件选择按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/ZAsr7l3-RyS_UHvo2oNF0A/zh-cn_image_0000002796999592.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=587EC327EB615DD46A82B3549B234E5B92B638B6FD1A8854E6764CC2FBFC0602)
6. 选择刚刚编译生成的带签名的元服务软件包，点击"提交自检"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/CfYjkaIvSce4sdB-E_SAbw/zh-cn_image_0000002825599499.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA95A72B9A21E08A2403D1C15D0B4009C1FFD11D2D66161E142230BBBD44D8B4)
7. 等待自检结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/qOzH-PkYTaSXfetsiE0joA/zh-cn_image_0000002825519533.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=300FAE38BE0720983698A8AC75F6A5B6324D88D7E4B4FAF87AA3A66687B892A0)
8. 报告生成后，点击"报告"可查看详细信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/4BlsBl7hT5eGrjN8xxiHqw/zh-cn_image_0000002797159534.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6F09B614C44096EF8E7E6156FF3C59E29A4B05293260D6644CFC53F5F45F640)

