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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/YU4uL_S8SjuCxoqCjU35Eg/zh-cn_image_0000002462973802.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D70563608D799A412EF30227B7FFCC60DED1279DAB0089566E2BC02F41407D0B)

### 配置工程信息

1. 在工程配置界面，配置工程的基本信息。 其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建一个新的工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-create-new-project#section181328285169)内对应的指导进行配置。

   |参数|说明|
   |:--------------|:----------------------|
   |Device type|该工程模板支持的设备类型，目前仅支持手机设备。|
   |Enable CloudDev|是否启用云开发。云开发模板默认启用且无法更改。|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/5LeYvNPFRzShLThl4y9Y2w/zh-cn_image_0000002547465643.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5297F6B3A889E02550C951904FD155AD40E593223B9100B27CF64020E254BAC0)


2. 点击"Next"，开始关联云开发资源。

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的同包名应用关联到当前工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击"Sign In"，在弹出的账号登录页面，使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-account)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/1lQEP5uBT5ifS0GXPmEHAQ/zh-cn_image_0000002214858793.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2F82B8CE08CD557550BF70DD1EA76AC0A610A9BAEE983CAA1D48ED6E193D053)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/wQQV_AILRCSwVTTimb598g/zh-cn_image_0000002179338404.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FF10B166BBFB5274E4AF4E10F6744A22D873164E9C865222245A3DB8824D195)
2. 点击"Team"下拉框，选择开发团队。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/PGtwXW7ATF-sUX45dfSTdQ/zh-cn_image_0000002500639597.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E3E1DBDBD14935C1EE09DF5E7A618221C82121BDB3960A9D9F1330E4A201161)

3. 关联应用。 选中团队后，系统根据工程Bundle name在该团队中自动查询HarmonyOS 开发者中心的同包名应用。

   * 如查询到应用，选中该应用，点击"Finish"即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/WUlEGYlUQjGvfoyflithIw/zh-cn_image_0000002214704349.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1F70FC4A2146448D0D680BCE500E8BB702E077F32B8A5D708E071A02BC06838)

   * 如查询到的应用尚未关联任何项目（即为游离应用），则无法选中。请先[将游离应用添加到项目下](#section152521927193013)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/Pp66M0eIQN2cg_GIu4Xp6A/zh-cn_image_0000002179498144.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CDE8483DEF40789DA41515EF7A7E880BCE6CEA529D502952E545AC6AE548B06)
   * 如果查询到的应用所属项目尚未启用数据处理位置，请点击界面提示内的"AppGallery Connect"[设置数据处理位置](https://developer.huawei.com/consumer/cn/doc/app/agc-help-datalocation-0000001160439813)。设置完成后返回DevEco Studio界面，点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/NBZ_H3ViScK8P-r29GW1mQ/zh-cn_image_0000002495893905.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=26FD543E1F28DC653140B07F276AB1430643AA0ECCE8273041C1A5962295F3F2)刷新当前APP ID列表，即可看到设置的数据处理位置。 注意
     > * 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含"中国"。
     > * 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在"中国"站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/uxFLwWGtTE6BLQWpXdr6jw/zh-cn_image_0000002495893753.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2889E53DA757F04F30BA7D94BC39444AE43BEF1FEB3F211924426FA6992A544)
   * 如查询到应用但出现如下提示，表明查询到的应用类型为元服务，与当前工程类型不一致。请修改以确保当前工程与HarmonyOS 开发者中心同包名应用均为HarmonyOS应用类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/M0gy_wO_QnKzaHTN219LDg/zh-cn_image_0000002462815550.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E93D7A799BF4C76D4F6472F4086FF01BE5CE8AF7B2F590D2D44508ED3CCBC724)


   * 如在当前团队中未查询到同包名应用，请先确认填写的包名是否有误。
     * 如包名有误，点击界面提示中的"go back"返回工程信息配置界面进行修改。
     * 如包名无误，则表明当前团队尚未在HarmonyOS 开发者中心创建与当前工程包名相同的应用。您可点击界面提示中的"AppGallery Connect"，[前往HarmonyOS 开发者中心进行补充创建](#section397317130308)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/8ZI7zY0nSDyn1yY8_9Y7yA/zh-cn_image_0000002214858765.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=41DED8B8D78DD245EE64F3D99B871B8C7B5922EB242BAE843CECCB0AFA4BFF8A)

     完成以上操作后，DevEco Studio即可获取到同包名应用信息。选中应用后，点击"Finish"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/pn_TeI3ERC2HR6HCOkDZ-w/zh-cn_image_0000002214858801.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9FC894E6F41870D1A05C320516192B682F70CCB1B70897F1B142748E79555B2)
