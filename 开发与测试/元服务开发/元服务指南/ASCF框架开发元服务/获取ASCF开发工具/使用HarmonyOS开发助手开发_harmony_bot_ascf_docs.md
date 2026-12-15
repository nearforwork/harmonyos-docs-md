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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/h8gz9LFhQ5CNtGRFiq5BRA/zh-cn_image_0000002807303160.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=63BCC8F99959E7EDB75DD71DDE7F214F808652EC4E9CE7ABB426EE209B558BF3)
2. 在顶部搜索框中输入关键词"HarmonyOS Dev Assistant"，找到插件"HarmonyOS Dev Assistant for VS Code"，点击"安装"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/w_JBKDo6RSKTX8x8zZe8WQ/zh-cn_image_0000002835422891.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F417F2F2979F1CA6A88FD71097DF33828C4626A23D244F5270DFC018BC7D9DBE)
3. 点击"信任发布者和安装"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/xPEbcHJORI-JSbMs7trcFw/zh-cn_image_0000002835582873.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DC281639D34E4E20944AAA4964438271AE8799EE9D3BD81677373098F547B55)
4. 等待插件安装，完成后左侧活动栏将展示插件图标。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/nh01mt_4TN2-AOnRdoCy_A/zh-cn_image_0000002807143228.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2896DADE34E881DF4C41D443012292941A28BE794FC971B104088DCDF75CE2DB)，点击图标，打开HarmonyOS开发助手登录界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/5sPa8brFQ6Gw8n6TqUAa_w/zh-cn_image_0000002807303162.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9428E6DBD99EC6A0B805BAABF525FC2D3FF3D327CC2B2AF702801F9D7AF15764)

## 登录插件

使用HarmonyOS开发助手，需要使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-verification-introduction-0000002752607793)的华为开发者账号登录。

1. 点击插件主界面"华为账号登录"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/3AXvUGX1TCWsC1ObCvF-Hw/zh-cn_image_0000002835422893.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=46D91655190AB16DDEE2951A4EC9A91BABC84984247D2CD6C4C50AAF95E33F50)
2. 在弹出的账号登录页面，输入已实名认证的华为开发者账号信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/9XRaLdOWTY2tsKC08952iQ/zh-cn_image_0000002835582875.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE2D6613ACF69950AD4F80841A56FEA028BF083D40251E9DBF776E39B9A257BA)
3. 返回编辑器，此时若当前账号团队尚未签署插件相关隐私声明与使用条款，点击蓝色链接阅读协议内容后点击"同意"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/sjcPv6YcQYa3fQXBklGRZw/zh-cn_image_0000002807143230.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A85C7B09DC1C89EC41BA32CBC04178673C9182BA624A459C7CA5C870D970DA93)
4. 进入主界面，接下来您需要先[对插件进行必要配置](#配置插件)，方可正式使用插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/252pFIFfRgCkNwxgodCaUQ/zh-cn_image_0000002807303164.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D83F67775B15E8CD417BA37C82BAB38510A861CFA28ADB31CDF1D85C62C13C3C)

## 配置插件

在正式使用插件前，您需要先配置AI模型与DevEco Studio安装路径。

### 配置模型

1. 首次登录插件，界面会提示您当前未配置模型，点击"去配置"链接，前往模型配置界面。

   > 说明
   >
   > 后续如需修改模型配置，可点击插件右上角设置按钮进入模型配置界面操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/UjKppXRUR8Wt9B4ajgN7MQ/zh-cn_image_0000002835422895.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEE72906C7DF80A5D32B96FD9532E33F141B5A79DF5B41F0E9429702172DDE55)
2. 进入模型配置界面。通常您可以通过供应商添加常见的模型，如您需使用的模型不在供应商列表内，可通过URL添加。

   * 方式一：通过供应商添加

     1. 在"通过供应商添加"页签，点击"添加模型"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/3B-mxx84SFqH7VBfX6KPIA/zh-cn_image_0000002835582877.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0D806E6FFD65793EFF12879AD2569504D9DCB3AC1EE5D2F71EA640E9890F60C)
     2. 选择供应商，并输入对应的API Key，点击"保存"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/R8_hSxSBSi23-5iMqz8rmg/zh-cn_image_0000002807143232.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FFB7CEB4A86924D2349825DE93201AD43D79B3197A3E2E571AF45A2DB4BA615)
   * 方式二：通过URL添加

     1. 在"通过URL添加"页签，点击"添加模型"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/Fu6GRtydRJGHfgm623GXiw/zh-cn_image_0000002807303166.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B49FE5FA236FF7FF280C07585A8AD7EF1A1A3715564E680CBE28555505110660)
     2. 配置模型的名称、协议、URL、API Key和模型，点击"保存"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/8yfzKhR-RU6nxrlH3YGEWA/zh-cn_image_0000002835422897.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F92982CF62BEDFD82B46629C4A279EBEB46C101B277670C934D98A318CC08D6B)

   > 说明
   >
   > 多设备适配的多模交互验证功能可执行UI效果比对验证，显著提升适配效果，强烈建议您使用此功能。此功能要求配置多模态大模型（如Kimi-K3、MiniMax-M3）。

