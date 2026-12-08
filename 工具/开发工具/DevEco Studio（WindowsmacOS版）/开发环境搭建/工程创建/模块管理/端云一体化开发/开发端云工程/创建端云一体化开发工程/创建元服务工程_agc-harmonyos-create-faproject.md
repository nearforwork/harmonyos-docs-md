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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/jMYi1g8FSgij0ghUPQy9mQ/zh-cn_image_0000002495751689.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=7821C80B1FDA4C331275FD9941A5A5DBC4D3BEE70F16452EADB780060591C0C1)

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的元服务关联到待创建工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击"Sign In"，在弹出的账号登录页面，使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-account)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/5WCF5N50SVi_l9pBk9U8Og/zh-cn_image_0000002214858877.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BE89F855738CCC97158585242ED5D9582FFE61016994987ABD0D2B90D67BC8D)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/GUCH0fCgS0SP5H-qQkxkig/zh-cn_image_0000002179498232.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=951BDD95EAAC355A7D767933E05BEF5C2253963FA0EF739E10A22489F20DE419)
2. 选择已登录账号下的APP ID，以关联HarmonyOS 开发者中心的元服务。
   * 从APP ID下拉列表中选中所需的APP ID后，界面会展示该元服务在HarmonyOS 开发者中心的名称、所属项目、包名与数据处理位置。确认无误后，点击"Next"。 说明
     >
     > 元服务包名为自动生成，格式为固定前缀与appid的组合（com.atomicservice.[appid]）。不符合命名规范的包名无法在APP ID下拉列表中展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/kt2wjnG5T1SACD0NpbhJKA/zh-cn_image_0000002496005713.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=2419C628FECE493B310C857AF1FBE4CA110D9E6E9BA54BC13664F36AF6B832A6)


   * 当出现以下场景时，您可点击"Register App ID"，[前往HarmonyOS 开发者中心补充创建元服务](#section397317130308)。创建成功后返回DevEco Studio界面，即可看到新建的元服务信息。
     * APP ID框为空，即当前账号尚未在HarmonyOS 开发者中心创建任何元服务。
     * 您需为待创建工程关联一个新的元服务。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/4tUalNs9QMKz_eoZhCIT_A/zh-cn_image_0000002214858837.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=6708C3B925CAF3009DF359A087884464762B08BBADAC1F5707F7D31A12D00F32)
   * 如查询到的元服务尚未关联任何项目，则无法选中。请先[将游离元服务添加到项目下](#section152521927193013)，再返回DevEco Studio界面操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/N5LPJmFBQoG14My3f5KEUQ/zh-cn_image_0000002462648052.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=D50D7387455312A2D642BC1E40963692056EF2C3961DB5198ED63C60B5C97678)


   * 如果查询到的元服务所属项目尚未启用数据处理位置，请点击界面提示内的"AppGallery Connect"[设置数据处理位置](https://developer.huawei.com/consumer/cn/doc/app/agc-help-datalocation-0000001160439813)。设置完成后返回DevEco Studio界面，点击"Refresh"刷新当前APP ID列表，即可看到设置的数据处理位置。 注意
     > * 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含"中国"。
     > * 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在"中国"站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/lw6rwjZxQBqGf3RZ6FOiVg/zh-cn_image_0000002462747966.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8DD56BE40438CF6EB3462B2CFABFED55A310A1185D311F381E516D5D097E896)

### 配置工程信息

1. 进入工程配置界面，配置工程的基本信息。 其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建元服务工程](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-service-create-project)内对应的指导进行配置。

   |参数|说明|
   |:--------------|:----------------------|
   |Device type|该工程模板支持的设备类型，目前仅支持手机设备。|
   |Enable CloudDev|是否启用云开发。云开发模板默认启用且无法更改。|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/N5Ub0Ee_QiiRdFD5mDYbww/zh-cn_image_0000002547471367.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=05E245B634F331C07C0471831522A4896C9CC84516E5A988CAEA5FC1EF30A261)


2. 点击"Finish"，进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行"ohpm install"，云侧工程会自动执行"npm install"，以分别下载端侧和云侧依赖。 说明
   >
   > 若云侧执行"npm install"失败，请排查是否尚未[配置NPM代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/r1ONFMjDRmOHoULi6sOxLw/zh-cn_image_0000002214858865.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=25930CAD6B7A17D693B6428A8CBE1201F1E5F4D4F98118AEB9BA45D0B8B85A5E)
3. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/PORJMQpUSMCMqHVD5vK_5A/zh-cn_image_0000002214704493.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E49FD1FE8DF03624026FFD48F60443208CF77072E7B50AD500E71265052C1E9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/gGjAFw7kQ-iMOlrkGigyAQ/zh-cn_image_0000002179498204.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=B439FFDAB0D5FC18C17E20185A66D90326E8B0D46394B9768BBB5A0C8E1181C6)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的元服务开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/1uaVDGImRcKRnrx4zDyoMw/zh-cn_image_0000002279948894.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCBBFC01F622C0E970B5C4B1AEB7FBC6106063093EF6CBCC8777CE1AC8F177AA)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  * dataentry：用于存放数据条目文件。 该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为"d_Post.json"的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/jVoudDWqT5y_Dxqa-TRpDw/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D4E3F03EEACDFE0792D997EF93E88DE4303D3A30C83790C95D0525C8F002814)
  * objecttype：用于存放对象类型文件。 该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为"Post.json"的对象类型示例文件，内含对象类型"Post"的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/_1v7JWuzQoiKHAxiy-_KFA/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=F98E9F8204E47189437D411395676C64F530A80EF08D950DDEBB49CB031A8A8A)
  * db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。 该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象"id-generator"，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/0cuDY29aQL6IIHKWolKhJQ/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC1E56365A1F640FCB75F63CF3F6CDCAA0C8273F7E1DBE2903C0733076B215FF)
