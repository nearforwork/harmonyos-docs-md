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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/qpnBXDZFTliCR01ntd8Z3w/zh-cn_image_0000002462973802.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=702028AC9D89AC7B65AD6A88B359728EDF54FB9879D56B4B4738942DA28C4B27)

### 配置工程信息

1. 在工程配置界面，配置工程的基本信息。 其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建一个新的工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-create-new-project#section181328285169)内对应的指导进行配置。

   |参数|说明|
   |:--------------|:----------------------|
   |Device type|该工程模板支持的设备类型，目前仅支持手机设备。|
   |Enable CloudDev|是否启用云开发。云开发模板默认启用且无法更改。|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/4GIbcwYGT_K9ZukqEI5YaQ/zh-cn_image_0000002547465643.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E30086145B04A81E1C83CEB07E1229DA1227BC549EC24A45564EECA58494B558)


2. 点击"Next"，开始关联云开发资源。

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的同包名应用关联到当前工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击"Sign In"，在弹出的账号登录页面，使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-account)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/Cax_3vZHSi276Qu-V5lb1g/zh-cn_image_0000002214858793.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE45CE1B438990D0936ED730B01070DDBC1559E64AAA569838968FC835BD2F4A)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/LlOA3fU6RMqMtWCEJ4Ttjw/zh-cn_image_0000002179338404.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2FADDBDC26550F67A5C2E381255BC32F089D4830177F3434C0584EEA455DB64)
2. 点击"Team"下拉框，选择开发团队。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/PrnnzbbTSwOKRkr-BdaDjQ/zh-cn_image_0000002500639597.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4731675680F8249E40524EA8EEC46A3220A89B206B4770F548B129E04FF5C64)

3. 关联应用。 选中团队后，系统根据工程Bundle name在该团队中自动查询HarmonyOS 开发者中心的同包名应用。

   * 如查询到应用，选中该应用，点击"Finish"即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/SMWpFyEsQoCDIQEFFEfS5A/zh-cn_image_0000002214704349.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5C24D6621961605B2927C73F71D78438C2ACAA2A8AD328A7E6C5CA731E932F0)

   * 如查询到的应用尚未关联任何项目（即为游离应用），则无法选中。请先[将游离应用添加到项目下](#section152521927193013)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/BzfZcEm9Q5iLyfDN0oz6zQ/zh-cn_image_0000002179498144.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4910F0E1B300638D73696243798A717B5F6C0E66CE157433070AED02B701939)
   * 如果查询到的应用所属项目尚未启用数据处理位置，请点击界面提示内的"AppGallery Connect"[设置数据处理位置](https://developer.huawei.com/consumer/cn/doc/app/agc-help-datalocation-0000001160439813)。设置完成后返回DevEco Studio界面，点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/3KHXCuW_R0KxRAkFsw2BGA/zh-cn_image_0000002495893905.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FDACDD6E057861657BE93F477907F95CA8C5C42A78BD00C80A1786DA3BBFE4A)刷新当前APP ID列表，即可看到设置的数据处理位置。 注意
     > * 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含"中国"。
     > * 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在"中国"站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/T6vokeQdQNCY3eUi5okVHA/zh-cn_image_0000002495893753.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B04A502B30AD2CF0675D10FD83DDBD85CB4A2263537E9E893BEC2D2339EA6242)
   * 如查询到应用但出现如下提示，表明查询到的应用类型为元服务，与当前工程类型不一致。请修改以确保当前工程与HarmonyOS 开发者中心同包名应用均为HarmonyOS应用类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/z1f-kexrS66g0D4W3ITNkg/zh-cn_image_0000002462815550.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=33BC06B25F05C7C329F3854EF04772F76CE5EDC80D0CF46344F876460F5AB76D)


   * 如在当前团队中未查询到同包名应用，请先确认填写的包名是否有误。
     * 如包名有误，点击界面提示中的"go back"返回工程信息配置界面进行修改。
     * 如包名无误，则表明当前团队尚未在HarmonyOS 开发者中心创建与当前工程包名相同的应用。您可点击界面提示中的"AppGallery Connect"，[前往HarmonyOS 开发者中心进行补充创建](#section397317130308)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/EKFFuPnkQxGWVlfyPbnCPw/zh-cn_image_0000002214858765.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=52F35AFF5A74D45402745D205F2D5FF2A2C2EF0867D337A525068A8C3911E10D)

     完成以上操作后，DevEco Studio即可获取到同包名应用信息。选中应用后，点击"Finish"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/hoSn90uTRoKzQ9Ibr_Ri2g/zh-cn_image_0000002214858801.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE5ED3F39E74DA8189A9F8F8A19C0C124F40B52758262E92B2649EE20E14BBD0)
