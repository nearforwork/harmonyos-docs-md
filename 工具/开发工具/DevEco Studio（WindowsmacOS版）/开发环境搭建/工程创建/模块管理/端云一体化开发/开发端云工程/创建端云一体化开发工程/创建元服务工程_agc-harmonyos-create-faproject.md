# 创建元服务工程

## 新建工程

### 前提条件

* 您已完成[开发准备工作](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-prerequisite)。
* 您已使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-account)、且注册地为中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）的华为开发者账号登录DevEco Studio。
* 请确保您的华为开发者账号无欠款，账户欠费将导致云存储服务开通失败。

### 选择模板

1. 选择以下任一种方式，打开工程创建向导界面。
   * 如果当前未打开任何工程，可以在DevEco Studio的欢迎页点击"Create Project"开始创建一个新工程。
   * 如果已经打开了工程，可以在菜单栏选择"File > New > Create Project"来创建一个新工程。
2. 点击"Atomic Service"页签，选择合适的云开发模板，然后点击"Next"。 说明
   >
   > 当前仅支持通用云开发模板（[CloudDev]Empty Ability）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/PbLx1zJWRhaepeQ_skpTLw/zh-cn_image_0000002495751689.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8386C1F7F02360CE2C34685C07214D88F55D7908CE87D794E468E928D0850FC)

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的元服务关联到待创建工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击"Sign In"，在弹出的账号登录页面，使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-account)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/SVw738xLRqyS1l0bLvguiA/zh-cn_image_0000002214858877.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAC25B2FF3B61E63B7E451627BE74D4C1A493F2E2471E5EB69D26130D286B5CE)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/_4zg6uf-ReajMKKh3b2DlA/zh-cn_image_0000002179498232.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=E49F7D626836F5DACC29FFFF7D72E81770278BAB203439BF1D0EF397C5C49770)
2. 选择已登录账号下的APP ID，以关联HarmonyOS 开发者中心的元服务。
   * 从APP ID下拉列表中选中所需的APP ID后，界面会展示该元服务在HarmonyOS 开发者中心的名称、所属项目、包名与数据处理位置。确认无误后，点击"Next"。 说明
     >
     > 元服务包名为自动生成，格式为固定前缀与appid的组合（com.atomicservice.[appid]）。不符合命名规范的包名无法在APP ID下拉列表中展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/2a391uNzSjKinQsm3bfhVg/zh-cn_image_0000002496005713.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=57F01CA8966692002F88E2B878D6A5E79D753E3BCE33DFE7C2510F9E7C6E1C85)


   * 当出现以下场景时，您可点击"Register App ID"，[前往HarmonyOS 开发者中心补充创建元服务](#section397317130308)。创建成功后返回DevEco Studio界面，即可看到新建的元服务信息。
     * APP ID框为空，即当前账号尚未在HarmonyOS 开发者中心创建任何元服务。
     * 您需为待创建工程关联一个新的元服务。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/tbF73cc8StWOSqwaU00kGA/zh-cn_image_0000002214858837.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=A25469770E0031A71C07A27D7D2B061DB4050B0EB0516680A001FFD357097F0F)
   * 如查询到的元服务尚未关联任何项目，则无法选中。请先[将游离元服务添加到项目下](#section152521927193013)，再返回DevEco Studio界面操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/rk5Jp4UPRhWm2t3ab1LXnQ/zh-cn_image_0000002462648052.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=80E2E230B32D6B554687CA4D56C5CF288ADC43B9839950A99E34364E47BAC6A8)


   * 如果查询到的元服务所属项目尚未启用数据处理位置，请点击界面提示内的"AppGallery Connect"[设置数据处理位置](https://developer.huawei.com/consumer/cn/doc/app/agc-help-datalocation-0000001160439813)。设置完成后返回DevEco Studio界面，点击"Refresh"刷新当前APP ID列表，即可看到设置的数据处理位置。 注意
     > * 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含"中国"。
     > * 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在"中国"站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/QjU58jqdSpWu75Q4-9XHQw/zh-cn_image_0000002462747966.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4220C370B0BEE3EBEE94E2CA345A8F0A920B8191E2A0C9BB748C0CCD3DADEE2)

### 配置工程信息

1. 进入工程配置界面，配置工程的基本信息。 其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建元服务工程](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-service-create-project)内对应的指导进行配置。

   |参数|说明|
   |:--------------|:----------------------|
   |Device type|该工程模板支持的设备类型，目前仅支持手机设备。|
   |Enable CloudDev|是否启用云开发。云开发模板默认启用且无法更改。|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/179ZiWbCSVKC1QKuPiMlfw/zh-cn_image_0000002547471367.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=257DEB3374E288A827131C9B33E34BC9E1DE367CC4EEE442B6BAEF1660940791)


2. 点击"Finish"，进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行"ohpm install"，云侧工程会自动执行"npm install"，以分别下载端侧和云侧依赖。 说明
   >
   > 若云侧执行"npm install"失败，请排查是否尚未[配置NPM代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/H-f-glQFRYaD-HhheJYf-Q/zh-cn_image_0000002214858865.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=F17F203227A4DD262BAAD1542F3B9899C072D64BCAC0350046572345F5171082)
3. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/ZCVW3-ypSjiSJRftaKc0kA/zh-cn_image_0000002214704493.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5EE5489A8DBE679F032AE30A3EB960840194C09474B105C5C437F722D1C2053)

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

