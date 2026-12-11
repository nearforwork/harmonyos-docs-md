# 运动计划日历提醒配置

## 概述

在运动健康、日程管理等类型的应用中，用户需要在日历上快速浏览并安排每日事项：期望日期信息直观易读、能快速定位到目标月份，还期望日程既能长期保存，又能自动同步到系统日历统一提醒。本示例基于[Grid](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-grid)组件、[RdbStore](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-data-relationalstore-rdbstore)和[Calendar Kit](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/calendarmanager-overview)提供以下场景：

* 日历浏览与年月快速定位：基于Grid组件构建自定义日历月视图，公历下方同步显示农历，结合Swiper滑动切换与LazyForEach懒加载流畅浏览多个月份；点击年月标题唤起选择器，通过TextPicker快速定位到目标月份。
* 添加日程提醒并同步系统日历：点击计划项唤起半模态表单，填写标题、地点、优先级与时间段，确认后利用RdbStore将日程持久化存储，并通过Calendar Kit将日程同步写入系统日历统一提醒。

## 日历浏览与年月快速定位

### 场景描述

用户打开日历页面后，可在月视图网格上查看每日的公历与农历信息，左右滑动流畅切换上一个月或下一个月；点击年月标题唤起半模态选择器，以年、月双列选定目标时间后，日历自动平滑滚动到对应月份，帮助用户快速定位到目标日期。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/xQPY6XyQSqOzGcqBzAxGEA/zh-cn_image_0000002834445819.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C492FE3015CEA837737024B5090CE5B4D0F86A99A16C0863471B867EC5A7197 "单击放大")

### 实现原理

* 月视图由MyCalendarViewCard实现：使用[GridRow](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-grid)与GridCol以7列网格渲染每日格子CalendarItem，非当月格子高度置0隐藏，点击格子完成日期选中。
* 外层通过[Swiper](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-container-swiper)承载多个月份的月视图卡片，配合[LazyForEach](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-rendering-control-lazyforeach)按需加载，onAnimationStart与onChange回调中同步刷新年月与选中日期。
* 农历显示由LunarUtil实现：每日格子在公历下方渲染农历文本，农历初一时显示农历月名（如"正月"），非当月日期显示为空。
* 年月快速定位：点击年月标题唤起半模态选择器，[TextPicker](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-basic-components-textpicker)以双列展示可选年份与月份；确认后jumpSeq递增触发@Watch回调，由Swiper控制器平滑切换到目标月份。

### 开发步骤

1. 在MyCalendarViewCard中使用GridRow与GridCol构建7列月视图网格，非当月格子高度置0隐藏，点击格子完成日期选中。

   ```ts
   GridRow({ columns: 7 }) {
     ForEach(this.cardViewData, (item: HmCalendarItem) => {
       GridCol() {
         CalendarItem({
           gridDate: item,
           currentMonth: this.currentMonth,
           dateSelected: (dateInfo: HmCalendarItem) => {
             this.dateSelected(dateInfo);
           }
         })
       }
       .height(item.inMonth ? 'auto' : 0);
     }, (item: HmCalendarItem) => JSON.stringify(item));
   };
   ```

2. 在MyCalendarView中通过Swiper承载多个月份的月视图卡片，配合LazyForEach按需加载，滑动回调中同步刷新年月与选中日期。

   ```ts
   Swiper(this.swiperController) {
     LazyForEach(this.resDataList, (item: HmCalendarItemList) => {
       MyCalendarViewCard({
         cardViewData: item,
         currentMonth: this.currentMonth,
         dateSelected: (dateInfo: HmCalendarItem) => {
           this.dateSelected(dateInfo);
         }
       });
     }, (item: HmCalendarItemList) => JSON.stringify(item));
   }
   .indicator(false)
   .index($$this.swiperCurrentIndex)
   .onAnimationStart((_index: number, targetIndex: number) => {
     this.onSwiperChangeMonth(targetIndex);
     this.dateSelected(this.selectedDate);
   })
   .onChange((index: number) => {
     this.onSwiperChangeMonth(index);
     this.dateSelected(this.selectedDate);
   });
   ```

3. 每日格子CalendarItem在公历下方渲染农历文本，通过getLunarText调用LunarUtil将公历日期转换为农历，非当月日期显示为空。

   ```ts
   /**
    * Get the lunar day text of the cell, empty for days outside the month.
    */
   getLunarText(): string {
     if (!this.gridDate.inMonth) {
       return '';
     }
     return LunarUtil.getLunarDayText(this.context, this.gridDate.year, this.gridDate.month, this.gridDate.date);
   }
   ```

4. 点击年月标题唤起半模态选择器，在monthPickerBuilder中以TextPicker双列展示可选年份与月份。

   ```ts
   applyMonthPicker(): void {
     this.jumpTargetYear = this.getPickerFirstYear() + this.pickerYearIndex;
     this.jumpTargetMonth = this.pickerMonthIndex + 1;
     this.jumpSeq += 1;
     this.showMonthPicker = false;
   }
   ```

5. 点击完成后在MyCalendar的applyMonthPicker中记录目标年月并递增jumpSeq，关闭选择器。

   ```ts
   Row() {
     TextPicker({ range: this.getPickerYears(), selected: $$this.pickerYearIndex })
       .layoutWeight(1)
       .height(220)
       .canLoop(false);

     TextPicker({ range: this.getPickerMonths(), selected: $$this.pickerMonthIndex })
       .layoutWeight(1)
       .height(220)
       .canLoop(false);
   };
   ```

