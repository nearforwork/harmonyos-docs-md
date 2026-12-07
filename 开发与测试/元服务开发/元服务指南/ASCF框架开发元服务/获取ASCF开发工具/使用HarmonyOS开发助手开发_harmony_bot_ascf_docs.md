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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/BPZsLJdPTT6foSoEjkGYKw/zh-cn_image_0000002800717128.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F2066831A9E6F1557F703CEB6E5AC4BDA59BA2A6284A17D3E723440DAB16274)
2. 在顶部搜索框中输入关键词"HarmonyOS Dev Assistant"，找到插件"HarmonyOS Dev Assistant for VS Code"，点击"安装"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/VP1uQjPrRDiW8Klo9zHoFw/zh-cn_image_0000002800557194.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC4506CAC9A7C8A3E15E3A3D8EE6D735747F7FD48C19AC749B06AC3083BCF692)
3. 点击"信任发布者和安装"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/rJriSBpmSyeIltGD5RTj-A/zh-cn_image_0000002829237001.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=78EBBE7AEC9E43ADD32DD5795D27794DECFAE75CD540ED81DAF73122667B0F94)
4. 等待插件安装，完成后左侧活动栏将展示插件图标。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/RbRQNATMREO9QQdN5x1SFw/zh-cn_image_0000002829117067.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFF2903219ABF09CB89A0DB91F71D020721D33BF530E6A1B94CAC131FF1D153C)，点击图标，打开HarmonyOS开发助手登录界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/_kIxKxItQpGKf5ueM3h4XQ/zh-cn_image_0000002800717130.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB02170615A3ECD08AE097E2B37D27EFE71D1FA766376AAC8D5540ADE722B6F4)

## 登录插件

使用HarmonyOS开发助手，需要使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-verification-introduction-0000002752607793)的华为开发者账号登录。

1. 点击插件主界面"华为账号登录"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/GkVJvQGoSn2myzNkJzp7aQ/zh-cn_image_0000002800557196.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A1F945EDDF6A0881358C8CD3604D5C960A12000E621E1E6B88ED5D4BC1F9C12)
2. 在弹出的账号登录页面，输入已实名认证的华为开发者账号信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/MSiwSlx2TEOYYFs_YxHLpg/zh-cn_image_0000002829237003.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD76DF76EF26B09D5F794CDF62777E42478A1D195B4EAEFD758FC6937678694D)
3. 返回编辑器，此时若当前账号团队尚未签署插件相关隐私声明与使用条款，点击蓝色链接阅读协议内容后点击"同意"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/gIBS-NnuSReE9woGsgvUDQ/zh-cn_image_0000002829117069.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7296A2247F70CECFBDADAA6D1801B2D87974A8DFFB80D54EFDA020324B2C707)
4. 进入主界面，接下来您需要先[对插件进行必要配置](#配置插件)，方可正式使用插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/U5Ya5IySQRmGF8f4vjQRmQ/zh-cn_image_0000002800717132.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=86F6D4FE2A716BC56D11C4F8604BB489720D0C2F04EDAC4D41312541B9779C97)

## 配置插件

在正式使用插件前，您需要先配置AI模型与DevEco Studio安装路径。

### 配置模型

1. 首次登录插件，界面会提示您当前未配置模型，点击"去配置"链接，前往模型配置界面。

   > 说明
   >
   > 后续如需修改模型配置，可点击插件右上角设置按钮进入模型配置界面操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/XhYglIz0TBeUEXeiucgVag/zh-cn_image_0000002800557198.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=69F2FCB9AC0787154C8B809C88A1B4C0BE53705AD75031B3F035684756382D43)
2. 进入模型配置界面。通常您可以通过供应商添加常见的模型，如您需使用的模型不在供应商列表内，可通过URL添加。

   * 方式一：通过供应商添加

     1. 在"通过供应商添加"页签，点击"添加模型"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/I_UC-mhDTY6cq3WW6SG3Bw/zh-cn_image_0000002829237005.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A0D9159775E6423F07F513DA097F29948F06C3CA698DAD05862C20ADE2DCF35)
     2. 选择供应商，并输入对应的API Key，点击"保存"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/otWzuAg3Q7u_ZqOlaGYHOg/zh-cn_image_0000002829117071.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9D574B52AAB85A506878FE4451484586F5AB68514CBD6BCEDA70DD55280D050)
   * 方式二：通过URL添加

     1. 在"通过URL添加"页签，点击"添加模型"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/gsncoVR1Q1K7XvBqz9B40Q/zh-cn_image_0000002800717134.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B7FC74A362BBB73B15A17F87CED206A6EABF5331BEE6963F23351DADA459F2B)
     2. 配置模型的名称、协议、URL、API Key和模型，点击"保存"。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/w5ZRnzdYQJy_iqX9lcTssw/zh-cn_image_0000002800557200.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7C225748F7E41AAAF8859B34F168558A8EB56B5057899A3BB0C9737B12C3D78)

   > 说明
   >
   > 多设备适配的多模交互验证功能可执行UI效果比对验证，显著提升适配效果，强烈建议您使用此功能。此功能要求配置多模态大模型（如Kimi-K3、MiniMax-M3）。

