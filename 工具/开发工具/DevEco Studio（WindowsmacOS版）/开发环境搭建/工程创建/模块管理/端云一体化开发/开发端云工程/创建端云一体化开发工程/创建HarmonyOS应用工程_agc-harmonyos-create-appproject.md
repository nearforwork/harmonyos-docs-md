# 创建HarmonyOS应用工程

## 新建工程

### 前提条件

* 您已完成[开发准备工作](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-prerequisite)。
* 您已使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-account)、且注册地为中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）的华为开发者账号登录DevEco Studio。
* 请确保您的华为开发者账号无欠款，账户欠费将导致云存储服务开通失败。

### 选择模板

1. 选择以下任一种方式，打开工程创建向导界面。
   * 如果当前未打开任何工程，可以在DevEco Studio的欢迎页点击"Create Project"开始创建一个新工程。
   * 如果已经打开了工程，可以在菜单栏选择"File > New > Create Project"来创建一个新工程。
2. 在"Application"页签，选择合适的云开发模板，然后点击"Next"。 说明
   >
   > 当前仅支持通用云开发模板（[CloudDev]Empty Ability）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/4RLHWQmATr-Oo5OyIf_DwA/zh-cn_image_0000002462973802.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E75FC57F138F70B449C85967A461400F45EBEFC4E06A9345E80A45DA65ED606)

### 配置工程信息

1. 在工程配置界面，配置工程的基本信息。 其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建一个新的工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-create-new-project#section181328285169)内对应的指导进行配置。

   |参数|说明|
   |:--------------|:----------------------|
   |Device type|该工程模板支持的设备类型，目前仅支持手机设备。|
   |Enable CloudDev|是否启用云开发。云开发模板默认启用且无法更改。|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/UQXavskLSBicex7I9OfSuw/zh-cn_image_0000002547465643.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0369089D60BBE7D4903DE2656B1788BC23CE8C7CF8D2F23EC208346958E4FAE)


2. 点击"Next"，开始关联云开发资源。

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的同包名应用关联到当前工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击"Sign In"，在弹出的账号登录页面，使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-account)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/u_rbqHsRTJKKU7y_CIa6aQ/zh-cn_image_0000002214858793.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=224393916A79165ED2131DB246B1C91E1970DFFA225AB4C733DA6DD5296DC7C8)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/BRgyi6yBQa6ZIJqymeL9dQ/zh-cn_image_0000002179338404.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE6D5AA45D8DE900F6F16796ED0E65549F64FE715B15BCAE7C0AABE76EEB55F8)
2. 点击"Team"下拉框，选择开发团队。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/WYl0rmscT7-jAQYDSh5OOw/zh-cn_image_0000002500639597.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=268D49C71089C39E2507D8733A98C405345F575EDA77F2D5A39FAC6FED3CCDDE)

