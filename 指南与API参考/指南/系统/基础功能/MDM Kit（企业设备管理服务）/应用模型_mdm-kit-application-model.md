# 应用模型

## 概述

应用模型是系统为开发者提供的应用程序所需能力的抽象提炼，它提供了应用程序必需的组件和运行机制。借助应用模型，开发者可以基于一套统一的模型进行应用开发，使应用开发更简单、高效。

## Admin组件的基础概念

[企业设备管理扩展能力](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mdm-kit-term#enterpriseadminextensionability企业设备管理扩展能力)组件，是[MDM应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mdm-kit-term#mdm应用)的必备组件。开发MDM应用时，需要定义一个[EnterpriseAdminExtensionAbility](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterpriseadminextensionability)类型的[ExtensionAbility](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-extensionability)组件用于激活MDM应用，该组件被激活后将作为独立的后台进程存在。

### 进程模型

MDM应用进程模型继承于普通应用[进程模型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/process-model-overview)，在普通应用模型基础上MDM应用会多一个独立的EnterpriseAdmin进程，MDM应用的Admin组件被激活后，EnterpriseAdmin进程会被创建，EnterpriseAdmin进程作为设备管理应用的后台进程，用于接收MDM应用的激活、解除激活等事件的回调。EnterpriseAdmin进程的生命周期不受到主进程的影响，由系统管理其生命周期。Admin组件的激活方式不同，EnterpriseAdmin进程的生命周期的[管理方式](#admin组件激活规格的差异)也不同。

**图1** MDM应用进程模型

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/wGXCMGpHQOW8lGAf-B7TKg/zh-cn_image_0000002810524332.png?HW-CC-KV=V1&HW-CC-Date=20261217T121146Z&HW-CC-Expire=31536000000&HW-CC-Sign=F33FFE05A2E5E89A1998434B3656B6D2704260EB834F6469FECDF8E21C4991D4)

### EnterpriseAdmin进程的生命周期

Admin组件被激活后有独立的进程，支持系统状态变更回调。与应用的主进程分属不同的进程，进程的启停由[EDM](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mdm-kit-term#enterprise-device-manager-edm企业设备管理)服务管理，应用处于后台时Admin进程也可以运行。

**图2** MDM应用处于前台并且已经激活时

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/dbWMGuOXQZqEKqUT37MXvQ/zh-cn_image_0000002838484265.png?HW-CC-KV=V1&HW-CC-Date=20261217T121146Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF97A608A28AB25F80AC5E8B7588E0D0A60E93D304A41C94E775F3130DEBD07B)

**图3** 存在MDM应用的前台进程和EnterpriseAdmin进程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/TprlToeBSvWR-lwDU7AOKA/zh-cn_image_0000002810364338.png?HW-CC-KV=V1&HW-CC-Date=20261217T121146Z&HW-CC-Expire=31536000000&HW-CC-Sign=35BC3787806139AA3DDEC783D82E2B3D4293DFF82D66D52666AAD9138B71BF60)

**图4** 应用主进程停止时，EnterpriseAdmin进程仍然运行

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/l_GBz8cuQkO31j-au0wLEQ/zh-cn_image_0000002838524235.png?HW-CC-KV=V1&HW-CC-Date=20261217T121146Z&HW-CC-Expire=31536000000&HW-CC-Sign=F128D1B9A7B4F495430E66CED2806A430C7025675E534A78596BEBCA96E01369)

**图5** EnterpriseAdmin进程支持系统事件回调

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/gLCrH-G6Rk-aQ01M9vOKkA/zh-cn_image_0000002810524334.png?HW-CC-KV=V1&HW-CC-Date=20261217T121146Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FC039910FD1416E557DB31AE90ED96AF6300951DE71C9FF1F12CD5EA27A1118)