### 配置DevEco Studio安装路径

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/HNQg8WfZTjq-EINaDmb9mA/zh-cn_image_0000002829237007.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5D267485C4A1785C9ACE5829184C6458C33F78A5D96F7525706A1384487F8CD)
2. 在"基础配置 > 安装路径"栏，设置本地DevEco Studio的安装路径。

   > 说明
   >
   > Mac上可以手动复制DevEco Studio安装路径保存：打开Finder进入Applications应用列表，找到DevEco Studio图标，右键选择Show Package Contents，进入应用内部目录。选中Contents文件夹，按住option键并右键选择Copy Contents as Pathname，即可获取到DevEco Studio安装路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/1QeyN1NcQ2uothiCoPkj5g/zh-cn_image_0000002829117073.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=51C22EF2C3F664804EF7E2FB3C2BB625D73E04259870A14052FF1AD07C250E8A)

## 转换小程序项目为ASCF项目

### 前提条件

* 已[登录插件](#登录插件)。

* 已[完成插件的配置](#配置插件)。

* 如果需要运行到模拟器上，确保DevEco Studio已安装所需要版本的模拟器。

### 转换元服务

1. 在VS Code中打开待转换的工程的上一级目录。

   例如，待转换工程为"xiaochengxu"，则打开其上级目录"project"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/2WIxdyVITtKbshOcMqDJbA/zh-cn_image_0000002800717136.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFA64EE6650E469B7232FDB29F3D05B9FFBAA13056510FA6D35BFA95EFBD97A9)
2. 进入插件界面，在左下角切换模式为"元服务转换"，在对话框中输入类似下述提示词：当前是一个XXX小程序，帮我转换为ASCF元服务工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/gNEcfZ8YRtaxgfMei73lRw/zh-cn_image_0000002800557202.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=61B63FB200EB4751CB975BE44857B68C54AB47EC73B5FC5287C260C7C9AA6978)
3. 等待"待办清单"中各任务的执行完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/iWUGilMQQWSqQ1orPJ70Kw/zh-cn_image_0000002829237009.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CF7A6997C0D9644A3308F13C819044118CC20BF45BC96E23783C05A77A2D5AA)
4. 进入资源管理器界面，查看转换生成的元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/qe8mYABFRHKlHmhyzCBUwA/zh-cn_image_0000002829117075.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=90704BE699827AC6F0E1BA368C0848E3ACC0C02D2A1C50298210193C52F935E0)

## 关联元服务

将生成的元服务工程与HarmonyOS 开发者中心上的元服务关联，支持通过对话关联已有的元服务，或通过工具面板关联元服务/新建一个元服务进行关联。

### 会话中关联元服务并配置签名

元服务构建编译过程中，插件会自动引导您进行签名配置。

1. 如当前元服务工程尚未与HarmonyOS 开发者中心上的元服务关联，则对话框会先弹出关联元服务卡片。

   * 如HarmonyOS 开发者中心已存在待关联的元服务，选择元服务所属的团队以及元服务名称，点击"提交"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/2nDYJX0TRseIePv7q_z3GA/zh-cn_image_0000002800717138.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB31983F63B5FE4B184A82B877F14BE77759B1839CEAE09AA1E1DD0DB0CD8690)
   * 如需新建一个元服务进行关联，点击"新建应用"页签，选择团队、应用类型、应用名称和分类、项目，点击"提交"，新建应用成功且自动与当前元服务工程关联。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/QNKFJb50Rcm3GX3JjKex8w/zh-cn_image_0000002800557204.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=453C4D972E0509A81EEA79D20B5CCDD4153B6ABF6753D8CF70A74F750356D294)
2. 元服务关联成功后，插件会与您确认配置的签名类型（调试签名/发布签名）。

   * 如后续需将元服务推送至真机运行调试，建议选择"调试签名"，插件将为元服务配置调试签名。

     > 注意
     >
     > PC必须连接真机后才可配置调试签名。
   * 如后续计划直接打包元服务进行发布上架，建议选择"发布签名"，插件将为元服务配置发布签名。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/iG30vHlESeyGTwFEqqmzEg/zh-cn_image_0000002829237011.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=E575FFD9883DA9DA18B057FB1CA0D4902F81E7C4FA241A9C6B5500D34A921189)