3. 关联应用。 选中团队后，系统根据工程Bundle name在该团队中自动查询HarmonyOS 开发者中心的同包名应用。

   * 如查询到应用，选中该应用，点击"Finish"即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/pOVVGZnOQuOCJOiOck2_8Q/zh-cn_image_0000002214704349.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=F21F00900E5ED9DF91FCDC6DD4C75C9A8BD812734CFCD30E016905599B04A980)

   * 如查询到的应用尚未关联任何项目（即为游离应用），则无法选中。请先[将游离应用添加到项目下](#section152521927193013)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/7RObijCjRmqwlPAoq8-J2A/zh-cn_image_0000002179498144.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BAB5ECDA5BDC0B89D20AC4D8F3BCEFB50B243EB37A823AB9E9AFD0A5D2ADD21)
   * 如果查询到的应用所属项目尚未启用数据处理位置，请点击界面提示内的"AppGallery Connect"[设置数据处理位置](https://developer.huawei.com/consumer/cn/doc/app/agc-help-datalocation-0000001160439813)。设置完成后返回DevEco Studio界面，点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/b24qzr-MRleZVlo7xU9EMQ/zh-cn_image_0000002495893905.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FB01F651FE3C9A7EBB98AB31FE36E24C72B970653A1C9DF2C1443321ED01A82)刷新当前APP ID列表，即可看到设置的数据处理位置。 注意
     > * 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含"中国"。
     > * 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在"中国"站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/-zMZsj7fSBKT5YYligx3CA/zh-cn_image_0000002495893753.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=18A820879163FFB6A441925F43BF019DFF1CE07AE34C6638EDFE6D77941C8E83)
   * 如查询到应用但出现如下提示，表明查询到的应用类型为元服务，与当前工程类型不一致。请修改以确保当前工程与HarmonyOS 开发者中心同包名应用均为HarmonyOS应用类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/Sf1bpEhRTeyEN_di2mjqUw/zh-cn_image_0000002462815550.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E5332AE06F8AA5ABE8B76959AA02487E96A614306840B89E66BE7B815C96EC0)


   * 如在当前团队中未查询到同包名应用，请先确认填写的包名是否有误。
     * 如包名有误，点击界面提示中的"go back"返回工程信息配置界面进行修改。
     * 如包名无误，则表明当前团队尚未在HarmonyOS 开发者中心创建与当前工程包名相同的应用。您可点击界面提示中的"AppGallery Connect"，[前往HarmonyOS 开发者中心进行补充创建](#section397317130308)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/jSLcbUuzQ1622JhRNCDNsg/zh-cn_image_0000002214858765.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=5150A9D08F68AB4E9E8ACA347A470D059A91C433D3C7108B0A7C358E4C497F14)

     完成以上操作后，DevEco Studio即可获取到同包名应用信息。选中应用后，点击"Finish"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/BBqw0jybQKaq_ahIlXtz6g/zh-cn_image_0000002214858801.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=579DCB71FDBAB017C08F6B3D9CAAC6E7A26D0DA16F48810CCBA360E2782F6F38)
4. 如您所属的团队尚未签署云开发相关协议，点击协议链接仔细阅读协议内容后，勾选同意协议，点击"Finish"。 说明
   >
   > 只有账号持有者和法务角色才有权限签署协议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/9LhJAETRTb2ZIyb1PLaKGA/zh-cn_image_0000002179498108.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=5133CDD5DEFE089FDBA9A5089663ED75FD8F13892C4FC7D6ACF8836DD8977BEE)
5. 进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行"ohpm install"，云侧工程会自动执行"npm install"，以分别下载端侧和云侧依赖。 说明
   >
   > 若云侧执行"npm install"失败，请排查是否尚未[配置NPM代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/BObgYFlZSPunm1kEX-kreg/zh-cn_image_0000002179498148.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F99CB71F0BC3010C868F69C2F3C36399C540961AE7E806D59BF37779BEFF4D4)
6. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/VdO-XnHGQYifJjBbB3kZ_A/zh-cn_image_0000002214704397.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9312EAFAE052C3DC0EC50CD1ABED4DF9A27185E0DAB34188043F0A9FB04769D)

## 工程初始化配置

当您成功创建工程并关联云开发资源后，DevEco Studio会为您的工程自动执行一些初始化配置。

### 自动开通云开发服务