* onAdminEnabled：当MDM应用的Admin组件被激活时的事件回调。
* onAdminDisabled：当MDM应用的Admin组件被解除激活时的事件回调。
* onAppStart：应用启动的事件回调，回调的参数中包含应用包名。需要通过[adminManager.subscribeManagedEventSync](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-adminmanager#adminmanagersubscribemanagedeventsync)接口注册MANAGED_EVENT_APP_START事件才能收到此回调。
* onAppStop：应用停止的事件回调，回调的参数中包含应用包名。需要通过[adminManager.subscribeManagedEventSync](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-adminmanager#adminmanagersubscribemanagedeventsync)接口注册MANAGED_EVENT_APP_STOP事件才能收到此回调。
* onBundleAdded：应用安装事件回调，回调的参数中包含应用包名和用户ID。需要通过[adminManager.subscribeManagedEventSync](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-adminmanager#adminmanagersubscribemanagedeventsync)接口注册MANAGED_EVENT_BUNDLE_ADDED事件才能收到此回调。
* onBundleRemoved：应用卸载事件回调，回调的参数中包含应用包名和用户ID。需要通过[adminManager.subscribeManagedEventSync](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-adminmanager#adminmanagersubscribemanagedeventsync)接口注册MANAGED_EVENT_BUNDLE_REMOVED事件才能收到此回调。
* 更多事件回调请参考[ManagedEvent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-adminmanager#managedevent)。

### Admin组件激活规格的差异

Admin组件有不同的激活方式，可以通过不同的接口，例如[adminManager.enableDeviceAdmin](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-adminmanager#adminmanagerenabledeviceadmin23)，[adminManager.startAdminProvision](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-adminmanager#adminmanagerstartadminprovision15)，激活后所具备的能力也有不同。详情如下表所示：

|特性|SDA|DA|BDA|
|:----------|:-------------|:-------------|:-------------------------------------------------------|
|防卸载能力|禁止用户卸载|默认情况下用户可以卸载|禁止卸载|
|MDM管控接口调用权限|支持所有public管控接口|支持所有public管控接口|支持申请ohos.permission.PERSONAL_MANAGE_RESTRICTIONS权限可调用的接口|
|角色支持数量|最多1个|最多10个|无数量限制|

> 说明
>
> 1. BDA与其他Admin角色不能同时存在。
>
> 2. SDA和DA同时存在的数量加起来最多10个。SDA具备管理其他DA应用的能力（激活/解除激活），而DA仅能对设备进行管控，无法管理其他DA应用。当MDM应用激活为SDA时，具备管控其他DA的能力，可以通过调用[adminManager.enableDeviceAdmin](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-adminmanager#adminmanagerenabledeviceadmin23)接口激活其他DA应用，或调用[adminManager.disableDeviceAdmin](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-adminmanager#adminmanagerdisabledeviceadmin23)接口解除激活其他DA应用。

## 管控接口授权原理

MDM应用的Admin组件需经企业授权方可生效。具体而言，企业需要通过调用MDM Kit接口进行Admin组件的激活。在此操作之前，该组件仅处于声明状态，不具备实际能力，Admin组件激活之后，在MDM应用的任意进程，都可以调用MDM管控接口。

### 管控接口权限校验机制

MDM管控接口使用[ACL授权](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-permission-mgmt-overview#权限机制中的基本概念)进行访问权限校验，同时会校验Admin组件的激活状态与激活类型。MDM应用调用MDM管控接口时须同时具备上述三个条件，否则调用会报错[9200001](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-enterprisedevicemanager#section9200001-应用没有激活成设备管理器)、[201](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-universal#section201-权限校验失败)或[9200002](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-enterprisedevicemanager#section9200002-设备管理器权限不够)。

**图6** EDM服务校验逻辑

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/JZeFveeRSomomYzu3ictEw/zh-cn_image_0000002838484267.png?HW-CC-KV=V1&HW-CC-Date=20261217T121146Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE306E211587EE32CEDE30323AAA510EA148292E73AA7B1BE27451FCCA6FF3AB)