### 配置DevEco Studio安装路径

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/VSC_dEJSR6mbJT_szOwp5g/zh-cn_image_0000002835582879.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9999CF6DB5F9593E12709710D092BA1A66E6A685E0C23D79C7719AB77F429638)
2. 在"基础配置 > 安装路径"栏，设置本地DevEco Studio的安装路径。

   > 说明
   >
   > Mac上可以手动复制DevEco Studio安装路径保存：打开Finder进入Applications应用列表，找到DevEco Studio图标，右键选择Show Package Contents，进入应用内部目录。选中Contents文件夹，按住option键并右键选择Copy Contents as Pathname，即可获取到DevEco Studio安装路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/IBQt-LemQbOzYWnlylTBjQ/zh-cn_image_0000002807143234.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FEBD9910A684FE63B9589EAE20FB3607A19879C2D4D7BF118C9F6AA05B1AE56)

## 转换小程序项目为ASCF项目

### 前提条件

* 已[登录插件](#登录插件)。

* 已[完成插件的配置](#配置插件)。

* 如果需要运行到模拟器上，确保DevEco Studio已安装所需要版本的模拟器。

### 转换元服务

1. 在VS Code中打开待转换的工程的上一级目录。

   例如，待转换工程为"xiaochengxu"，则打开其上级目录"project"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/EundlYYdRrO2kOb_ZHu1dg/zh-cn_image_0000002807303168.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A8B2C4622AADBC8511971BC61AEF4ABE3CAE5F55CFA269C8CED0A502B63B0C2)
2. 进入插件界面，在左下角切换模式为"元服务转换"，在对话框中输入类似下述提示词：当前是一个XXX小程序，帮我转换为ASCF元服务工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/o-fGw6T4SQuXrXEcf6IoCQ/zh-cn_image_0000002835422899.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB85EDBDEAD7FF1F86864CA5EED501E95A76763407CAA5986E475660E1D3D758)
3. 等待"待办清单"中各任务的执行完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/RBfze8ZcS8CdmWMxFrZahw/zh-cn_image_0000002835582881.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8EA58CF127CD343984F9A6EC11E9054836B443833F2240161D19A2B2CAEAB20)
4. 进入资源管理器界面，查看转换生成的元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/QwaHZFDzSlmLUXZeNFIECQ/zh-cn_image_0000002807143236.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0ED3222B93FF42C4E0B1DC4E3666E781CB5E3FED9DC18A25050E159B5EFEF39)

## 关联元服务

将生成的元服务工程与HarmonyOS 开发者中心上的元服务关联，支持通过对话关联已有的元服务，或通过工具面板关联元服务/新建一个元服务进行关联。

### 会话中关联元服务并配置签名

元服务构建编译过程中，插件会自动引导您进行签名配置。

1. 如当前元服务工程尚未与HarmonyOS 开发者中心上的元服务关联，则对话框会先弹出关联元服务卡片。

   * 如HarmonyOS 开发者中心已存在待关联的元服务，选择元服务所属的团队以及元服务名称，点击"提交"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/l76TbbqOQ0ymuuuPYABjrg/zh-cn_image_0000002807303170.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=893EB4BEE3E9052354129EBB324E2377513A8F82D9942C89B14D32394CC0F003)
   * 如需新建一个元服务进行关联，点击"新建应用"页签，选择团队、应用类型、应用名称和分类、项目，点击"提交"，新建应用成功且自动与当前元服务工程关联。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/9Lx9NtDgSxGcehpNNvlrTA/zh-cn_image_0000002835422901.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C4849C204AFD3582FB7B4338BDFF29A9F67F3421260C9DFE38220ADCECB7C55)
2. 元服务关联成功后，插件会与您确认配置的签名类型（调试签名/发布签名）。

   * 如后续需将元服务推送至真机运行调试，建议选择"调试签名"，插件将为元服务配置调试签名。

     > 注意
     >
     > PC必须连接真机后才可配置调试签名。
   * 如后续计划直接打包元服务进行发布上架，建议选择"发布签名"，插件将为元服务配置发布签名。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/4SoIoe84TLm_Esukuxom7Q/zh-cn_image_0000002835582883.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AA1EB34E91A015C260B466EB50F8039DEF51414496EB3B62593A46EEE41E6F0)