4. 如您所属的团队尚未签署云开发相关协议，点击协议链接仔细阅读协议内容后，勾选同意协议，点击"Finish"。 说明
   >
   > 只有账号持有者和法务角色才有权限签署协议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/o239z0yWQoi6kr74vOUSWQ/zh-cn_image_0000002179498108.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=8996EA65F1B0D8A3D2FBF4FF1462A12A57A5B7FCE4E5E5E8BCC8CC3C12B3C779)
5. 进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行"ohpm install"，云侧工程会自动执行"npm install"，以分别下载端侧和云侧依赖。 说明
   >
   > 若云侧执行"npm install"失败，请排查是否尚未[配置NPM代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/DJdcommVQZqg5o24bmkgNQ/zh-cn_image_0000002179498148.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFB397256FFA5B26F83F177167FBD7DC1D9825E02B49CE9D1595D4F1976E2688)
6. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/tjzFGu3OTPSB9wmCYHiekw/zh-cn_image_0000002214704397.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=31C4AE3444E5CC5AEA966AD32D14E09C09B88B3007CA0AB1A7CF99323CF82A37)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/0_2fwRSwSV-6eZSRl_wXqQ/zh-cn_image_0000002214858825.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B9C7042FEF1CB0586E0D19B745AC0F004FFD38349C97F6C63199B88EDE74C76)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的应用开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/Ta-mmnpAQRmA2evBCVOvTw/zh-cn_image_0000002279845320.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A1A6069370416ED49C1687E362DA6FFEA8E08B69545E07F82EAEF3221F39562)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  * dataentry：用于存放数据条目文件。 该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为"d_Post.json"的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/dCf5UMBYQLe5FDJK1cM0CQ/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BC432A3F333AEE045BA45409D81C8EA979A65539EC906CF6FB58B2AF2E63DD1)
  * objecttype：用于存放对象类型文件。 该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为"Post.json"的对象类型示例文件，内含对象类型"Post"的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/SJls0zKhSdGFv8P_qbJrsA/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CF2D4BC44A7D5FDB14DACB37E53753F2C777418D598A914CC62BCE19F287D20)
  * db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。 该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象"id-generator"，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/gp_hW99TTlyikj7LEpovyQ/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB2855D9DEE8F5E6D356DAF1269AFDC1DFB6983B8634DAA2D4077471A5598597)
* node_modules：工程同步时执行"npm install"生成，包含"typescript"和"@types/node"公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了"typescript"和"@types/node"公共依赖。
* package-lock.json：工程同步时执行"npm install"生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心应用管理

### 从DevEco Studio补充创建同包名应用

如创建工程时，发现尚未在HarmonyOS 开发者中心创建与工程包名相同的应用，可进行补充创建。

1. 点击界面提示内的"AppGallery Connect"，浏览器打开HarmonyOS 开发者中心页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/CgbVjEuaT1OxnmcYmx8apg/zh-cn_image_0000002214858733.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=84B18524977390455F0B516E655A246743F0972BC8C13675BBE20DC630693077)

2. 在"应用开发基础信息"页面，填写待创建的应用信息，完成后点击"下一步"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/7KT0ko_sQJm1fz_ijUvXHw/zh-cn_image_0000002312627449.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ED5D740656CC1B7F96E3F3FF450ECD7F8E0AA8AC9E4FF2125E34D1014994758)

   |参数|说明|
   |:---|:----------------------------------------|
   |应用类型|创建的HarmonyOS应用形态，默认与您本地工程类型保持一致，不可更改。|
   |应用名称|应用在华为应用市场详情页展示的名称。|
   |应用包名|从DevEco Studio中带入自动填充，且不可更改。|
   |应用分类|请选择普通应用或游戏类应用。 > 说明 > 应用分类设置后不支持修改，请谨慎选择。|