* node_modules：工程同步时执行"npm install"生成，包含"typescript"和"@types/node"公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了"typescript"和"@types/node"公共依赖。
* package-lock.json：工程同步时执行"npm install"生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心元服务管理

### 从DevEco Studio补充创建元服务

如创建元服务工程时，发现尚未在HarmonyOS 开发者中心创建对应的元服务，可直接从DevEco Studio进行补充创建。

1. 点击"Register App ID"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/9g85QcjLTL2qKx8jya9MvA/zh-cn_image_0000002214704425.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F1AD806CEADB07CA80BB72CB3E0F0C3C60942859BE2CA0C3860924581E8784A)

2. 在弹窗中填写待创建的元服务信息后，点击"OK"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/poAjBzQPTrO9b1sM69_9Tw/zh-cn_image_0000002496008473.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E197970507F31A71BB4662BFE6AC684D4BDD6AB5012D91FF6D5217E0A4E8A33)

   |参数|说明|
   |:-----------|:----------------------------------------------------|
   |Project|为当前元服务选择所属的项目。可以输入一个新项目名称，或在下拉框中选择已有项目。|
   |App type|应用形态。默认为"AtomicService"，不支持修改。|
   |App name|元服务在华为应用市场详情页展示的名称。|
   |App category|应用分类。元服务暂不支持游戏类别，请选择"App"。 > 说明 > 应用分类设置后不支持修改，请谨慎选择。|

3. 返回DevEco Studio界面，可查看到刚刚创建的元服务的名称及APP ID、所属项目及项目ID、包名、数据处理位置。 说明
   >
   > 若元服务关联的是一个新建项目或者尚未启用数据处理位置的已有项目，则还会提示尚未启用数据处理位置，参考[上文](#li58931263712)处理即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/GrI8VnrVSAqwCLI2E2M1Mw/zh-cn_image_0000002463542130.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EFC068AB146C23F6B0595761AFC0DA33627776A868A6F2E7484E4B4F9406BDA)

### 将游离元服务添加到项目下

游离元服务指未关联任何项目的元服务。创建工程时，如需要关联的元服务为游离状态，则您需要将该元服务添加到您的项目下。
> 注意
>
> 元服务与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击"Not associated yet"，或点击界面下方提示内的"AppGallery Connect"，可打开HarmonyOS 开发者中心"开发与服务"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/Prn3fnG8TT-6GIuQbAlDdg/zh-cn_image_0000002495887153.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=3239CA2055882E6698CFC22F909A87AD5998105B9F3A4BCEE02B5BFF7C3FF471)

2. 点击选择希望为元服务关联的项目，或者点击"添加项目"新建一个项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/RS5tbA0DT4SZtiqkd57GUA/zh-cn_image_0000002463616410.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A248BB0A364BB3807BF9AFEC56814D8FA6AEC12BC9446EE7E198D0085B074C7)

3. 如选择了新建一个项目，设置项目名称，点击"确认"。 如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/whKhjmh1RCy325Hi9RJLKA/zh-cn_image_0000002179498244.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=43AB9945FD5E9B20C25CA678AAA886ABC40382DE82A07720BA9D1A662B6080FB)

4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击"启用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/OIJ2uB2WRdGmz9PXfwctYw/zh-cn_image_0000002179338536.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4CBDE69539574663D9FEE01F3351F67EAD0DA046835EC533428EE43D3FDD29C)

     2. 仔细阅读提示框的文字说明后，在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。 注意
        >
        > 启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/K4SiFePaQEW-qJ7eUKZ_8w/zh-cn_image_0000002179498220.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CA84EEBD58126676825C032634C2EC2C1348E1257B110B0DE530A636B0AA5F7)

   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/KLYQHdZyQdaj5hwavvPYFA/zh-cn_image_0000002179338548.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE2DDCB07A16F20D57E5B7C86E7AECA721A2ACC8587816D7C62B986DD679970E)

5. 点击"确认"，元服务成功关联项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/NIMe4FMCS1qglWTYi4lMqw/zh-cn_image_0000002214858853.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F094848BDDD59468DEA5D00C3168CF387D8513A7234E3A2800DB5AFD4ECC97D)

6. 返回DevEco Studio，点击"Refresh"刷新，可看到元服务已关联上了项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/PD-0TrJ2T2u6skIcrv5-yQ/zh-cn_image_0000002509136865.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1015F4166371DAE5F41D9455553DF23379670B9260CCCB2A6E48F0AC7645422)