"Application/cloud_objects"模块用于存放云对象的调用接口类，"src/main/ets/pages"目录下包含了云存储、云数据库和云函数页面，其他目录文件介绍请参见[工程目录结构](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-project-structure)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/UipWCJsgSmOqd8hLGxp_Dw/zh-cn_image_0000002179498204.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=48F8A0D186C63AB0A7BFE25CAF8904A4CFD01781CDAAA739DBF80C613D033D7A)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的元服务开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/dIvEyNxwSJGdohT9uFpM8Q/zh-cn_image_0000002279948894.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2D1A3E644A77767480429BA153D51E005DAEB1BA6760ACFF7F510E20B949F57)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  * dataentry：用于存放数据条目文件。 该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为"d_Post.json"的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/0HF7TtSlR16_UyHegPWBXg/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=F774AEAEDC41CD8FAB440F146495B0CADF0E509683DDF16DE5E01D7E16080163)
  * objecttype：用于存放对象类型文件。 该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为"Post.json"的对象类型示例文件，内含对象类型"Post"的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/JZVOHrfsSOaWqxsfuRmLww/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDAFEC9B33747A754FD8F7DA095E9D81785662D44DE5B33D8F45454F3F509C86)
  * db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。 该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象"id-generator"，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/opSTI9wMT_y651l8bRfDXw/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=5892991109B01EAEE470410C199E9F267B630C3AEC2821F20925BCC117B3C470)
* node_modules：工程同步时执行"npm install"生成，包含"typescript"和"@types/node"公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了"typescript"和"@types/node"公共依赖。
* package-lock.json：工程同步时执行"npm install"生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心元服务管理

### 从DevEco Studio补充创建元服务

如创建元服务工程时，发现尚未在HarmonyOS 开发者中心创建对应的元服务，可直接从DevEco Studio进行补充创建。

1. 点击"Register App ID"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/kkM0_bMBSA6h00xdfXNNrg/zh-cn_image_0000002214704425.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC67FE10B4E1AC4DEBD84E6A15C153A51EA37C6029A93CED02A081ED93C65ECA)

2. 在弹窗中填写待创建的元服务信息后，点击"OK"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/7gmRKh26RPKmc-dzW18AQA/zh-cn_image_0000002496008473.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB8E99C9DFD5B3133DF0B13CB8CF9D33228A1ED20E4C7CB897A23349B9B554E0)

   |参数|说明|
   |:-----------|:----------------------------------------------------|
   |Project|为当前元服务选择所属的项目。可以输入一个新项目名称，或在下拉框中选择已有项目。|
   |App type|应用形态。默认为"AtomicService"，不支持修改。|
   |App name|元服务在华为应用市场详情页展示的名称。|
   |App category|应用分类。元服务暂不支持游戏类别，请选择"App"。 > 说明 > 应用分类设置后不支持修改，请谨慎选择。|

3. 返回DevEco Studio界面，可查看到刚刚创建的元服务的名称及APP ID、所属项目及项目ID、包名、数据处理位置。 说明
   >
   > 若元服务关联的是一个新建项目或者尚未启用数据处理位置的已有项目，则还会提示尚未启用数据处理位置，参考[上文](#li58931263712)处理即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/NRhZiVyJTAK5ov4bjlxIXg/zh-cn_image_0000002463542130.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=F503F2568A8097DE5EC2CEDF97A19F324425EDA226EE74846C5F00A1996D5FE6)

### 将游离元服务添加到项目下

游离元服务指未关联任何项目的元服务。创建工程时，如需要关联的元服务为游离状态，则您需要将该元服务添加到您的项目下。
> 注意
>
> 元服务与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击"Not associated yet"，或点击界面下方提示内的"AppGallery Connect"，可打开HarmonyOS 开发者中心"开发与服务"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/cZ6bk0UkRGOuCMIQW-dXdA/zh-cn_image_0000002495887153.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA6A680AAF1E8DF26EA87D806DF5BA294F09B18EC5002ECD9D9962E3EF5A67C4)

2. 点击选择希望为元服务关联的项目，或者点击"添加项目"新建一个项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/e1u2EtV-QkiXGhWQTB7peQ/zh-cn_image_0000002463616410.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCDFEA49829E7BAE92E20753A5019F4E88C459E2561BE4848C7C692239FB6AAD)

3. 如选择了新建一个项目，设置项目名称，点击"确认"。 如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/RI1M2H08Qh6GpZeT4qXfQg/zh-cn_image_0000002179498244.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F4660BE0C619CB9FB3482CE784ABC486A883881C354D4163DA774732CDA256E)

4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击"启用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/T_gA_0vJTI-ok3cgyrZuUQ/zh-cn_image_0000002179338536.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=E177843DF50F5A6F057F76311CE2416D7A795C014418F076576421BDADA5162E)

     2. 仔细阅读提示框的文字说明后，在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。 注意
        >
        > 启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/1j1vuBpsTzqa6Lb8B0u5rQ/zh-cn_image_0000002179498220.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=B72CF2EABEDD749A72E2C002B03E614822F79E204EDF421AA9021B56BD60F0B7)

   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/NOY9TS9FTvatQvhSngkxkQ/zh-cn_image_0000002179338548.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=D94AB4F916A817532FA7C8409B776483928536A7E88739D63F082AFCFE611825)

5. 点击"确认"，元服务成功关联项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/FY4BUxHySuK8APF-lhEvsw/zh-cn_image_0000002214858853.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=A503AB27A03BA2645404875E991846E222C3971598FBC84FB37926C2EC741F74)

6. 返回DevEco Studio，点击"Refresh"刷新，可看到元服务已关联上了项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/31WqLnU-SR654NTem1UNQA/zh-cn_image_0000002509136865.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=807C9E4B461206435B8CC512D94805CD73DD42FF34C354AF9A9284C5E332292A)

