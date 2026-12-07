# 创建元服务工程

1. 若首次打开**DevEco Studio** ，请选择**Create Project** 开始创建一个新工程。如果已经打开了一个工程，请在菜单栏选择**File** > **New** > **Create Project** 来创建一个新工程。选择**Atomic Service** 元服务开发，选择模板，单击**Next**进行下一步配置。

   当前元服务支持的模板类型：
   * Empty Ability：用于Phone、Tablet、Car设备的模板，展示基础的Hello World功能。
   * [CloudDev]Empty Ability：端云一体化开发通用模板。更多信息请参见[端云一体化开发](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-create-faproject)。
   * Embeddable Ability：用于开发支持被其他应用嵌入式运行的元服务的工程模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/vHKcLB-kT5itUj8gPt2XPA/zh-cn_image_0000002714364584.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA236D4DD1D9A14AB82F471E591C2B5D11942749A835890505053F9C9C5D2992)
   > 说明
   >
   > 元服务不支持native开发方式，无法选择native工程模板开发元服务。
2. 点击Sign In登录华为开发者账号进行开发，或选择访客模式体验。访客模式无需登录华为账号。 说明
   >
   > 访客模式仅用于体验元服务开发功能。如需将访客模式下开发的元服务工程或历史元服务工程在真机上运行并安装，需在**AppScope > app.json5**文件中补充当前开发者账号下已在AppGallery注册且真实存在的包名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/puBuIvuLRWm4FF5siJ2-JA/zh-cn_image_0000002744123459.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=221AB9E39A44EBBB524CB7FB392E6A51983B669D02D32F78A05CE51352D0C3E9)
3. 在弹出的网页界面中点击**允许** ，完成访问账号授权。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/idLU-UQHQt6rHYOIyYuW5w/zh-cn_image_0000002714524556.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B20A610C09A8EA9BCA68AFBDC143D82CA47978B2312455A2969EADB5E81F4A1 "单击放大")
4. 选择已登录账号下的APP ID。如您未在AppGallery中注册元服务应用，点击**Register APP ID** 注册新的APP ID。 说明
   >
   > 仅元服务应用的APP ID将在当前界面展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/R9emM77BTEeqSxjhkAId5w/zh-cn_image_0000002743963493.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=8993560FF69D4565804799F15D388BC5E0494E9685B08200621C32E8922D5255 "单击放大")
5. 点击**Register APP ID** ，在弹窗中填写元服务的基本信息后点击**OK** 。
   * **Project**：项目名称。可以输入一个新项目名称，或在下拉框中选择已有项目。
   * **App type**：应用类型为AtomicService元服务。此处不支持修改。
   * **App name** ：元服务在华为应用市场详情页展示的名称。关于元服务名称要求请参考[为元服务创建APP ID](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-create-atomic-service-0000002247795706)。
   * **App category**：应用分类。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/ZOdrYK-_Tgq_gdBlMiwETg/zh-cn_image_0000002714364588.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=29B97B4B44FD3755E562254E8A617FE8852AA8E3EAA8A3856086CAFC18EDF3AE "单击放大")
6. 完成注册后，回到DevEco Studio界面，将自动选择新生成的APP ID，点击**Next** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/iIzqMm7IRVKFbj60qcwesA/zh-cn_image_0000002743963489.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE55A87B0EF12E67BCA25BAA5D29C76C367D7BFA427F71504B59E447B9C97C6C "单击放大")
   > 注意
   >
   > 元服务的Bundle name采用固定前缀和appid组合方式（com.atomicservice.[appid]）命名，**Bundle name**为自动生成，开发者无法手动修改。不符合命名规范的包名无法在APP ID下拉列表中展示。
7. 进入配置工程界面，填写**Project name**，其他参数保持默认设置即可。从DevEco Studio 6.0.0 Beta5版本开始支持Car设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/eImPMmxyRq2m9HLCKA5t8Q/zh-cn_image_0000002744123465.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B6666458385D2B18F579D1D25E44642C7EE77BD2857312836C286C7A9D48B70)
8. 单击**Finish**，工具会自动生成示例代码和相关资源，等待工程创建完成。

   元服务工程目录结构如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/AzJHW8gdTJydLYda2HvwXA/zh-cn_image_0000002744123461.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=A061094C8831F06FE37DE2304A2F957EBFEA666D7D1E84F8A9BDD055B678FCEF)

* **AppScope > app.json5**：元服务的全局配置信息。
* **entry** ：HarmonyOS工程模块，编译构建生成一个HAP。
  * **src > main > ets**：用于存放ArkTS源码。
  * **src > main > ets > entryability**：元服务的入口。
  * **src > main > ets > pages**：元服务包含的页面。
  * **src > main > resources** ：用于存放元服务所用到的资源文件，如图形、多媒体、字符串、布局文件等。关于资源文件，详见[资源分类与访问](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/resource-categories-and-access)。
  * **src > main > module.json5** ：模块配置文件。主要包含HAP的配置信息、元服务在具体设备上的配置信息以及元服务的全局配置信息。具体的配置文件说明，详见[module.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)。
  * **build-profile.json5**：当前的模块信息 、编译信息配置项，包括buildOption、targets配置等。
  * **hvigorfile.ts**：模块级编译构建任务脚本，开发者可以自定义相关任务和代码实现。
* **oh_modules**：用于存放三方库依赖包信息。
* **build-profile.json5**：元服务级配置信息，包括签名signingConfigs、产品配置products等。
* **hvigorfile.ts**：元服务级编译构建任务脚本。

