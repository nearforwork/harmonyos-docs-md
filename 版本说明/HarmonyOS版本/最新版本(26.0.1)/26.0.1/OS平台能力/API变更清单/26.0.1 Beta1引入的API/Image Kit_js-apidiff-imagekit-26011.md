# Image Kit

|操作|旧版本|新版本|d.ts文件|
|:---------------|:--------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------|:------------------------------|
|新增API|NA|类名：AuxiliaryPicture； API声明：acquirePixelmap(): PixelMap | null; 差异内容：acquirePixelmap(): PixelMap | null;|api/@ohos.multimedia.image.d.ts|
|新增API|NA|类名：AuxiliaryPictureType； API声明：OXY_MAP = 11 差异内容：OXY_MAP = 11|api/@ohos.multimedia.image.d.ts|
|新增API|NA|类名：AuxiliaryPictureType； API声明：MEL_MAP = 12 差异内容：MEL_MAP = 12|api/@ohos.multimedia.image.d.ts|
|新增API|NA|类名：ImageReceiver； API声明：setMemoryName(name: string): void; 差异内容：setMemoryName(name: string): void;|api/@ohos.multimedia.image.d.ts|
|API从不支持元服务到支持元服务|类名：ImageSource； API声明：release(callback: AsyncCallback<void>): void; 差异内容：NA|类名：ImageSource； API声明：release(callback: AsyncCallback<void>): void; 差异内容：atomicservice|api/@ohos.multimedia.image.d.ts|
|API从不支持元服务到支持元服务|类名：ImageSource； API声明：release(): Promise<void>; 差异内容：NA|类名：ImageSource； API声明：release(): Promise<void>; 差异内容：atomicservice|api/@ohos.multimedia.image.d.ts|