4. 如您所属的团队尚未签署云开发相关协议，点击协议链接仔细阅读协议内容后，勾选同意协议，点击"Finish"。 说明
   >
   > 只有账号持有者和法务角色才有权限签署协议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/yRnQhtSMSX6uIi7Nk1fPOw/zh-cn_image_0000002179498108.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CA390C127B7B972B0EC15C93A216A1543219254CD9554E6143C59403793CC4F)
5. 进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行"ohpm install"，云侧工程会自动执行"npm install"，以分别下载端侧和云侧依赖。 说明
   >
   > 若云侧执行"npm install"失败，请排查是否尚未[配置NPM代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/01P-o6TAQx68wxBaMieT-A/zh-cn_image_0000002179498148.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D64BC3076E8290B2F68A57B4DB8332E3886535A4BE3CD9C166089B68AC47A42)
6. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/0oZUped4QpOzWz1RynR6_g/zh-cn_image_0000002214704397.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A90D6C524F18476D02B6A76730C42C1FC9A91E5EBFF4FE8A0046D141BB3D8775)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/1sQzoTAlQy6h-zTm1MwHwQ/zh-cn_image_0000002214858825.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C7447B5B6CD73C2F34557D38D16535EFF532B43A420FDAFBD2F955904513613)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的应用开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/f6Jh98M0RnGB7ZUSvvoqRQ/zh-cn_image_0000002279845320.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=667AFA87D23E93D444117114B7F18273E002E8A6FC32F5C52489D7E81EC4C213)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  * dataentry：用于存放数据条目文件。 该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为"d_Post.json"的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/2Gz9NckFQ1SDdLbO_DSlxw/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=79B771A79F6887E0C51481CE2FB922CBEFF8EF8658EE52295F580572A5ACACEF)
  * objecttype：用于存放对象类型文件。 该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为"Post.json"的对象类型示例文件，内含对象类型"Post"的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/KZReiT8NS9uiLjonSlIuBw/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C08F6B3FE810C0AADA55F9E1B07A2CADA5077E2BC37758740138B83C8AD4FE2)
  * db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。 该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象"id-generator"，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/1FnX2Ky7SlCxrU9WceReIw/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F34B60196F99240EEDD29BD19164CB2F1928A5A1ED0C038420D34B551086EC2E)
* node_modules：工程同步时执行"npm install"生成，包含"typescript"和"@types/node"公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了"typescript"和"@types/node"公共依赖。
* package-lock.json：工程同步时执行"npm install"生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心应用管理

### 从DevEco Studio补充创建同包名应用

如创建工程时，发现尚未在HarmonyOS 开发者中心创建与工程包名相同的应用，可进行补充创建。

1. 点击界面提示内的"AppGallery Connect"，浏览器打开HarmonyOS 开发者中心页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/hjLvSZEwR_OH1sKbR7xtnA/zh-cn_image_0000002214858733.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B0DC21042B2AF50872C78E2D1D79241A709AF3DC9FBF9042E0AF642883B77B8)

2. 在"应用开发基础信息"页面，填写待创建的应用信息，完成后点击"下一步"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/Gq2rtOjjR0iC4-oICHFGRw/zh-cn_image_0000002312627449.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1B056B0777F187492D93895C90C7F0ACCF72831071DC79041EA890816DD3F9B)

   |参数|说明|
   |:---|:----------------------------------------|
   |应用类型|创建的HarmonyOS应用形态，默认与您本地工程类型保持一致，不可更改。|
   |应用名称|应用在华为应用市场详情页展示的名称。|
   |应用包名|从DevEco Studio中带入自动填充，且不可更改。|
   |应用分类|请选择普通应用或游戏类应用。 > 说明 > 应用分类设置后不支持修改，请谨慎选择。|

