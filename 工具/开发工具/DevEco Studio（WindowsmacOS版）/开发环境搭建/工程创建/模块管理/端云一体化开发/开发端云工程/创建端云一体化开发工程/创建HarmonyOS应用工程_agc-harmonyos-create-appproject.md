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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/h8KVX2WASae9EsO9yDOdUQ/zh-cn_image_0000002462973802.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=6606F14D631E031272ABC1DD09B8D9386FF78A4BC7FED8AECFD13CEE9C403F79)

### 配置工程信息

1. 在工程配置界面，配置工程的基本信息。 其中，Device type和Enable CloudDev参数不可更改，其他参数请参考[创建一个新的工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-create-new-project#section181328285169)内对应的指导进行配置。

   |参数|说明|
   |:--------------|:----------------------|
   |Device type|该工程模板支持的设备类型，目前仅支持手机设备。|
   |Enable CloudDev|是否启用云开发。云开发模板默认启用且无法更改。|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/JgW3U2fZRSq4t0QLghg0rw/zh-cn_image_0000002547465643.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BFD0F60DFAF23D0A563F91941224DE9886ADAB5935FB6CF26A2F46295A796B2)


2. 点击"Next"，开始关联云开发资源。

### 关联云开发资源

为工程关联云开发所需的资源，即将您账号团队在HarmonyOS 开发者中心创建的同包名应用关联到当前工程。具体操作如下：

1. （可选）如您尚未登录DevEco Studio，点击"Sign In"，在弹出的账号登录页面，使用[已实名认证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-account)的华为开发者账号完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/XnTNQLXVRhO4A_kUjckmdg/zh-cn_image_0000002214858793.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CF60B7582AD5031C1EA2EA87A7894C84A88ADA3D48E8DB88DFE5E8B33436E24)

   登录成功后，界面将展示账号昵称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/_ZNGowFoSfG961r4bk62Yw/zh-cn_image_0000002179338404.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=04843591CE53B155E5933EE1FFFB99876E72BC1B2387F61C191167986CF4C809)
2. 点击"Team"下拉框，选择开发团队。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/mFeQY9NBTp-eBHFvotOlfw/zh-cn_image_0000002500639597.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=67B8EF1893397EABCB0DDA75FA76A6E49D14CAAB30FCD89F560F3A26650AECDD)

3. 关联应用。 选中团队后，系统根据工程Bundle name在该团队中自动查询HarmonyOS 开发者中心的同包名应用。

   * 如查询到应用，选中该应用，点击"Finish"即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/ojCUGjHXQ6K9n4VSdHxfkQ/zh-cn_image_0000002214704349.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F8A1F45691EFE502B0B93ECDDD7B5FBEC072BB05B998B25D24064FE8BF4C8A8)

   * 如查询到的应用尚未关联任何项目（即为游离应用），则无法选中。请先[将游离应用添加到项目下](#section152521927193013)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/_rDJDukBS9W3IYAMauLKxQ/zh-cn_image_0000002179498144.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F6FA134E2024F754AE0E490D9843FB2E7777960A3468A9C8C7850CA6E6E8D73)
   * 如果查询到的应用所属项目尚未启用数据处理位置，请点击界面提示内的"AppGallery Connect"[设置数据处理位置](https://developer.huawei.com/consumer/cn/doc/app/agc-help-datalocation-0000001160439813)。设置完成后返回DevEco Studio界面，点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/UJDYEiIkT3iPoFe53n9G-g/zh-cn_image_0000002495893905.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=A64AB043C3D43BAC6473729E7B923A911D107E9396B7E90B7243036864778059)刷新当前APP ID列表，即可看到设置的数据处理位置。 注意
     > * 由于云开发目前仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外），请确保项目启用的数据处理位置包含"中国"。
     > * 无论项目启用的默认数据处理位置为哪个站点，后续开发的云服务资源都将部署在"中国"站点。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/J-3vx3gaRQibZpkOtLECMg/zh-cn_image_0000002495893753.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=A281DC11698DED2A1C36BEC82C1B682C6F0096C77279304002D793ED340792EB)
   * 如查询到应用但出现如下提示，表明查询到的应用类型为元服务，与当前工程类型不一致。请修改以确保当前工程与HarmonyOS 开发者中心同包名应用均为HarmonyOS应用类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/I4Wxs-FMTEymHxeFD8iL7w/zh-cn_image_0000002462815550.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=7140F957773B248D8C47966539D62ABCA8C67F8F7A673E0303E70E030CC726FD)


   * 如在当前团队中未查询到同包名应用，请先确认填写的包名是否有误。
     * 如包名有误，点击界面提示中的"go back"返回工程信息配置界面进行修改。
     * 如包名无误，则表明当前团队尚未在HarmonyOS 开发者中心创建与当前工程包名相同的应用。您可点击界面提示中的"AppGallery Connect"，[前往HarmonyOS 开发者中心进行补充创建](#section397317130308)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/3mGnTPjcSAKrqFMyvEFULw/zh-cn_image_0000002214858765.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=536387484411FC60EF2CCAEBA3A40A0A090D8D771FA3E54F74CF3AF0C8A4483D)

     完成以上操作后，DevEco Studio即可获取到同包名应用信息。选中应用后，点击"Finish"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/9k1xwuLfSdmnrVEOV25I5g/zh-cn_image_0000002214858801.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=5730B1B00583A94A9F379113CF6BEA2199D0FB93663CA9B587223D91825174B6)
