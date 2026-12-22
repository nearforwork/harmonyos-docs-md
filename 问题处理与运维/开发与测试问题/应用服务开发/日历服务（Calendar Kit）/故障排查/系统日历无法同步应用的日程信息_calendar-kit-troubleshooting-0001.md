# 系统日历无法同步应用的日程信息

## 问题现象

系统的日历不能同步应用设置的会议等日程信息。

## 定位过程

1. 查看module.json5文件是否声明申请读写日历日程所需的权限：ohos.permission.READ_CALENDAR和ohos.permission.WRITE_CALENDAR。
2. 查看[calendarManager.getCalendar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-calendarmanager#getcalendar)参数传递是否有效。

   ```ts
   mContext = this.context;
   calendarMgr = calendarManager.getCalendarManager(mContext);
   ```

3. 查看是否日历能力支持。参考日历[能力范围](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/calendarmanager-overview#能力范围)，确认业务类型是否为日历能力支持范围。

## 分析结论

未申请ohos.permission.READ_CALENDAR和ohos.permission.WRITE_CALENDAR权限或未实现日程管理功能。

## 修改建议

参考[日程管理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/calendarmanager-event-developer)中的[开发步骤](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/calendarmanager-event-developer#开发步骤)示例代码，实现日程管理功能。

