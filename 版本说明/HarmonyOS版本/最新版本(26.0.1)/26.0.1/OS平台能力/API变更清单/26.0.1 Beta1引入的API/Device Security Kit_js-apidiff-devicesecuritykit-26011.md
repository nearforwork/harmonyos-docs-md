# Device Security Kit

|操作|旧版本|新版本|d.ts文件|
|:----|:------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------|
|新增API|NA|类名：global； API声明：declare namespace sideloading 差异内容：declare namespace sideloading|api/@hms.security.sideloading.d.ts|
|新增API|NA|类名：sideloading； API声明：function isExternalBinaryLoadingEnabled(): Promise<boolean>; 差异内容：function isExternalBinaryLoadingEnabled(): Promise<boolean>;|api/@hms.security.sideloading.d.ts|
|新增API|NA|类名：sideloading； API声明：function enableExternalBinaryLoadingOnSetting(context: common.Context): Promise<ExternalBinaryLoadingStatus>; 差异内容：function enableExternalBinaryLoadingOnSetting(context: common.Context): Promise<ExternalBinaryLoadingStatus>;|api/@hms.security.sideloading.d.ts|
|新增API|NA|类名：sideloading； API声明：enum ExternalBinaryLoadingStatus 差异内容：enum ExternalBinaryLoadingStatus|api/@hms.security.sideloading.d.ts|
|新增API|NA|类名：ExternalBinaryLoadingStatus； API声明：DENY = 0 差异内容：DENY = 0|api/@hms.security.sideloading.d.ts|
|新增API|NA|类名：ExternalBinaryLoadingStatus； API声明：ALLOW = 1 差异内容：ALLOW = 1|api/@hms.security.sideloading.d.ts|
|新增API|NA|类名：NotifyEvent； API声明：CUSTOMIZED_DLP_FILE_ACCESS = 0x0F000007 差异内容：CUSTOMIZED_DLP_FILE_ACCESS = 0x0F000007|api/@hms.security.securityAudit.d.ts|
|新增API|NA|类名：NotifyEvent； API声明：DISC_BURNING_INTERCEPTED = 0x0F000008 差异内容：DISC_BURNING_INTERCEPTED = 0x0F000008|api/@hms.security.securityAudit.d.ts|
|新增kit|类名：global； API声明： 差异内容：NA|类名：global； API声明：api@hms.security.sideloading.d.ts 差异内容：DeviceSecurityKit|api/@hms.security.sideloading.d.ts|