4. 如您所属的团队尚未签署云开发相关协议，点击协议链接仔细阅读协议内容后，勾选同意协议，点击"Finish"。 说明
   >
   > 只有账号持有者和法务角色才有权限签署协议。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/dm47QZh0TzOSGP6u8y1sVA/zh-cn_image_0000002179498108.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=65E39385A16F4C68DB5AB3F71F4434A899CFECCEF36788BD6AB6371C176BE642)
5. 进入主开发界面，DevEco Studio执行工程同步操作，端侧工程会自动执行"ohpm install"，云侧工程会自动执行"npm install"，以分别下载端侧和云侧依赖。 说明
   >
   > 若云侧执行"npm install"失败，请排查是否尚未[配置NPM代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section197296441787)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/_5fRDQOrRMSB09bqS8qADw/zh-cn_image_0000002179498148.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=871AD42F79655FD71910787EEEF4C43409CC3170D38910C86A7BBC1022931C96)
6. 在主开发界面，可查看刚刚新建的工程。关于工程的详细目录结构介绍，请参见[端云一体化开发工程目录结构](#section20250910164411)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/k2kq_pJ5QgKBymYiN7Kc4Q/zh-cn_image_0000002214704397.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FB4C908C363FD06BB4BC94E2E8F4CF3F3E328CAA57697C966ABA722CE3A7CEF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/vr1Rgq6dQFKWCoqmns2u2A/zh-cn_image_0000002214858825.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2A921A222869E3B14396FDC515D6987F88F51E049A632884054501EB80048AA)

### 云开发工程（CloudProgram）

在云开发工程中，您可为您的应用开发云端代码，包括云函数和云数据库服务代码。使用通用云开发模板创建的云开发工程目录结构如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/Wo7T3LTGRkGQpjial7sOnw/zh-cn_image_0000002279845320.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA7FAA568590E8B6EBCDD2269B05076E4BB47E198704B6C1DCB677F50D60A3E8)

