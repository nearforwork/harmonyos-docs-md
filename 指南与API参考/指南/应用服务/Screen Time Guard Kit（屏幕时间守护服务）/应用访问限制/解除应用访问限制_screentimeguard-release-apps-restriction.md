# 解除应用访问限制

## 场景介绍

当管控应用希望解除被管控应用的访问限制时，可以通过调用解除应用访问限制接口实现。Screen Time Guard Kit会根据传入的应用token以及限制类型，解除对应应用的访问限制。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/WxE30xQ-QZqdv0gI10Q5Hg/zh-cn_image_0000002798152944.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=7000764B82802C0127769FBDC95C8F082AB9C98728A63F88EE52DDACE0386031)

流程说明：

1. 应用调用解除应用访问限制的接口，拉起健康使用设备查询开发者是否已申请权限，以及用户是否授权。

2. 若开发者没有权限或用户没有授权，则抛出相应错误码。若开发者有权限且用户已授权，则解析参数中传入的限制类型以及token。

3. 该接口判断传入的应用列表，是否其中有应用被其他三方应用或健康使用设备设置的策略给管控，若有，则对应的应用不解除限制。

4. 对剩余的应用解除限制，返回处理结果。

## 接口说明

解除应用访问限制的关键接口如下表所示：

|接口名|描述|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------|
|[releaseAppsRestriction](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/screentimeguard-guardservice#releaseappsrestriction)(appInfo: [AppInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/screentimeguard-guardservice#appinfo), restrictionType: [RestrictionType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/screentimeguard-guardservice#restrictiontype)): Promise<void>|解除应用访问限制。限制类型为禁止清单时，对应用数组中的应用做解除限制；限制类型为许可清单时，对应用数组以外的应用做解除限制。|

传入的应用数组为空时，接口行为如下：

* 限制类型为禁止清单时，不对任何应用做解除限制。
* 限制类型为许可清单时，对系统内置许可清单应用（电话、时钟、联系人、设置、未成年人模式等）、管控发起应用本身、已授权的管控应用之外的所有应用做解除限制。

解除限制需与此前的限制匹配使用，接口行为如下：

* 解除限制的类型必须与此前的限制类型匹配，否则为参数错误；此前未调用setAppsRestriction做过限制时，也为参数错误。
* 若要对此前以禁止清单方式限制的应用全部解除限制，传入的应用数组需包含所有此前限制的应用。
* 传入的应用数组中如果包含了限制时传入的应用数组以外的应用（或包含无效token），则为参数错误。

## 开发前提

解除应用访问限制需要申请用户授权，请先参考[请求用户授权](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/screentimeguard-request-user-auth)章节完成用户授权。

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { guardService } from '@kit.ScreenTimeGuardKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```

2. 调用releaseAppsRestriction，解除应用访问限制。

   ```TypeScript
   private async releaseApps(appInfo: guardService.AppInfo): Promise<void> {
     try {
       await guardService.releaseAppsRestriction(appInfo, guardService.RestrictionType.BLOCKLIST_TYPE);
       // ...
     } catch (error) {
       let err: BusinessError = error as BusinessError;
       hilog.error(0x0000, 'GuardService',
         `releaseAppsRestriction failed, errCode is ${err.code}, errMessage is ${err.message}`);
     }
   }
   ```