### 关联已有的元服务

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/1FlBueDtSeGXRSvLEcUmlQ/zh-cn_image_0000002807143238.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A2B4D82FF011731CB90E250FFB9DE78E9C325281EBDA7C10167C7ACBB9B26BC)
2. 在"关联应用"页签，点击"关联应用"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/Xjfhn3jtTraYYJZlNxEndg/zh-cn_image_0000002807303172.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B92F8FB2EB17C44918E69C7239939B3070E74B656CFBB62CF9CE1E183C3B57B)
3. 选择HarmonyOS 开发者中心上元服务所属的团队以及元服务名称，点击"关联"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/utqBkTnySdyxlDTfWlyZwQ/zh-cn_image_0000002835422903.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3A308B38022CEEE9982D4C1DFE2D587DBB44FAE584FB32EF48047FC08AFC04B)
4. 应用成功关联后，"当前应用"区域将展示应用的详细信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/Glz_MPoUR6SN2vWuqLZSjg/zh-cn_image_0000002835582885.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E35DB1B920AB394E35088A7079FAD5B96769B6809A7EA5C9CA69FEF55CA3D9E)

### 关联新建的元服务

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/7cHxLRQjTOO2XmMo7XvnfQ/zh-cn_image_0000002807143240.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5EEB34C54A7F892BC5CCEF7302BACB584258559C8D6FADBF98ABE1D13D8671D)
2. 在"关联元服务"页签，点击"关联元服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/QBLsIx_QSQG7sO_LQ_bqyQ/zh-cn_image_0000002807303174.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4C45D9F6C1A2370C1AE0BE104DA914F7D97F85DDD56EF57F6452BEB9DD55E5B)
3. 点击"创建元服务"，浏览器将打开HarmonyOS 开发者中心控制台页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/8QPQYFklTjOLclVfhQ2tEw/zh-cn_image_0000002835422905.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC24DA9C18FF7537D8E69F6B58921523E85DB93624F74BBFE129B4A2996AFB94)
4. 在"应用开发基础信息"页面，填写待创建的元服务名称，分类仅支持选择"应用"，完成后点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/w83g1TfHSn-Jnc8X0lA6aQ/zh-cn_image_0000002835582887.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=28F7EC166B3C9FAC26E2485C39C13FD9EBE26048F09DC4CAFBEF2BC6AE6E578B)
5. 进入"所属项目信息"页面，为元服务选择所属的项目后，点击"下一步"。

   * 如需将元服务添加到已有项目，点击下拉框进行选择。

   * 如需将元服务添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/QzOMoQ_PQFqh5JPBVInHEg/zh-cn_image_0000002807143242.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=30EBBCC5362AA663ED18C261CB3AA0849AE4843757FE9157C3CEC5D1A4916B6B)
6. 进入"云开发数据处理位置"页面，设置或管理项目的数据处理位置。

   * 如项目尚未设置数据处理位置：

     * 点击"启用"。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/Lsc2JRR8SVqS1V8BLgFR8w/zh-cn_image_0000002807303176.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD61E6B4853966F3418232DF60489450B9DFC8830015F1A4F09F1B9FB1605791)
     * 在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/f2chfuMcQ3iKlGvmYu_hFg/zh-cn_image_0000002835422907.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CB624B575F7057179D4C557D3315A62533E564A061FCC5908E8A50118B6EA33)
   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/PCjeibCWT92BukuCdYwKdA/zh-cn_image_0000002835582889.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1ECC000FB524F42B06BEDF785382C90307524181B8454D1728F3AA9C293CA96)
7. 点击"确认"，元服务创建完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/sQmPOFWrS0GeyZtneT1B6g/zh-cn_image_0000002807143244.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ACD58AEB1175EDA014DD846AD87599F2BA44BAC1004A2BC808087292C3119D2)
8. 返回HarmonyOS开发助手界面，点击"关联元服务"，选择正确的团队和刚刚创建的元服务，点击"关联"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/wNRCIHfmT5-tDXj6OljCCw/zh-cn_image_0000002807303178.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B254D96632E3417F10D9D9E080FAD4A18DE697C64FD04F60A2E29369C525291)
9. 界面展示元服务的详细信息，表示元服务已成功关联。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/9gFkkq1qTb2pGa-LHCCR8Q/zh-cn_image_0000002835422909.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E119C7EE12F3A61EB81ABFEF3D30010244B1050EFBBE9FF3893ED2B53CC99A7)

## 运行元服务

### 在模拟器上运行元服务

1. 在插件对话框中输入类似下述提示词：将包推送到模拟器上运行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/bNc2dVeaQEqfLHAW5YCwQw/zh-cn_image_0000002835582891.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=18CC0AA82FFE1ED79AD304BE0D1F4A36CFA31BC688F638B4DCB68B3F97252D5A)
2. 插件将拉起DevEco Studio中的模拟器运行元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Y316TIc1QL-TxPuiMwELrg/zh-cn_image_0000002807143246.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=C184B1EC1F1CD1C1297488EBE123F1AA7A278E6DD0310221DEC2E0E6EAF1F893)

