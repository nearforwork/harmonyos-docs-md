# 创建一个新的工程

当开发者开始开发一个应用/元服务时，首先需要根据工程创建向导，创建一个新的工程。工具会自动生成对应的代码和资源模板。
> 说明
>
> 在运行DevEco Studio工程时，建议每一个运行窗口有2GB以上的可用内存空间。

## 创建应用工程

1. 通过如下两种方式，打开工程创建向导界面。
   * 如果当前未打开任何工程，可以在鸿蒙电脑DevEco Studio的欢迎页，选择**新建工程**。
   * 如果已经打开了工程，可以在菜单栏选择**新建 > 工程**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/536vCKSdRYymJiAVpm4EsA/zh-cn_image_0000002838367097.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F900E394065EA06532BB6436807E30C640357A870937FCCE0FCAA363449E3E6 "单击放大")
2. 根据工程创建向导，在应用下所需的Ability工程模板，填写工程的基本信息。
   * **工程名**：工程的名称，可以自定义，由大小写字母、数字和下划线组成，必须由大小写字母开头，长度为1~200个字符。
   * **包名** ：标识应用的包名，用于标识应用的唯一性。 说明
     >
     > 应用包名要求：
     > * 必须为以点号（.）分隔的字符串，且至少包含三段，每段中仅允许使用英文字母、数字、下划线（_），如"com.example.myapplication "。
     > * 首段以英文字母开头，非首段以数字或英文字母开头，每一段以数字或者英文字母结尾，如"com.01example.myapplication"。
     > * 不允许多个点号（.）连续出现，如"com.example..myapplication "。
     > * 长度为7~128个字符。
   * **保存位置**：工程文件本地存储路径，由大小写字母、数字和下划线等组成，不能包含中文字符。
   * **兼容SDK**：兼容的最低API Version。
   * **模块名**： 模块的名称。
   * **设备类型：** 该工程模板支持的设备类型。设备类型说明请参考[deviceTypes标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#devicetypes标签)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/7tCHf734TGiPENbK-zFZQQ/zh-cn_image_0000002810167178.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=7739968FE083A14F21EF66F99B44FCF185D54E4ED8968DC1443415C9D08B3149 "单击放大")
3. 单击**确认**，工具会自动生成示例代码和相关资源。

## 创建元服务工程

1. 若首次打开DevEco Studio，请选择**新建工程** 。若已经打开了一个工程，请在菜单栏选择**新建** > **工程** 。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/OLvr2GTtQmKH6Uo9zNC_Ag/zh-cn_image_0000002838447109.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCAD8481CC9CD5B8F7104C237F47832FA0087ED35499F3A6AD057131743B0B05 "单击放大")
2. 在元服务下选择所需的模板。 选择**华为账号** 后点击**登录** ，登录华为开发者账号进行开发，或选择**访客模式** 后点击**确认**。

   > 说明
   >
   > 访客模式无需登录华为账号。
   >
   > 访客模式仅用于体验元服务开发功能。如需将访客模式下开发的元服务工程或历史元服务工程在真机上运行并安装，需在**AppScope > app.json5**文件中补充当前开发者账号下已在AppGallery注册且真实存在的包名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/mBu4v3zdTOaiJHrujz_1XQ/zh-cn_image_0000002838367099.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9A63C5DF3609AE7B1254BDD57B8428A4655F01566328676737E477E9B95FFBE "单击放大")
3. 若您DevEco Studio中登录的华为账号尚未进行实名制认证，请点击**实名认证** 进行认证。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/sQNl9kpOTn-vBAkuRnPXYw/zh-cn_image_0000002838367101.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0C3110C659E1D1BD739A421986F714B285AE9AAD309158B6951A42EEE44B1E7 "单击放大")
4. 选择登录华为账号下已经在AppGallery中注册的应用ID。如您未在AppGallery中注册元服务应用，或者需要使用新应用ID时，请点击**注册应用ID** 进行注册。 说明
   >
   > 仅元服务应用的应用ID在界面展示。
   >
   > 在AppGallery注册应用ID时应用分类请选择"元服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/6c__PNUHRQ22VCMSRLNy3Q/zh-cn_image_0000002838447105.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8E1235B4F1DA21FC237D12E6ACAA9CECCC08BF5BC55DD8ADB0060060EE4DFB1 "单击放大")
5. 点击**注册应用ID** ，在弹窗中填写元服务的基本信息后，点击**确认** 。
   * **项目**：项目名称。可以输入一个新项目名称，或在下拉框中选择已有项目。
   * **应用类型**：应用类型为元服务。此处不支持修改。
   * **应用名称：** 元服务在华为应用市场详情页展示的名称。关于元服务名称要求请参考[为元服务创建APP ID](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-create-atomic-service-0000002247795706)。
   * **应用分类：**应用和游戏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/FwsFWBX2Sd6-cwZYqsNZ7Q/zh-cn_image_0000002838447107.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8F35E42921697507BFE2DF5395E428D6CFDD5E5E852C1C449CD27E7A1C63D0B "单击放大")
6. 完成注册后，返回DevEco Studio界面刷新，选择所需的应用ID。填写**工程名** ，其他参数保持默认设置即可。点击**确认** ，工具会自动生成示例代码和相关资源，等待工程创建完成。 说明
   >
   > 元服务的包名自动生成，采用固定前缀和应用ID组合方式命名（com.atomicservice.应用ID），开发者无法手动修改。

