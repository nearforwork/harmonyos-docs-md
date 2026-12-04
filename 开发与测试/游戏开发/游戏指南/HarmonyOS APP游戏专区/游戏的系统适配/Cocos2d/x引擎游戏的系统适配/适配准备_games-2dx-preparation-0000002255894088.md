# 适配准备

## 工具准备

### Cocos2d-x环境准备

1. **下载引擎及示例代码** 。

   打开GitHub网站的[cocos2d-x代码仓](https://github.com/cocos2d/cocos2d-x/)，复制代码仓SSH链接，并通过git clone命令复制代码仓文件到新建的项目目录下。
2. **下载依赖项代码** 。
   1. 前往cocos2d-x/external，打开config.json文件，查看依赖项信息。
   2. 在cocos2d-x项目中搜索依赖项仓库，并选择对应版本。
   3. 复制代码仓SSH链接，并通过git clone命令复制依赖项代码到cocos2d-x/external文件夹下。
3. **下载工程模板** 。
   1. 前往cocos2d-x/tests，点击proj.oh，跳转到HarmonyOS模板工程代码仓主页。
   2. 在代码仓主页选择版本信息，复制模板工程代码仓SSH链接，并通过git clone命令复制代码仓文件到在本地项目的对应目录下。
   3. 依次补充cpp-tests、lua-tests、js-tests模板工程文件。
   4. 修改js-tests/project目录下的cmakelist文件。

上述步骤完成后，Cocos2d-x环境准备就绪。

cpp-tests目录下的Classes为对应的C++示例工程源码，对应HarmonyOS工程入口为cpp-tests下的proj.oh目录。

### 安装DevEco Studio

1. 请前往[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-studio)，登录华为账号后下载最新版本的DevEco Studio（Release）工具，并根据下载中心页面工具完整性指导进行完整性校验。
2. 诊断开发环境。 您可以在欢迎页面单击Diagnose进行诊断。如果您已经打开了工程开发界面，也可以在菜单栏单击"Help > Diagnostic Tools > Diagnose Development Environment"进行诊断。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/oyJ5ms_1ThWuwsJKjN03qw/zh-cn_image_0000002635185112.png?HW-CC-KV=V1&HW-CC-Date=20261112T012630Z&HW-CC-Expire=31536000000&HW-CC-Sign=77EFEFB3C0096AB620E221FBA49F1CD7B7148E1F79197A7CA375F5EDC759C5F3)

## 知识准备

### 学习ArkTS语言

ArkTS是游戏开发的官方高级语言，其中ArkUI（方舟UI框架）更为游戏UI开发提供了完整的基础设施，包括简洁的UI语法、丰富的UI功能。ArkTS语言更多介绍请参见[学习ArkTS语言](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/learning-arkts)。

### 了解Stage模型

了解Stage模型可以帮助开发者更好地理解应用程序的架构和设计，有助于开发者对不同阶段的应用程序包形态有更加清晰的认知，提升HarmonyOS 5.0及以上系统的开发效率和性能。Stage模型更多介绍请参见[Stage模型开发指导](https://developer.huawei.com/consumer/cn/doc/application-models)。

## HarmonyOS 开发者中心准备

### 注册开发者账号

若您还没有实名认证的华为开发者账号，请注册开发者账号并完成实名认证，详细操作请参见[注册认证](https://developer.huawei.com/consumer/cn/doc/app/hdc-registration-0000002723008096)。

### 创建项目及在项目上添加游戏

前往HarmonyOS 开发者中心创建游戏类应用，具体操作请参见[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)。其中：

* "应用类型"：选择"HarmonyOS应用"。
* "应用分类"：选择"游戏"。

> 说明
>
> 正式上架的游戏包名建议不要包含test、dev等信息。

### 获取游戏包名

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，点击"应用管理"，左上角筛选游戏。
2. 左侧导航栏选择"基础信息"后，在右侧点击"基本信息"，查看应用包名。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/mLs9fPcJQXeEgZiQfK4Hbw/zh-cn_image_0000002754433762.png?HW-CC-KV=V1&HW-CC-Date=20261112T012630Z&HW-CC-Expire=31536000000&HW-CC-Sign=81FDB0EA0CEA0B695C5D80215DE2C709539894C0808F7A2A3E3247CC1313BE36)