DevEco Studio为工程关联的项目自动开通云函数、云数据库、云存储等云开发服务，您可在"Notifications"窗口查看服务开通状态。
> 说明
>
> * 如服务开通失败，您可通过[CloudDev云开发管理面板](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-console)快捷进入HarmonyOS 开发者中心进行手动开通。
> * 如云存储服务自动开通与手动开通均失败，可能是账户欠费导致。请您[检查账户是否余额不足](https://developer.huawei.com/consumer/cn/doc/app/agc-help-set-balance-notify-0000002247531780)，[补齐欠款](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-account-recharge-0000001126625360)后再前往HarmonyOS 开发者中心进行手动开通。

## 端云一体化开发工程目录结构

端云一体化开发工程主要包含端开发工程（Application）与云开发工程（CloudProgram）。

### 端开发工程（Application）

端开发工程主要用于开发应用端侧的业务代码，使用通用云开发模板创建的端开发工程目录结构如下图所示。

"Application/cloud_objects"模块用于存放云对象的端侧调用接口类，"src/main/ets/pages"目录下包含了云存储、云数据库和云函数页面，其他目录文件介绍请参见[工程目录结构](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-project-structure)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/QOr-gPk0TFiMDnQtPCoaeA/zh-cn_image_0000002214858825.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5BBBDCDAF88D6B2C638C85A050999174C71331A1C8E613AFF4E160845A8731D)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的应用开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/7Yh_kOgVSs20SYpDZeF2bw/zh-cn_image_0000002279845320.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A5F1DA8D0ADC53DF5C46D52F78785B87E1F131F4D60D3122407C8166E0D85A5)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  * dataentry：用于存放数据条目文件。 该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为"d_Post.json"的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/cs9xescASfKzQRVDl5nbHQ/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FC9381F947EBAAF0E777A0CB565F08EAF50FF76F7D5FCC40EDE0D921E2E88FC)
  * objecttype：用于存放对象类型文件。 该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为"Post.json"的对象类型示例文件，内含对象类型"Post"的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/MUMiwDS0THuFk-wn_mHlEA/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E68AD0FCABEEF268EB63B531FA06D86F298630E7D76BB00723C735AE024A3AA)
  * db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。 该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象"id-generator"，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/eczN57tIT9uyyDOfUWdZJQ/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCA638E6B0E393BF7E61378F49FA653D9D564DFD6212DFC0074C12FE6D40DF0A)
* node_modules：工程同步时执行"npm install"生成，包含"typescript"和"@types/node"公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了"typescript"和"@types/node"公共依赖。
* package-lock.json：工程同步时执行"npm install"生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心应用管理

### 从DevEco Studio补充创建同包名应用

如创建工程时，发现尚未在HarmonyOS 开发者中心创建与工程包名相同的应用，可进行补充创建。

1. 点击界面提示内的"AppGallery Connect"，浏览器打开HarmonyOS 开发者中心页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/BugcgGU_R2yUmZTu6p9Gkg/zh-cn_image_0000002214858733.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=580BBB4EFF856722A4A94B887DD26751ADE4FA031850DF282BCBBAC8A57F4F1F)

2. 在"应用开发基础信息"页面，填写待创建的应用信息，完成后点击"下一步"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/Ra7tSYPCTEmMyxaTtTta2w/zh-cn_image_0000002312627449.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BA6C099A107C9F12E60321DA8095D30726233A5453C5D9A5069E28D10BC3847)

   |参数|说明|
   |:---|:----------------------------------------|
   |应用类型|创建的HarmonyOS应用形态，默认与您本地工程类型保持一致，不可更改。|
   |应用名称|应用在华为应用市场详情页展示的名称。|
   |应用包名|从DevEco Studio中带入自动填充，且不可更改。|
   |应用分类|请选择普通应用或游戏类应用。 > 说明 > 应用分类设置后不支持修改，请谨慎选择。|

3. 进入"所属项目信息"页面，为应用选择所属的项目后点击"下一步"。
   * 如需将应用添加到已有项目，点击下拉框进行选择。
   * 如需将应用添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/mkVnOAWRTcS1e-ftFJYTWQ/zh-cn_image_0000002312628981.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E2C1D15353A0EBB1DC30DFB7F854D8BD1C4572D8F4D1EE668D2C5513DE55168)