6. jumpSeq变化触发MyCalendarView中的onJumpRequest回调，由findMonthIndex定位目标月份下标，再由Swiper控制器平滑切换到目标月份。

   ```ts
   Swiper(this.swiperController) {
     LazyForEach(this.resDataList, (item: HmCalendarItemList) => {
       MyCalendarViewCard({
         cardViewData: item,
         currentMonth: this.currentMonth,
         dateSelected: (dateInfo: HmCalendarItem) => {
           this.dateSelected(dateInfo);
         }
       });
     }, (item: HmCalendarItemList) => JSON.stringify(item));
   }
   .indicator(false)
   .index($$this.swiperCurrentIndex)
   .onAnimationStart((_index: number, targetIndex: number) => {
     this.onSwiperChangeMonth(targetIndex);
     this.dateSelected(this.selectedDate);
   })
   .onChange((index: number) => {
     this.onSwiperChangeMonth(index);
     this.dateSelected(this.selectedDate);
   });
   ```

## 添加日程提醒并同步系统日历

### 场景描述

用户点击计划项后唤起半模态表单，填写日程的标题、地点、优先级与时间段；点击确认后，日程写入本地数据库长期保存并刷新当日日程列表，同时通过Calendar Kit同步写入系统日历，由系统日历统一提醒，未授予日历权限时进行提示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/xs3Y9U33RxitA5lLA4zaFw/zh-cn_image_0000002834447045.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D89B3BC717E1C96755619869B0AC015CACF9C2FCE2EB031F8E2117D2F9E5002 "单击放大")

### 实现原理

* MyCalendar使用[半模态转场](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-universal-attributes-sheet-transition)bindSheet绑定physiologicalSheet表单，表单内填写日程信息，确认后刷新当日日程列表。
* 表单确认时调用RDBStoreUtil的insertNote将新日程写入RDB数据库持久化存储，切换选中日期时按日期查询并刷新当日日程列表。
* 表单确认后由[Calendar Kit](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/calendarmanager-overview)的[calendarManager](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-calendarmanager)日程管理能力将日程同步写入系统日历。

### 实现约束

* 获取读取日历信息权限：[ohos.permission.READ_CALENDAR](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/permissions-for-all-user#ohospermissionread_calendar)。
* 获取添加、移除或更改日历活动权限：[ohos.permission.WRITE_CALENDAR](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/permissions-for-all-user#ohospermissionwrite_calendar)。

### 开发步骤

1. 在MyCalendar中通过bindSheet绑定physiologicalSheet表单，表单确认后刷新当日日程列表。

   ```ts
   .bindSheet(this.isShowSheet, physiologicalSheet({
     currentDate: this.selectedDate,
     sheetClickType: this.sheetClickType,
     cancel: () => {
       this.sheetCancel();
     },
     confirm: async () => {
       this.sheetConfirm();
       this.tmpTime = this.selectedDate.year.toString() + '/' + this.selectedDate.month.toString() + '/' +
       this.selectedDate.date.toString();
       await this.selectedChange();
     }
   }), {
     height: SheetSize.FIT_CONTENT,
     dragBar: false,
     showClose: false,
     backgroundColor: Color.Transparent,
     onDisappear: () => {
       this.sheetCancel();
     }
   });
   ```

2. 表单确认时在physiologicalSheet中调用RDBStoreUtil的insertNote将新日程写入数据库。

   ```ts
   function showNoPermissionToast(uiContext: UIContext): void {
     uiContext.getPromptAction().showToast({
       message: $r('app.string.permission')
     });
   }

   export function addEvent(userGrant: boolean, calendarMgr: calendarManager.CalendarManager | null,
     event: calendarManager.Event, uiContext: UIContext): void {
     if (!userGrant) {
       showNoPermissionToast(uiContext);
       return;
     }
     calendarMgr?.getCalendar().then((calendar: calendarManager.Calendar) => {
       calendar.addEvent(event, (err: BusinessError): void => {
         if (err) {
           // ...
           uiContext.getPromptAction().showToast({
             message: $r('app.string.add_failed')
           });
           return;
         }
         uiContext.getPromptAction().showToast({
           message: $r('app.string.success')
         });
       });
     }).catch((err: BusinessError) => {
       // ...
       uiContext.getPromptAction().showToast({
         message: $r('app.string.add_failed')
       });
     });
   }
   ```

3. 表单确认后由AboutEvent的addEvent接口调用calendarManager日程管理能力将日程写入系统日历，未授予日历权限时进行提示。

   ```ts
   selectedChange = async (): Promise<void> => {
     await RDBStoreUtil.conditionalNotesQuery(this.tmpTime).then((value) => {
       for (let index = 0; index < value.length; index++) {
         this.selectedDate.matters = value[index];
       }
     });
   };

   async aboutToAppear(): Promise<void> {
     await RDBStoreUtil.createObjectiveRDB(this.context);
     this.tmpTime = this.selectedDate.year.toString() + '/' + this.selectedDate.month.toString() + '/' +
     this.selectedDate.date.toString();
     await this.selectedChange();
   }
   ```

4. 在MyCalendar中通过RDBStoreUtil完成数据库初始化，切换选中日期时按日期查询日程并刷新当日日程列表。

   ```ts
   await RDBStoreUtil.insertNote(this.pendingMatter.title,
     this.pendingMatter.location,
     this.pendingMatter.startTime,
     this.pendingMatter.endTime,
     this.pendingMatter.date,
     this.pendingMatter.priority,
     this.pendingMatter.planContent,
     this.pendingMatter.type);
   ```

## 环境准备

* 本方案基于DevEco Studio 26.0.0 Release版本进行编译运行。
* 本方案基于API Version 26 Release版本进行开发与验证。
* 支持设备类型：直板机/平板。

## 示例代码

[运动计划日历提醒配置示例代码](https://gitcode.com/scenario_samples/CalendarScheduleEvents)。