### 关联已有的元服务

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/zNFp64c4R1a-91ZSxun3Rw/zh-cn_image_0000002829117077.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF9772D35EDEDD0714EF949FB0D0DDA32068938940B1FEEE5318A42E1990D267)
2. 在"关联应用"页签，点击"关联应用"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/92qhPFsDR3aaH_h3XbVv0A/zh-cn_image_0000002800717140.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=E996E5FA0F37D5686CC92921DA1D619764591BD1F635B334317DAECD1D40B0E9)
3. 选择HarmonyOS 开发者中心上元服务所属的团队以及元服务名称，点击"关联"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/l8yLheRWSKy0NitH7_aInw/zh-cn_image_0000002800557206.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDE20AF15CC2E9A7C2AAA082AA7030CD6AD2B95EEE4D4CB8301CD392D3723B35)
4. 应用成功关联后，"当前应用"区域将展示应用的详细信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/edJU-Wm5TO-qmqn1aTS8KA/zh-cn_image_0000002829237013.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B4EB2064AAFF43045108C76807CC8E2D5668BC1AEC996FCB8DDF77E522BFD35)

### 关联新建的元服务

1. 点击插件右上角设置按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/JmzHbwknRAi8Bjy4cqFhSw/zh-cn_image_0000002829117079.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3AF4DA5C8A9E2388788E95AA7681128F61B1FBFA19D8128533EAE7C6B7DED1E)
2. 在"关联元服务"页签，点击"关联元服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/lcS_jeVIRgKuwGuSJhPzhw/zh-cn_image_0000002800717142.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=E36B78F13F20EC3441CAC2A96F6979FDA43F4A9FA0065B60D5B4A48C70A1AA77)
3. 点击"创建元服务"，浏览器将打开HarmonyOS 开发者中心控制台页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/UFKVLTUXTFe810P1CualSA/zh-cn_image_0000002800557208.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=874F541259FD8A536F9BE85C0C9D83F296CA87B4CF8E7A0B288A6293177FA3BF)
4. 在"应用开发基础信息"页面，填写待创建的元服务名称，分类仅支持选择"应用"，完成后点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/LS2zPgBYSHyCEzq5hF-jHA/zh-cn_image_0000002829237015.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D836560BF70CDE2E03564E00503974622D18234B6A7C9821245DEE735C7D8DC)
5. 进入"所属项目信息"页面，为元服务选择所属的项目后，点击"下一步"。

   * 如需将元服务添加到已有项目，点击下拉框进行选择。

   * 如需将元服务添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/cLXcw5JLQAeF5wwHV-08CA/zh-cn_image_0000002829117081.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2B1E760FABF55DC1588EFD7C9F9069763E06616FA70B35120333E3DE43A1D6F)
6. 进入"云开发数据处理位置"页面，设置或管理项目的数据处理位置。

   * 如项目尚未设置数据处理位置：

     * 点击"启用"。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/a0ql2J22Slig1PuClaExGw/zh-cn_image_0000002800717144.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=F343E763F4DB44CF61B7C90611A372F817660F0B80DD0730FADE69BCC474AA42)
     * 在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/tyxM_1Z8R9uRHI0VWTG3iw/zh-cn_image_0000002800557210.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=B82D9DD7B0EBDAF1AEED156792656643B4F8DDAFD0144597A11C3880D52256A1)
   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/XB37GeiDTZKRGXgpyfFwSg/zh-cn_image_0000002829237017.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=27FADB844CAFBAC5E5322956539E9534EEBAF08433651D00A230EEF90100A327)
7. 点击"确认"，元服务创建完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/inY0XValTXqiS8yOifFCWQ/zh-cn_image_0000002829117083.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2C51294330C6C12C2624D5028A388CABD94CF08CF0DCFEF4255816E075975F2)
8. 返回HarmonyOS开发助手界面，点击"关联元服务"，选择正确的团队和刚刚创建的元服务，点击"关联"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/fmiAMzC8R_mhrvXNjvjM1g/zh-cn_image_0000002800717146.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=48E7FF8BDDD2A790003F6759D13E9B68D88447B6E3F22679C2CDA03D7D37316E)
9. 界面展示元服务的详细信息，表示元服务已成功关联。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/i6bOfilLTD2DVpS7VtyC0Q/zh-cn_image_0000002800557212.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=71B907A8324045175C152E52EF9C38E718B9515030A44E3FC69365779C59A3D0)

## 运行元服务

### 在模拟器上运行元服务