* clouddb：云数据库目录，包含数据条目目录（dataentry）、对象类型目录（objecttype）以及云数据库配置文件 （db-config.json）。
  * dataentry：用于存放数据条目文件。 该目录下一般会根据您选择的云开发模板预置数据条目示例文件。在通用云开发模板工程中，该目录下会预置名为"d_Post.json"的数据条目示例文件，内含两条示例数据。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/re342MqsRdyxzkcxIZRuCw/zh-cn_image_0000002314788585.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D956FF71063CAE0BB782DCBE1D7E6E866CA6A56BF50BF2D1DF351B375B504A8)
  * objecttype：用于存放对象类型文件。 该目录下一般会根据您选择的云开发模板预置对象类型示例文件。在通用云开发模板工程中，该目录下会预置名为"Post.json"的对象类型示例文件，内含对象类型"Post"的权限、索引、字段名称和字段值等。您可按需使用、修改或删除。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/kaXaQwtAQtuStKHRS3ssng/zh-cn_image_0000002179498164.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E72F04798554DF47BA57A48D0FA0C522CDF01B338BF40F6C59AD539D80C9E86)
  * db-config.json：配置文件，主要包含云数据库工程的配置信息，如默认存储区名称、默认数据处理位置。
* cloudfunctions：云函数目录，包含各个云函数/云对象子目录。每个子目录下包含了云函数/云对象的配置文件、入口文件、依赖文件等。 该目录下一般会根据您选择的云开发模板预置示例函数。通用云开发模板工程下预置了一个用于生成UUID的示例云对象"id-generator"，您可按需使用、修改或删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/V8r0qTPSQK6-KUm8oQRn_Q/zh-cn_image_0000002179498100.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=00E7DE50BB191567608E8A0AE4E85E4167E38AF739DD67F22813FE19A1A71B40)
* node_modules：工程同步时执行"npm install"生成，包含"typescript"和"@types/node"公共依赖。
* cloud-config.json：云开发工程配置文件，包含应用名称与ID、项目名称与ID、启用的数据处理位置、支持的设备类型等。
* package.json：定义了"typescript"和"@types/node"公共依赖。
* package-lock.json：工程同步时执行"npm install"生成，记录当前状态下实际安装的各个npm package的具体来源和版本号。

## （可选）HarmonyOS 开发者中心应用管理

### 从DevEco Studio补充创建同包名应用

如创建工程时，发现尚未在HarmonyOS 开发者中心创建与工程包名相同的应用，可进行补充创建。

1. 点击界面提示内的"AppGallery Connect"，浏览器打开HarmonyOS 开发者中心页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/nclZZ2yDSAmp_fThgYH8eA/zh-cn_image_0000002214858733.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=139C2375071E9E551B0930C0018DAA68EB3971E6E443A11D2FC859809E9A2424)

2. 在"应用开发基础信息"页面，填写待创建的应用信息，完成后点击"下一步"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/ek5Ub7F6QzuvPyz1rPKx6g/zh-cn_image_0000002312627449.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=65C36B27C80CD3009A9B69DF813A4517326B8A9AFDD9C5A5932B62441FE7380D)

   |参数|说明|
   |:---|:----------------------------------------|
   |应用类型|创建的HarmonyOS应用形态，默认与您本地工程类型保持一致，不可更改。|
   |应用名称|应用在华为应用市场详情页展示的名称。|
   |应用包名|从DevEco Studio中带入自动填充，且不可更改。|
   |应用分类|请选择普通应用或游戏类应用。 > 说明 > 应用分类设置后不支持修改，请谨慎选择。|

3. 进入"所属项目信息"页面，为应用选择所属的项目后点击"下一步"。
   * 如需将应用添加到已有项目，点击下拉框进行选择。
   * 如需将应用添加到新项目，直接在框中填写新项目名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/laX4IFeJRk-qgRlLP-Yg2A/zh-cn_image_0000002312628981.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD574BD8CC30BFB62F8E34EC2A84DE79830322F1F0EFD41DE000D984F5DCB89D)

4. 进入"云开发数据处理位置"页面，设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击"启用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/XNZgAtbmTPSEXUm2ZLQhbQ/zh-cn_image_0000002312516673.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB7FAF060E960E37E835645B14A5D4B0948204EFE51F1B9123AA46A259B90A6F)

     2. 仔细阅读提示框的文字说明后，在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。 注意
        >
        > 启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/mApw03XfS6apM_rgIBBJZQ/zh-cn_image_0000002214858805.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=0119BDA85F599699FA663BA02244C9B48D88D665CB02EB3BB9E2CBD259801E33)

   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/iNXmk71NQ0qDMnt7xxF7pw/zh-cn_image_0000002312630869.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=1262A01386D38D15B04EF000D8A73264823442ABFBEC6DF643AA1664F277D787)