4. 进入"云开发数据处理位置"页面，设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击"启用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/KUd-3lvXS6K7Zds4DiTMsw/zh-cn_image_0000002312516673.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=B822484B2E69C7F73D4FEEBA24DCCCB812EDA7DA0CDA1393512DE75DD0216E1A)

     2. 仔细阅读提示框的文字说明后，在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。 注意
        >
        > 启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/g0x05uvkQXmG5pn_x7OqgQ/zh-cn_image_0000002214858805.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BFE14EBDCAF8B30AD7E43E1D04818591AC31850BB1B9A080F0E3DB2EAF3A0F7)

   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/kifOHcTiTIq5-01Fy2-3TQ/zh-cn_image_0000002312630869.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=E22A642B7501CA02D823BE324F0EA96174006F2DF95DA1CCDD115DE60AC5B5C9)

5. 点击"确认"，应用创建完成。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/iBk4h0DxRE2vP6Yy1np5kg/zh-cn_image_0000002214858821.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDCFE89FD001E167460B895A9D8CBE8E98C2FB74DC4F3854FD0713CFCC4B3279)

6. 返回DevEco Studio，可看到界面已获取并展示了刚刚创建的应用信息。若不展示，可点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/JGESe7-8SISzcxB61UbT_Q/zh-cn_image_0000002500745449.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=BECF27A408CB1C4BD14E943D77E608D2AA39DD59060A5D6EDFE330385E20DC64)刷新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/rJnzBYrQQGOV1XxClkGAuA/zh-cn_image_0000002179338492.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=463205B423EC5ED4390B9E4B840ECCFCD655639E5C34972A8E0562D5B88F8E77)

### 将游离应用添加到项目下

游离应用指未关联任何项目的应用。创建工程时，如需要关联的应用为游离应用，则您需要将该应用添加到您的项目下。
> 注意
>
> 应用与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击"Not associated yet"，或点击界面下方提示内的"AppGallery Connect"，可打开HarmonyOS 开发者中心"开发与服务"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/8d_005EqRcmJWEzMZOShdg/zh-cn_image_0000002214704437.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=B65501E4017155BBE96D8A227B8DAB5A872B40F23A1678AC735272B4E22FC246)

2. 点击选择希望为应用关联的项目，或者点击"添加项目"新建一个项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/sJWj-7H5Rz2lBzEOvmOBUA/zh-cn_image_0000002496495517.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF2045115CED7DD10802D72054347C0D51EB0FF00D6CBADAED88C3E3C3470B85)

3. 如选择了新建一个项目，设置项目名称，点击"确认"。 如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/gtQNQJ69SEW-XLwYBaRXWw/zh-cn_image_0000002214704389.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAE1B156A061C2DE8888BEE003CFE19A49FFDE747643C8AC9F66688941CC5BD3)

4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击"启用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/poMHCzU0StiIh8WvNnVNWQ/zh-cn_image_0000002214704417.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=9177A78B90D3FE8292333F95305800075E84FC1C634AE7F48C227796C81098D0)

     2. 仔细阅读提示框的文字说明后，在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。 注意
        >
        > 启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/qnaUs7ozS8uPJfLmFKT41g/zh-cn_image_0000002179338436.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=19D05D8685936B1B002284234566BF816DB2A8BAB39CCAFEA26D2E0E7EDCE34D)

   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/eMF9PDrySY2gMOGlQYM9mA/zh-cn_image_0000002179338464.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E2CCB5EC214370ACE4C7015D3968034714C05E770AE5725C71A3A61CC28C071)

5. 点击"确认"，应用成功关联项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/kU20O2IyQuawOg4UcsAetQ/zh-cn_image_0000002179498200.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=2001A1F790D22040BFF87899F3BAE509801459F47452263DE9A16C545B6DFCF5)

6. 返回DevEco Studio，可看到应用已关联上了项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/dMgY6uxGS7yESKyb8JQLjQ/zh-cn_image_0000002214858777.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC177635AC4D642B1BBA332E789D9C3D983EF3CF3C15755AFB069D95129342B4)