3. 进入"所属项目信息"页面，为应用选择所属的项目后点击"下一步"。
   * 如需将应用添加到已有项目，点击下拉框进行选择。
   * 如需将应用添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/x0dnOGP3RumRPuZNQZ-t0w/zh-cn_image_0000002312628981.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD5F3D3FFA6E8D55274BE9D730DF5793AEA5F6316A176CB5DB1B0BBAA171812A)

4. 进入"云开发数据处理位置"页面，设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击"启用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/pcuv7o0cTryJvF7eU3bj9A/zh-cn_image_0000002312516673.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC851D9F158217A7ABA611B01C0ED909C4CB6BCC110E45DA9FA5CF2491EC3204)

     2. 仔细阅读提示框的文字说明后，在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。 注意
        >
        > 启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/3zmmD_T8SyWwMzIU2ZJojQ/zh-cn_image_0000002214858805.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1552DF6D63F000A16C3A5507EA07EC5A5735E30866F7E6892BAD9424D8E90FE8)

   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/MdMvN-eMSVe7bieeGTK62w/zh-cn_image_0000002312630869.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6152D34BCA994AD3C2B4213FBD8FF6FDA5651C86A6CC521B4A17763DFC625D4)

5. 点击"确认"，应用创建完成。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/_ApmlgibTAufvBSfgJRZ7A/zh-cn_image_0000002214858821.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=59B025352CA245BB8D0BB97718C97C03548C16D960CA67FF056D27096BFB903D)

6. 返回DevEco Studio，可看到界面已获取并展示了刚刚创建的应用信息。若不展示，可点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/0WoZ1PVRRaS6aysyeICRlA/zh-cn_image_0000002500745449.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B1792DA5B9706B741BE65ECB34FD5C8B9BE363344F48CCCDB96365C13F00B95)刷新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/ojLq2juOSZ-cDxDOBLRSkA/zh-cn_image_0000002179338492.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F3A25F06F03C022B52AA0D6BDE82A64DF955ECF3DC6C3C08688241BD58C1F0B)

### 将游离应用添加到项目下

游离应用指未关联任何项目的应用。创建工程时，如需要关联的应用为游离应用，则您需要将该应用添加到您的项目下。
> 注意
>
> 应用与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击"Not associated yet"，或点击界面下方提示内的"AppGallery Connect"，可打开HarmonyOS 开发者中心"开发与服务"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/b_NExioKRNWslKmeISfSGw/zh-cn_image_0000002214704437.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=18B92AD581C060B44F3F0B854AD9465D34B1D3ACE8A4691671F405D8C66111E7)

2. 点击选择希望为应用关联的项目，或者点击"添加项目"新建一个项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/GKH0Ei9XSau3tQHDUnAV9Q/zh-cn_image_0000002496495517.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2F81A6510979F1DEBCE3D40ED0F2B301D9749F31E3A172EB8E9BD4CF08D801D)

3. 如选择了新建一个项目，设置项目名称，点击"确认"。 如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/wBlx4o9bR1mFC5c2hnmHWA/zh-cn_image_0000002214704389.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D0D88EAAA4EB11966F59D6F52FA375D6AD4707879C0163988195AFE668681CB)

4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击"启用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/lAFo5tNqQvWX5yCGjpM9Gg/zh-cn_image_0000002214704417.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B6C269A476A4F6309B62EA80F85A456A80AEA76829840F0649A23D27279F50F)

     2. 仔细阅读提示框的文字说明后，在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。 注意
        >
        > 启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/8pA5godSR_6vq27L4-esVA/zh-cn_image_0000002179338436.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=595F0BB068112D5E7772F6AADA57E91BEBCD0686F64837325F6EA8645041EA86)

   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/pOKH-r4tQ82hKO_jU84M8g/zh-cn_image_0000002179338464.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3F078332E90B8C32D84EF3D67BCCBE708A3C713FA4F6829F3E3B37450C231EE)

5. 点击"确认"，应用成功关联项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/j_LXqM5YRraryxWuDqUl2A/zh-cn_image_0000002179498200.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D4045DB1278F660C43A04628B0EA68824F34EB0A9BB87500E588C950E9F878E)

6. 返回DevEco Studio，可看到应用已关联上了项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/FFHL0vvrRaWdzTZFxZzy0w/zh-cn_image_0000002214858777.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3278F001BA970ED511904543E5AFB5801690F49A587D4363A1A983D1E7FBF348)