5. 点击"确认"，应用创建完成。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/m0ydFh3GQteQi22vGbkkxw/zh-cn_image_0000002214858821.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B49E053A2845D5E363689030ED43824FF51641D872B104DBFBCF18E239CF186)

6. 返回DevEco Studio，可看到界面已获取并展示了刚刚创建的应用信息。若不展示，可点击Bundle name后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/_zKkZbljQ9qQfGnfBViQ4g/zh-cn_image_0000002500745449.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F02BA449262E3851033A133126C76A612923A7F5D9B311B924860535CE1F1FA)刷新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/N0iwKYOwSQGA1E_DN8Sg-w/zh-cn_image_0000002179338492.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=7868DB165D2B0F773617370843777EDC0A61D2AE61652E78BBC0446340A12698)

### 将游离应用添加到项目下

游离应用指未关联任何项目的应用。创建工程时，如需要关联的应用为游离应用，则您需要将该应用添加到您的项目下。
> 注意
>
> 应用与项目的关联关系一旦创建则无法再修改，请谨慎操作。

1. 点击"Not associated yet"，或点击界面下方提示内的"AppGallery Connect"，可打开HarmonyOS 开发者中心"开发与服务"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/M1tvDIHYTdW84FRagYl9cw/zh-cn_image_0000002214704437.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3F3C4A71032C9FE5E5F8B08AED676BEC0F76D2BE17AF2B4880BCD1D5F78751D)

2. 点击选择希望为应用关联的项目，或者点击"添加项目"新建一个项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/s4lIG0pqRlm8ELseVENdog/zh-cn_image_0000002496495517.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=048E138BCF9A6FAFB1E5836F7582FDDB6835682027D712190B1596B5A46E48A2)

3. 如选择了新建一个项目，设置项目名称，点击"确认"。 如选择了已有项目，则忽略此步骤。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/3BTCKkv5RgC8Nf5eEP53-w/zh-cn_image_0000002214704389.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=3653D1020D6A2DFF70900454049A417739CA903E8BA1B0F89F09A9C978405BED)

4. 设置或管理项目的数据处理位置。
   * 如项目尚未设置数据处理位置：
     1. 点击"启用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/P2y5XzdGQpilWXpLTUDBcQ/zh-cn_image_0000002214704417.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=91A8636B3A787B9D93648549BC72D83629532CA7DDF04123B224DFEC7304C5B0)

     2. 仔细阅读提示框的文字说明后，在"启用"栏为您的项目勾选一个或多个数据处理位置，并在"设为默认"栏将其中一个设置为默认数据处理位置。 注意
        >
        > 启用的数据处理位置必须包含中国站点。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/crtE81dnQxuxKZrXKgrTxw/zh-cn_image_0000002179338436.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE2D97B42A101E7E207529FDBBB47F8E4B21DDE99836A935FE8FE7C37CF6AAA2)

   * 如项目已设置过数据处理位置，可点击"管理"启用新的数据处理位置、取消已启用的数据处理位置，或修改默认数据处理位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/-nPpfUeWRzSW7NmJjtFLGw/zh-cn_image_0000002179338464.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFCF813F0EFF3FB64BBDCF5F52AE8863DA26C7536F2D34D681FA2AC10B89D563)

5. 点击"确认"，应用成功关联项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/CD_N8c3TQQ2Uwa4u8XMgFQ/zh-cn_image_0000002179498200.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE09426CD2B16861D07879642798893DC993D5046B4A31B80D276F6776ED231C)

6. 返回DevEco Studio，可看到应用已关联上了项目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/J_0_P00BSY6H2H8CwURAqA/zh-cn_image_0000002214858777.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=0302EF6ED0B8E10D667F5D9517E219759283C3C07FA30A53BABAE7294296FD49)