1. 在插件对话框中输入类似下述提示词：将包推送到模拟器上运行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/ID-p_ngxTcC1iObnZ1t0-w/zh-cn_image_0000002829237019.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=A12F6B6DB16B3A324719154831B159230BE0D7CB8C7FF7659A34FEBD320A91B3)
2. 插件将拉起DevEco Studio中的模拟器运行元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/KXP90GT_RC63TxFadtD2DQ/zh-cn_image_0000002829117085.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=C27E2137582181CCA59170E258A56A11C94C6BCFDEBD836398EB28B8F001842B)

### 在真机上运行元服务

1. 确保真机已与PC连接，且真机上已安装ASCF引擎（在负一屏或华为应用市场搜索"元服务ASCF示例"，点击运行，系统会自动安装）。

2. 配置应用签名。

   * 打开插件配置界面，在"关联元服务"页签点击"添加签名"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/nexgYQGqT-qkkT1Zdzg_uA/zh-cn_image_0000002800717148.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DADF5D0914F78DE61A9E574D32DF20385710C2F277F1CA1BC958F17BF66DEA0)
   * 输入签名信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/g6-y-PtUSbKln-QZhOIcNQ/zh-cn_image_0000002800557214.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC71B576846125B32013F5DBC46522DC85AB1868FF3CF6588FF99B9B94AC0737)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/GPelPJ-_Q82-emyDfseShw/zh-cn_image_0000002829237021.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F2F54070D544E2868305D9DB4C0FF719BB72812FEF65E7DE8C3A68821818977)

* 插件将元服务推送到连接的真机上运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/GnBoeKSjTuezz4Yjn9-wpg/zh-cn_image_0000002829117087.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=387D4FD70036CD5B608B76DB6465ABBAB4E7616FB4D2FB922427C2086EA707FB)

## 上架自检

1. 为元服务配置发布签名。

   * 打开插件配置界面，在"关联元服务"页签点击"添加签名"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/f0TXPniWTpy7asPXsPpK7w/zh-cn_image_0000002800717150.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD153A9B940EE6077C59EAFCEE82A6BABB7A480E56D52EC2A897717DF495EC62)
   * 输入签名信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/9isdJNFMRW-EkJC_TFplTg/zh-cn_image_0000002800557216.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3E667C16AF9F260913E760DCD19B4E3A89051ABC9F11C27AA0350EA5F1608F9)

     |参数|说明|
     |:----------|:-------------------------------------------------------------------------------------------|
     |密钥密码|输入密钥密码，必须由大写字母（A-Z）、小写字母（a-z）、数字（0-9）和特殊符号（`~!@#$%^&*()_+|[];:'",<.>/?）中的两种以上字符的组合，长度为8-32位。|
     |签名类型|选择发布签名。|
     |证书名称|输入证书名称。 **说明：** 每个账号仅支持创建3个发布证书。|
     |Provision名称|输入Provision名称。|
     |签名存储地址|选择签名存储地址，默认存储在当前工程的.cert文件夹下。|

2. 在插件对话框中输入类似下述提示词：帮我打包用于最终上架。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/Om7Z-buGQjiv-evOuoSRJQ/zh-cn_image_0000002829237023.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E599E7EB726DD9D6C62DE468DA47BBD824289E12CB09E0DF09998859742A914)
3. 等待"待办清单"中各任务的执行完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/LnH0-wS2QUypTM31eM8ugw/zh-cn_image_0000002829117089.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=21179855D1A3A310E2ABBBD1DFE01E2EBDD04E02A14F047BF4F8C96FD9CF8305)
4. 进入资源管理器界面，在"build > outputs > release"目录下获取带签名的元服务软件包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/6nFsUtvXS0ic5j0I_5BEFw/zh-cn_image_0000002800717152.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=39B9E4D787CB66D9062A7F0D9954AC25043AD20F21B1B2EBE0A7077BFD138C4B)
5. 打开插件配置界面，在"关联元服务"页签的"上架自检"区域，点击文件选择按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/IqdSUQraS-aJnstG9onCVw/zh-cn_image_0000002800557218.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E78926FB8D65F038E5FE85F63E0D6C6673EEFBC07BE1822531756557924E40F)
6. 选择刚刚编译生成的带签名的元服务软件包，点击"提交自检"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/7o6ouE9aQ9uxO_Ktq-jcqQ/zh-cn_image_0000002829237025.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=F83D042A9CB2BBD06872B6A65A7B86B1920DD03AF98E94080358DD414D83C98B)
7. 等待自检结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/JUrzm9L2SA2CSbHPGSo7OA/zh-cn_image_0000002829117091.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=9694CCE3A9D45F825BCD23CEA9FC281C40FF924567B716F728AB53B465E1A4C0)
8. 报告生成后，点击"报告"可查看详细信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/iAvnBXHJTzarQVTfCypqvA/zh-cn_image_0000002800717154.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D7214E0A0426BF42ACDD476D8B0E19D879CCD0CB40B145C7154D2BA4B5EC43D)

