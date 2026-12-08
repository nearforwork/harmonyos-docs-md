# 企业场景下的数据备份与还原

从API版本26.0.1开始，新增企业批量部署还原能力。

该能力提供查询待备份用户数据大小、用户数据备份、用户数据还原、查询可备份应用列表、查询待备份应用沙箱数据大小、备份应用沙箱数据、还原应用沙箱数据以及取消备份还原操作的功能，支持企业普通应用和企业MDM应用完成应用沙箱数据和用户数据的备份与还原。

## 场景介绍

支持企业场景的应用沙箱数据和用户数据的备份或还原。

## 接口说明

详细接口说明可参考[接口文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation)。

|接口名|描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------|
|[getUserBackupDataSize](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#getuserbackupdatasize)(): Promise<number>|获取待备份用户的数据量大小。使用Promise异步回调。|
|[backupUserData](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#backupuserdata)(dest: string, progressCallback: [BackupRestoreProgressCallback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#backuprestoreprogresscallback)): Promise<void>|备份用户数据，使用Promise异步回调。|
|[restoreUserData](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#restoreuserdata)(src: string, progressCallback: BackupRestoreProgressCallback, options?: [RestoreUserDataOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#restoreuserdataoptions)): Promise<void>|还原用户数据，使用Promise异步回调。|
|[getAllowedBackupAndRestoreBundleList](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#getallowedbackupandrestorebundlelist)(): Promise<[BundleInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#bundleinfo)[]>|获取可备份或还原的应用信息列表，使用Promise异步回调。|
|[getBundlesBackupDataSize](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#getbundlesbackupdatasize)(bundleList: string[]): Promise<number>|获取待备份的应用沙箱数据量大小，使用Promise异步回调。|
|[backupBundles](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#backupbundles)(bundleList: string[], dest: string, progressCallback: BackupRestoreProgressCallback): Promise<void>|备份应用沙箱数据，使用Promise异步回调。|
|[restoreBundles](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#restorebundles)(bundleList: string[], src: string, progressCallback: BackupRestoreProgressCallback): Promise<void>|还原应用沙箱数据，使用Promise异步回调。|
|[cancelBackupRestore](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#cancelbackuprestore)(): Promise<void>|取消备份或还原操作，使用Promise异步回调。|

## 申请权限

在申请权限前，请保证符合[权限使用的基本原则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-permission-mgmt-overview#权限使用的基本原则)。并且在工程模块对应的[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中requestPermissions标签下声明所需的权限。申请权限ohos.permission.ENTERPRISE_MANAGE_BACKUP，该能力受限开放，仅支持企业普通应用和企业MDM应用接入。

示例：

```json
{
  "requestPermissions": [
    {
      "name": "ohos.permission.ENTERPRISE_MANAGE_BACKUP"
    }
  ]
}
```

## 开发步骤

1. 导入模块。

   ```typescript
   import { enterpriseDeployRestore } from '@kit.EnterpriseFoundationKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   import { common } from '@kit.AbilityKit';
   import { fileIo } from '@kit.CoreFileKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```

2. 在待备份设备，调用接口[backupUserData()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#backupuserdata)，备份用户数据。

   用户数据备份内容不包含"图片"目录中的"图库"，如果需要备份"图库"里的数据，需要通过备份应用沙箱数据接口实现。

   ```TypeScript
   const TAG: string = 'EnterpriseDeployRestore';
   const DOMAIN: number = 0x0000;

   // ...
         enterpriseDeployRestore.backupUserData(dirPath,
           (progressInfo: enterpriseDeployRestore.BackupRestoreProgressInfo) => {
             hilog.info(DOMAIN, TAG, `Progress: ${progressInfo.progress}.`);
             // ...
           }).then(() => {
           hilog.info(DOMAIN, TAG, 'Succeeded in backing up user data.');
           // ...
         }).catch((error: BusinessError) => {
           hilog.error(DOMAIN, TAG, `Failed to back up user data, errCode: ${error.code}, errMessage: ${error.message}`);
           // ...
         });
   ```

3. 在待备份设备，调用接口[getAllowedBackupAndRestoreBundleList()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#getallowedbackupandrestorebundlelist)，获取可备份或还原的应用信息列表。

   ```TypeScript
   const TAG = 'EnterpriseDeployRestore';
   const DOMAIN = 0x0000;

   // ...
         enterpriseDeployRestore.getAllowedBackupAndRestoreBundleList()
           .then((info: enterpriseDeployRestore.BundleInfo[]) => {
             if (info.length !== 0) {
               let result = JSON.stringify(info, undefined, 4);
               hilog.info(DOMAIN, TAG, `Succeeded in getting allowed backup and restore bundle list: ${result}.`);
               // ...
             }
           }).catch((error: BusinessError) => {
             hilog.error(DOMAIN, TAG, `Failed to get allowed backup and restore bundle list, errCode: ${error.code},
               errMessage: ${error.message}`);
             // ...
           });
   ```

4. 在待备份设备，调用接口[getBundlesBackupDataSize()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#getbundlesbackupdatasize)，获取待备份的应用沙箱数据量大小。

   ```TypeScript
   const TAG: string = 'EnterpriseDeployRestore';
   const DOMAIN: number = 0x0000;

   // ...
         enterpriseDeployRestore.getBundlesBackupDataSize(bundleArray).then((result: number) => {
           hilog.info(DOMAIN, TAG, `Succeeded in getting bundles backup data size: ${result}.`);
           // ...
         }).catch((error: BusinessError) => {
           hilog.error(DOMAIN, TAG, `Failed to get bundles backup data size, errCode: ${error.code},
             errMessage: ${error.message}`);
           // ...
         });
   ```

5. 在待备份设备，调用接口[backupBundles()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#backupbundles)，备份指定应用的沙箱数据。指定应用沙箱数据的备份路径清单:

   ```Typescript
   "data/storage/el1/database/",
   "data/storage/el1/base/files/",
   "data/storage/el1/base/preferences/",
   "data/storage/el1/base/haps/*/files/",
   "data/storage/el1/base/haps/*/preferences/",
   "data/storage/el2/database/",
   "data/storage/el2/base/files/",
   "data/storage/el2/base/preferences/",
   "data/storage/el2/base/haps/*/files/",
   "data/storage/el2/base/haps/*/preferences/",
   "data/storage/el2/distributedfiles/",
   "data/storage/el5/database/",
   "data/storage/el5/base/files/",
   "data/storage/el5/base/preferences/",
   "data/storage/el5/base/haps/*/files/",
   "data/storage/el5/base/haps/*/preferences/"
   ```

   ```TypeScript
   const TAG: string = 'EnterpriseDeployRestore';
   const DOMAIN: number = 0x0000;

   // ...
         enterpriseDeployRestore.backupBundles(bundleNames, dirPath,
           (progressInfo: enterpriseDeployRestore.BackupRestoreProgressInfo) => {
             hilog.info(DOMAIN, TAG, `Progress: ${progressInfo.progress}.`);
             // ...
           }).then(() => {
           hilog.info(DOMAIN, TAG, 'Succeeded in backing up bundles.');
           // ...
         }).catch((error: BusinessError) => {
           hilog.error(DOMAIN, TAG, `Failed to back up bundles, errCode: ${error.code}, errMessage: ${error.message}`);
           // ...
         });
   ```

6. 在待还原设备，调用接口[restoreUserData()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#restoreuserdata)，将备份的用户数据还原到该设备。

   用户数据还原内容不包含"图片"目录中的"图库"，如果需要还原"图库"里的数据，需要通过还原应用沙箱数据接口实现。

   ```TypeScript
   const TAG = 'EnterpriseDeployRestore';
   const DOMAIN = 0x0000;

   // ...
       let targetDir = context.filesDir;
       const inFile = targetDir + '/' + dirName;
       let options: enterpriseDeployRestore.RestoreUserDataOptions = {
         excludeDirIdentifiers: []
       }
       // ...
         enterpriseDeployRestore.restoreUserData(inFile,
           (progressInfo: enterpriseDeployRestore.BackupRestoreProgressInfo) => {
             hilog.info(DOMAIN, TAG, `Progress: ${progressInfo.progress}.`);
             // ...
           }, options).then(() => {
           hilog.info(DOMAIN, TAG, 'Succeeded in restoring user data.');
           // ...
         }).catch((error: BusinessError) => {
           hilog.error(DOMAIN, TAG, `Failed to restore user data, errCode: ${error.code}, errMessage: ${error.message}`);
           // ...
         });
   ```

7. 在待还原设备，调用接口[restoreBundles()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#restorebundles)，将备份的应用沙箱数据还原到该设备。

   ```TypeScript
   const TAG = 'EnterpriseDeployRestore';
   const DOMAIN = 0x0000;

   // ...
       let targetDir = context.filesDir;
       let dirPath = targetDir + '/' + dirName;
       // ...
         enterpriseDeployRestore.restoreBundles(bundleNames, dirPath,
           (progressInfo: enterpriseDeployRestore.BackupRestoreProgressInfo) => {
             hilog.info(DOMAIN, TAG, `Progress: ${progressInfo.progress}.`);
             // ...
           }).then(() => {
           hilog.info(DOMAIN, TAG, 'Succeeded in restoring bundles.');
           // ...
         }).catch((error: BusinessError) => {
           hilog.error(DOMAIN, TAG, `Failed to restore bundles, errCode: ${error.code}, errMessage: ${error.message}`);
           // ...
         });
   ```

8. 在备份或还原操作过程中，调用接口[cancelBackupRestore()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#cancelbackuprestore)，可以取消当前的备份或还原操作。

   ```TypeScript
   const TAG: string = 'EnterpriseDeployRestore';
   const DOMAIN: number = 0x0000;

   // ...
         enterpriseDeployRestore.cancelBackupRestore().then(() => {
           hilog.info(DOMAIN, TAG, 'Succeeded in canceling backup or restore.');
           // ...
         }).catch((error: BusinessError) => {
           hilog.error(DOMAIN, TAG, `Failed to cancel backup or restore, errCode: ${error.code},
             errMessage: ${error.message}`);
           // ...
         });
   ```

9. 在待备份设备，调用接口[getUserBackupDataSize()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprise-foundation#getuserbackupdatasize)，获取待备份的用户数据量大小。

   ```TypeScript
   const TAG: string = 'EnterpriseDeployRestore';
   const DOMAIN: number = 0x0000;

   // ...
         enterpriseDeployRestore.getUserBackupDataSize().then((result: number) => {
           hilog.info(DOMAIN, TAG, `Succeeded in getting user backup data size: ${result}.`);
           // ...
         }).catch((error: BusinessError) => {
           hilog.error(DOMAIN, TAG, `Failed to get user backup data size, errCode: ${error.code},
             errMessage: ${error.message}`);
           // ...
         });
   ```

