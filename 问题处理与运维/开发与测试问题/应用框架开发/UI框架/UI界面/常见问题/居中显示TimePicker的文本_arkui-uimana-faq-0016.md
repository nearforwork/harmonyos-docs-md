# 居中显示TimePicker的文本

**Q：在使用TimePicker组件时，小时和分钟文本的默认间距及对齐方式如下图所示。请问如何调整设置以减小两者之间的间距并使文本居中显示？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/I9o0mDOaSgGyL06OmHa41w/zh-cn_image_0000002795484095.png?HW-CC-KV=V1&HW-CC-Date=20261216T093747Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEFE98C4D6166911C57D45C47E36AF9A444393261B23B0504C14DC46C7F0A285 "点击放大")

**A**：可以考虑通过调整TimePicker组件的宽度，其中的小时和分钟会自适应调整占用宽度。用在两边加入水平分割线的方法来间接实现对文本间距的调整。具体实现方式请参考以下代码：

```ts
@Entry
@Component
struct CenterAlignPage {
  private selectedTime: Date = new Date('2022-07-22T08:00:00');

  build() {
    Row() {
      Column() {
       // 加入水平分割线
        Text("")
          .width('35%')
          .height(0.2)
          .backgroundColor(('#A0A0A4')).margin({ top: 72 });
        Text("")
          .width('35%')
          .height(0.2)
          .backgroundColor(('#A0A0A4')).margin({ top: 56 });
      };

      TimePicker({
        selected: this.selectedTime,
      })
        .useMilitaryTime(true)
        .loop(true)
        .disappearTextStyle({
          color: Color.White,
          font: {
            size: 16,
            weight: FontWeight.Lighter
          }
        })
        .textStyle({
          font: {
            size: 18, weight: FontWeight.Normal
          }
        })
        .selectedTextStyle({
          font: {
            size: 20, weight: FontWeight.Bolder
          }
        })
        .onChange((value: TimePickerResult) => {
          this.selectedTime.setHours(value.hour, value.minute);
          console.info('select current date is: ', JSON.stringify(value));
        })
     // 调整TimePicker组件的宽度
        .width('30%');
      Column() {
      // 加入水平分割线
        Text("")
          .width('35%')
          .height(0.2)
          .backgroundColor(('#A0A0A4')).margin({ top: 72 });
        Text("")
          .width('35%')
          .height(0.2)
          .backgroundColor(('#A0A0A4')).margin({ top: 56 });
      };
    }.alignItems(VerticalAlign.Top)
    .height('100%');
  }
}
```

代码运行效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/fv2oW1HeStyPeXpBTtHHRQ/zh-cn_image_0000002766085522.png?HW-CC-KV=V1&HW-CC-Date=20261216T093747Z&HW-CC-Expire=31536000000&HW-CC-Sign=A54DEE7CFED86ECA91EDF5CF69DBFA9A1FF4560F0AE20FEEB27C035B45DBF6A4 "点击放大")