3. 进入"所属项目信息"页面，为应用选择所属的项目后点击"下一步"。
   * 如需将应用添加到已有项目，点击下拉框进行选择。
   * 如需将应用添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/hrmLwlH0S1WbvDFVWlyLRQ/zh-cn_image_0000002312628981.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E1CC6B9801F0C7143169FEBD0EAC41DA6ABCE8808B7920DCBC5012888809143)

4. 进入"云开发数据处理位置"页面，设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击"启用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/CBXoaKCXQiqPPEIq3YLTMQ/zh-cn_image_0000002312516673.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A8D23D3E15815F6F81EC819EC0E681082FCCE45A115C154CC5BD01ED14BD187)

     2. 仔细阅读提示框的文字说明后，在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。 注意
        >
        > 启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/8Fna3ZNYR9KM8bcZUwTmWA/zh-cn_image_0000002214858805.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=71B01496EE209726D383059061B043F9124A5664BAC5D8664A76125955944E6B)

   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/3RfQcd9ARmGGFN68ECKsyg/zh-cn_image_0000002312630869.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=78A98B7221A74938A0E1E6F474A346B4654B151E2D57899558D29FCD792ED378)

5. 点击"确认"，应用创建完成。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/fynjUwwXSIuUZy17WTDyZw/zh-cn_image_0000002214858821.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2F94919EB38DFBC88A780C051F8B839B1E5C7CDEA0AC06AA2D0E41D14C037C0)

6. 返回DevEco Studio，可看到界面已获取并展示了刚刚创建的应用信息。若不展示，可点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/tG78liiMSuOvBTi5Gpd8cg/zh-cn_image_0000002500745449.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=78B2EEB46854A5739B235D3A12B90F5E9FB8E1305C53723BC2485963E4C36B00)刷新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/xncYaHm4R4aFrU16KOTJGg/zh-cn_image_0000002179338492.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=049F24741830603E476BEF33B70032AA1C0FD0E0433DEFF8586B7EF4A47A75E7)

### 将游离应用添加到项目下

游离应用指未关联任何项目的应用。创建工程时，如需要关联的应用为游离应用，则您需要将该应用添加到您的项目下。
> 注意
>
> 应用与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击"Not associated yet"，或点击界面下方提示内的"AppGallery Connect"，可打开HarmonyOS 开发者中心"开发与服务"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/FCQRWq5JQ7CLE9Ri-wIMlQ/zh-cn_image_0000002214704437.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F287CBD49E761C9F8E40EFEC0CE5704C0864FD3A3F71074019A6DB942BDC55B)

2. 点击选择希望为应用关联的项目，或者点击"添加项目"新建一个项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/kfIBQLGORqi_QZz2bz4_3Q/zh-cn_image_0000002496495517.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE8F0AC5727EA1D9A6C95A298505297D8D886B1F3E0749911B39935D5F9577A0)

3. 如选择了新建一个项目，设置项目名称，点击"确认"。 如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/-slsplSQTSaEpJX33Ver5w/zh-cn_image_0000002214704389.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2378439DDD70A92CA72241B7F4E182BE7DE792C3B1F88E6F5E3FE4A08B647496)

4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击"启用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/AB3R72yTSxq4AAAgvNHKqg/zh-cn_image_0000002214704417.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B18E8379ED832FA8F59115E707A8FD9E1A8CC2BFA57A6B77D1FB37A4AB82503)

     2. 仔细阅读提示框的文字说明后，在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。 注意
        >
        > 启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/MflE5BIjTQ6EjPXdR12c9Q/zh-cn_image_0000002179338436.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=21581DB37EB6993B1F41BFD1D24A933A1C9FB78C30637934922CF269B2271E4B)

   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/Uh-S9yXeSHKnjEeNi8v_CA/zh-cn_image_0000002179338464.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E92EB3BE3F5F2D60D969D60D113F0209601216BE5704002398EC40290F0641A5)

5. 点击"确认"，应用成功关联项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/QUVFaJAKSgKkWtamDPyrSg/zh-cn_image_0000002179498200.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=71737E1B8B308A691156D3920C1417D3F43476F780F3B54A9E7B56BA39912B06)

6. 返回DevEco Studio，可看到应用已关联上了项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/vfIpLTlaRd-miMZizfdBWA/zh-cn_image_0000002214858777.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E0D05F0406B99620B1F288DD873D29F05C0B4FC9D85BBAC5CAF2F5D908D34B6)

