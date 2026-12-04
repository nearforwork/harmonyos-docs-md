# Wear Engine

|操作|旧版本|新版本|d.ts文件|
|:----|:-------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------|
|新增错误码|类名：MonitorClient； API声明：queryStatus(deviceRandomId: string, item: MonitorItem): Promise<MonitorData>; 差异内容：NA|类名：MonitorClient； API声明：queryStatus(deviceRandomId: string, item: MonitorItem): Promise<MonitorData>; 差异内容：801|api/@hms.health.wearEngine.d.ts|
|新增错误码|类名：MonitorClient； API声明：subscribeEvent(deviceRandomId: string, type: MonitorEvent, callback: Callback<MonitorEventData>): Promise<void>; 差异内容：NA|类名：MonitorClient； API声明：subscribeEvent(deviceRandomId: string, type: MonitorEvent, callback: Callback<MonitorEventData>): Promise<void>; 差异内容：801|api/@hms.health.wearEngine.d.ts|
|新增错误码|类名：MonitorClient； API声明：unsubscribeEvent(deviceRandomId: string, type: MonitorEvent, callback: Callback<MonitorEventData>): Promise<void>; 差异内容：NA|类名：MonitorClient； API声明：unsubscribeEvent(deviceRandomId: string, type: MonitorEvent, callback: Callback<MonitorEventData>): Promise<void>; 差异内容：801|api/@hms.health.wearEngine.d.ts|