### 在真机上运行元服务

1. 确保真机已与PC连接，且真机上已安装ASCF引擎（在负一屏或华为应用市场搜索"元服务ASCF示例"，点击运行，系统会自动安装）。

2. 配置应用签名。

   * 打开插件配置界面，在"关联元服务"页签点击"添加签名"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/6rZmXylmRHOUbpH-kjAoHQ/zh-cn_image_0000002807303180.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D640A66441BA5A8C93127E2F89B0DA4EFF86A3007F3B033D61C4E0C07E80C10)
   * 输入签名信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/D4GzR12dSEuPUmrA2pHOyg/zh-cn_image_0000002835422911.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BBD6E692BC12E3A0F1998EC459A8F9D65E7139478C9EF2387A2D223B12908DA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/NhT14WySQ72wqy3ewIeN-Q/zh-cn_image_0000002835582893.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FEC3EB1318B38D520C64D45E91179746DF73CEB590367C8BFF47A64E0FF6191)

* 插件将元服务推送到连接的真机上运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/laCVcu49Se2nOHkY5FLoSA/zh-cn_image_0000002807143248.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5F4ECB32AA786465697E83A292A1A8F2AFA12ACD55721B3AE43ED821B0DD9AB)

## 上架自检

1. 为元服务配置发布签名。

   * 打开插件配置界面，在"关联元服务"页签点击"添加签名"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/fHNvk9JkRUGd3eWQMcbYhA/zh-cn_image_0000002807303182.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFB9C57FABD07C30F7887A1AAFC1C5F7DF4EF0E873E3B7862A19D2AD07510FC8)
   * 输入签名信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/m21PFbPaSxyyHh0fQQtvig/zh-cn_image_0000002835422913.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E5F764B2395542FC1022A31F452E5D1D861D61238574C42E890551007E1E849)

     |参数|说明|
     |:----------|:-------------------------------------------------------------------------------------------|
     |密钥密码|输入密钥密码，必须由大写字母（A-Z）、小写字母（a-z）、数字（0-9）和特殊符号（`~!@#$%^&*()_+|[];:'",<.>/?）中的两种以上字符的组合，长度为8-32位。|
     |签名类型|选择发布签名。|
     |证书名称|输入证书名称。 **说明：** 每个账号仅支持创建3个发布证书。|
     |Provision名称|输入Provision名称。|
     |签名存储地址|选择签名存储地址，默认存储在当前工程的.cert文件夹下。|

2. 在插件对话框中输入类似下述提示词：帮我打包用于最终上架。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/Djmc97NnQmSbBxdEKFMs4w/zh-cn_image_0000002835582895.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=092C01B033B3C761A80D5770055A1C13CFF016B644D9C83C45E3D346A7C6CDC6)
3. 等待"待办清单"中各任务的执行完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/flijOnBKQN6sWsqrsE9Lww/zh-cn_image_0000002807143250.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=235E503E424C3FD4848565AF267BDA1E7845BA425E75AAE7FA3205DB9C51E9E5)
4. 进入资源管理器界面，在"build > outputs > release"目录下获取带签名的元服务软件包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/zoucJ5ULT-qrqCyEoKt7SQ/zh-cn_image_0000002807303184.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=89F45FE3A485B26BCC1A857CA72947CDB25ECCA6CC5C117C001C0D6822BCCD11)
5. 打开插件配置界面，在"关联元服务"页签的"上架自检"区域，点击文件选择按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/DJW4EChURqKU1Rtndl7yZg/zh-cn_image_0000002835422915.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A74A15C3C5C2CC1B6826EEE4713F5C1FCED4AC17D095D0EC13C237EE94E3B6C2)
6. 选择刚刚编译生成的带签名的元服务软件包，点击"提交自检"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/7JtU1dAxRZmM5glZhsZyvA/zh-cn_image_0000002835582897.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C5C913458239294F21919367C92859982FD62333AEDFE77D058BB3A110203EE)
7. 等待自检结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/Ee37bIKmT7K4GKbEJCtc7A/zh-cn_image_0000002807143252.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=98E3DD9EDE3FE4F1A9A65291ADF13B352F2C5A267BBAF0CC4E54B3C792C993D8)
8. 报告生成后，点击"报告"可查看详细信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/fuRg-sTWQSS0FhjawsqSVA/zh-cn_image_0000002807303186.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D105ED60D7841C25AB3CAC648CBACD063174D3C882ABE7E4BED02A2DF0878319)

