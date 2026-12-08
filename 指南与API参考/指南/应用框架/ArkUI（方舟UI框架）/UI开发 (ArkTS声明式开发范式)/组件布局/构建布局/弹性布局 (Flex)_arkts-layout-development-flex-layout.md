# 弹性布局 (Flex)

## 概述

弹性布局（[Flex](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex)）提供更加有效的方式对容器中的子元素进行排列、对齐和分配剩余空间。常用于页面头部导航栏的均匀分布、页面框架的搭建、多行数据的排列等。

容器默认存在主轴与交叉轴，子元素默认沿主轴排列，子元素在主轴方向的尺寸称为主轴尺寸，在交叉轴方向的尺寸称为交叉轴尺寸。

**图1** 主轴为水平方向的Flex容器示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/9qo5xB0bQGqjco7l0w0sug/zh-cn_image_0000002801306544.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CF83BC889CAC76AF387D3FAB1658829A6AA9139551DB447B0283EA5DF64BA1B)

## 基本概念

* 主轴：Flex组件布局方向的轴线，子元素默认沿着主轴排列。主轴开始的位置称为主轴起始点，结束位置称为主轴结束点。

* 交叉轴：垂直于主轴方向的轴线。交叉轴开始的位置称为交叉轴起始点，结束位置称为交叉轴结束点。

## 布局方向

在弹性布局中，容器的子元素可以按照任意方向排列。通过设置[FlexOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex#flexoptions对象说明)的参数direction，可以决定主轴的方向，从而控制子元素的排列方向。

**图2** 弹性布局方向图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/IwYt_fF4Q-GK30bZwOywvA/zh-cn_image_0000002801146602.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7D7B3FC996A9D928B6F83DD2DEA3266F55343C16B0F473CB13526114C62C99C)

* FlexDirection.Row（默认值）：主轴为水平方向，子元素从起始端沿着水平方向开始排布。

  ```TypeScript
  Flex({ direction: FlexDirection.Row }) {
    Text('1').width('33%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(50).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .height(70)
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/0p3TM1HrTjOoM_UHxzVIKQ/zh-cn_image_0000002829706459.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC5FF73DCA12DFC3835BFFAFF1B2DA4F781090BDAD83A0E1A63A5C21115BF5AA)
* FlexDirection.RowReverse：主轴为水平方向，子元素从终点端沿着FlexDirection.Row相反的方向开始排布。

  ```TypeScript
  Flex({ direction: FlexDirection.RowReverse }) {
    Text('1').width('33%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(50).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .height(70)
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/CqS0oZPQTz6YX_beN4xaZQ/zh-cn_image_0000002829746403.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=993F2493851FBA0D8A242AC8DA0C9079D17ADB7C6853E3A09C973CB1A20D63AB)
* FlexDirection.Column：主轴为垂直方向，子元素从起始端沿着垂直方向开始排布。

  ```TypeScript
  Flex({ direction: FlexDirection.Column }) {
    Text('1').width('100%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('100%').height(50).backgroundColor('#D2B48C')
    Text('3').width('100%').height(50).backgroundColor('#F5DEB3')
  }
  .height(70)
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/guFArWbRTi6QgXtDvcEiFA/zh-cn_image_0000002801306546.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E4C85BB0CAA7ED0DF034D3DDB29757E94BD40264B715EBB2D42375BD41380DF)
* FlexDirection.ColumnReverse：主轴为垂直方向，子元素从终点端沿着FlexDirection.Column相反的方向开始排布。

  ```TypeScript
  Flex({ direction: FlexDirection.ColumnReverse }) {
    Text('1').width('100%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('100%').height(50).backgroundColor('#D2B48C')
    Text('3').width('100%').height(50).backgroundColor('#F5DEB3')
  }
  .height(70)
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/HFJt8zpjQyWLiBgiK9WQZw/zh-cn_image_0000002801146604.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=B617954060B005DD33FE05D8BB4DEC2B1749848F7117909EDD0133E0B66EF13C)

## 布局换行

弹性布局分为单行布局和多行布局。默认情况下，Flex容器中的子元素都排在一条线（又称"轴线"）上。wrap属性控制当子元素主轴尺寸之和大于容器主轴尺寸时，Flex是单行布局还是多行布局。在多行布局时，通过交叉轴方向，确认新行排列方向。

* FlexWrap.NoWrap（默认值）：不换行。如果子元素的宽度总和大于父元素的宽度，则子元素会被压缩宽度。

  ```TypeScript
  Flex({ wrap: FlexWrap.NoWrap }) {
    Text('1').width('50%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('50%').height(50).backgroundColor('#D2B48C')
    Text('3').width('50%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/e2MUvmlnT52snmGA15lg_Q/zh-cn_image_0000002829706461.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=4390A32A1D62A84535769DEF3C00A1DF028EBE0B9DF9879409DD566386363EA4)
* FlexWrap.Wrap：换行，每一行子元素按照主轴方向排列。

  ```TypeScript
  Flex({ wrap: FlexWrap.Wrap }) {
    Text('1').width('50%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('50%').height(50).backgroundColor('#D2B48C')
    Text('3').width('50%').height(50).backgroundColor('#D2B48C')
  }
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/hrv9FYWqRnynZJkbstrdUQ/zh-cn_image_0000002829746405.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D04488C8AB2D3828FC3E7800ED9A71C0EBFA4E541D8DA9CF79536D95FD2861C)
* FlexWrap.WrapReverse：换行，每一行子元素按照主轴反方向排列。

  ```TypeScript
  Flex({ wrap: FlexWrap.WrapReverse }) {
    Text('1').width('50%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('50%').height(50).backgroundColor('#D2B48C')
    Text('3').width('50%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/tXTAUmhqTca6ioiS5KlGVA/zh-cn_image_0000002801306548.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=88DACC720194A32A72C1E557EA2C24BC564947E60D6C72A92CFA5E6D169687BC)

## 主轴对齐方式

通过[justifyContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex#flexoptions对象说明)参数设置子元素在主轴方向的对齐方式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/b1t_olLHSl2yYU3Bi3NOvQ/zh-cn_image_0000002801146606.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3D91BBA445F6FA41F9D3283EACDF305297E741E21388AF9B371DDA73BC2B098)

* FlexAlign.Start（默认值）：子元素在主轴方向起始端对齐， 第一个子元素与父元素边沿对齐，其他元素与前一个元素对齐。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.Start }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/8LK6CQb3SumS4KtOa83DhQ/zh-cn_image_0000002829706463.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=A58C04C5C557017AA7FB702F6F99F4A24C08C2F54B677573DCB46BCFF7C5FF88)
* FlexAlign.Center：子元素在主轴方向居中对齐。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.Center }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/ph3hVZXAT_GeKAGpmif76A/zh-cn_image_0000002829746407.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=963918DCF27460EAA126A7AD24D10F6F46AA5E0A66DB1A49CC793CAC79F795CB)
* FlexAlign.End：子元素在主轴方向终点端对齐，最后一个子元素与父元素边沿对齐，其他元素与后一个元素对齐。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.End }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/rVX1IOTCQq2ERJMK7yDCtw/zh-cn_image_0000002801306550.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D4B8642D58AD6F8028703895776B7436EFA49E10D2388898871A9AC362FAE9E)
* FlexAlign.SpaceBetween：Flex主轴方向均匀分配弹性元素，相邻子元素之间距离相同。第一个子元素和最后一个子元素与父元素边沿对齐。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.SpaceBetween }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/1PVPvK3FTiarO63-vyBePw/zh-cn_image_0000002801146608.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFBC7581FFEA586A0641D6015AB1D279DD2A4EC6C0BC331627005923584B92D9)
* FlexAlign.SpaceAround：Flex主轴方向均匀分配弹性元素，相邻子元素之间距离相同。第一个子元素到主轴起始端的距离和最后一个子元素到主轴终点端的距离是相邻元素之间距离的一半。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.SpaceAround }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/-W6nt78yQqOvXlCU6yHZIg/zh-cn_image_0000002829706465.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1DBC39F05F0A21745BC63B550AD01C3A7B07DBBC2FC62ED47F2F797C0BE0C79)
* FlexAlign.SpaceEvenly：Flex主轴方向元素等间距布局，相邻子元素之间的间距、第一个子元素与主轴起始端的间距、最后一个子元素到主轴终点端的间距均相等。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.SpaceEvenly }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/dBqNDETeTf-DoBQM8IsMLA/zh-cn_image_0000002829746409.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B62406840EE7CB6F6B4895B41D528EE4F2197682FCF8A0092AD3144525E8983)

## 交叉轴对齐方式

容器和子元素都可以设置交叉轴对齐方式，且子元素设置的对齐方式优先级较高。

### 容器组件设置交叉轴对齐

可以通过设置[FlexOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex#flexoptions对象说明)的参数alignItems，设置子元素在交叉轴的对齐方式。

* ItemAlign.Auto：使用Flex容器中默认配置。

  ```TypeScript
  Flex({ alignItems: ItemAlign.Auto }) {
    Text('1').width('33%').height(30).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(40).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/eyKWeb1ORMu4rqwlTsjtGQ/zh-cn_image_0000002801306552.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=F742DE9600D2EB505A112BE70D32EA961D2A99C49AEF114FE430D5B44EF5D590)
* ItemAlign.Start：交叉轴方向首部对齐。

  ```TypeScript
  Flex({ alignItems: ItemAlign.Start }) {
    Text('1').width('33%').height(30).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(40).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/gwD10nonQLSEf-hlVxkAJw/zh-cn_image_0000002801146610.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=729EEB74AA2A487BB76BFCC4D6407B723EA26FA3929A6189C1F5E19D7FCFA725)
* ItemAlign.Center：交叉轴方向居中对齐。

  ```TypeScript
  Flex({ alignItems: ItemAlign.Center }) {
    Text('1').width('33%').height(30).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(40).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/3R9QykZQRoWHpO9BiyJZSw/zh-cn_image_0000002829706467.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2603EAAA21FA5E62E0A93613D51E5126EA1A44CAE69E0AD04C265A6F1146972)
* ItemAlign.End：交叉轴方向底部对齐。

  ```TypeScript
  Flex({ alignItems: ItemAlign.End }) {
    Text('1').width('33%').height(30).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(40).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/5sBiyPv6Q1Ch_zVRFRaFwA/zh-cn_image_0000002829746411.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5495C0F20EBA18E8C2B46BBACCD82024C4A6282A21687FBB5416C1D9F28651D)
* ItemAlign.Stretch：交叉轴方向拉伸填充，在未设置尺寸时，拉伸到容器尺寸。元素在Flex容器中，沿交叉轴方向拉伸填充。容器为Flex且设置[FlexWrap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#flexwrap)为FlexWrap.Wrap或FlexWrap.WrapReverse时，元素拉伸到与当前行或列交叉轴长度最长的元素尺寸。其余情况下，无论元素尺寸是否设置，均拉伸到容器尺寸。

  ```TypeScript
  Flex({ alignItems: ItemAlign.Stretch }) {
    Text('1').width('33%').backgroundColor('#F5DEB3')
    Text('2').width('33%').backgroundColor('#D2B48C')
    Text('3').width('33%').backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/RE6o0PoUT2erX5r6c5AFig/zh-cn_image_0000002801306554.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=290810C975786809C766C61195E711AAF1713594E4A5F8276754F8818BCA1C89)
* ItemAlign.Baseline：交叉轴方向文本基线对齐。

  ```TypeScript
  Flex({ alignItems: ItemAlign.Baseline }) {
    Text('1').width('33%').height(30).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(40).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/Xw-G2R5GTGOvfXCquClDiA/zh-cn_image_0000002801146612.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8DB4498124F46DD364EEB393B381751F30AD5A25A794A2C8BD53C143A7D7CD1)

### 子元素设置交叉轴对齐

子元素的[alignSelf](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-flex-layout#alignself)属性也可以设置子元素在父容器交叉轴的对齐方式，且会覆盖Flex布局容器中alignItems配置。如下例所示：

```TypeScript
Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Center }) { // 容器组件设置子元素居中
  Text('alignSelf Start').width('25%').height(80)
    .alignSelf(ItemAlign.Start)
    .backgroundColor('#F5DEB3')
  Text('alignSelf Baseline')
    .alignSelf(ItemAlign.Baseline)
    .width('25%')
    .height(80)
    .backgroundColor('#D2B48C')
  Text('alignSelf Baseline').width('25%').height(100)
    .backgroundColor('#F5DEB3')
    .alignSelf(ItemAlign.Baseline)
  Text('no alignSelf').width('25%').height(100)
    .backgroundColor('#D2B48C')
  Text('no alignSelf').width('25%').height(100)
    .backgroundColor('#F5DEB3')

}.width('90%').height(220).backgroundColor('#AFEEEE')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/RbzhFll2Qe-EdaYteX-fTA/zh-cn_image_0000002829706469.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=F90DE5A192D2A5E719E182CD1861EFA21FEF35E646A32952E92C12F7FE6E090A)

上例中，Flex容器中alignItems设置交叉轴子元素的对齐方式为居中，子元素自身设置了alignSelf属性的情况，覆盖父组件的alignItems值，表现为alignSelf的定义。

### 内容对齐

可以通过[alignContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex#flexoptions对象说明)参数设置子元素各行在交叉轴剩余空间内的对齐方式，只在多行的Flex布局中生效，可选值有：

* FlexAlign.Start：子元素各行与交叉轴起点对齐。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.Start }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/bIICf-oiSIq2-B85amuFeg/zh-cn_image_0000002829746413.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=1610DF012B6D1E7B6EA668581FD9035A8334DFCDAD745499493F02F79B710C63)
* FlexAlign.Center：子元素各行在交叉轴方向居中对齐。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.Center }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/e1rw5wnTQKSFoKvz3Qmv6g/zh-cn_image_0000002801306556.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED9E24AC9947E35F533AC38629D0EEFB6D2AD904F024A1E361D1EFE0EED8F533)
* FlexAlign.End：子元素各行与交叉轴终点对齐。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.End }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/ckQ_rLDoTuOxwFKpLJMloQ/zh-cn_image_0000002801146614.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9B85AD7F7DFD85A941BE399D247108406CBB27A9B7934E197270EF3E1F9992A)
* FlexAlign.SpaceBetween：子元素各行与交叉轴两端对齐，各行间垂直间距平均分布。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.SpaceBetween }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/pKFFuRoLRUWMPNma5qcEbQ/zh-cn_image_0000002829706471.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=63FB6859BEFFA3D6239AD2AE2F634F93A419B584B7D11B1A6A6BA1E60B2E3008)
* FlexAlign.SpaceAround：子元素各行间距相等，是元素首尾行与交叉轴两端距离的两倍。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.SpaceAround }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/_Odm9qfkSEeelvBvOZEyIg/zh-cn_image_0000002829746415.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6D8FF1510420E8C21D50AF7C60E639E425DBD1AC8AF324F70C881706201720A)
* FlexAlign.SpaceEvenly：子元素各行间距，子元素首尾行与交叉轴两端距离都相等。

  ```TypeScript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.SpaceEvenly }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/RnEv_wINQ4-H2uXHfzIc4Q/zh-cn_image_0000002801306558.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=A56DB059339736D33047A758EEB0ACC38D0A873CCDA0C28E9B76FC8948CE9359)

## 自适应拉伸

在弹性布局父组件尺寸过小时，通过子元素的以下属性设置其在父容器的占比，达到自适应布局。

* [flexBasis](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-flex-layout#flexbasis)：设置子元素在父容器主轴方向上的基准尺寸。如果设置了该属性，则子项占用的空间为该属性所设置的值；如果没设置该属性，那子项的空间为width/height的值。

  ```TypeScript
  Flex() {
    Text('flexBasis("auto")')
      .flexBasis('auto')// 未设置width以及flexBasis值为auto，内容自身宽度
      .height(100)
      .backgroundColor('#F5DEB3')
    Text('flexBasis("auto")'+' width("40%")')
      .width('40%')
      .flexBasis('auto')// 设置width以及flexBasis值auto，使用width的值
      .height(100)
      .backgroundColor('#D2B48C')

    Text('flexBasis(100)') // 未设置width以及flexBasis值为100，宽度为100vp
      .flexBasis(100)
      .height(100)
      .backgroundColor('#F5DEB3')

    Text('flexBasis(100)')
      .flexBasis(100)
      .width(200)// flexBasis值为100，覆盖width的设置值，宽度为100vp
      .height(100)
      .backgroundColor('#D2B48C')
  }.width('90%').height(120).padding(10).backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/WAddbcRoSbmG7wiWAVExhA/zh-cn_image_0000002801146616.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE500F8B029A8D2CF63789489FDBCD2EFC0BD96AE95EE5C7FE90456BB3C57CA1)
* [flexGrow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-flex-layout#flexgrow)：设置父容器的剩余空间分配给此属性所在组件的比例，用于分配父组件的剩余空间。

  ```TypeScript
  Flex() {
    Text('flexGrow(1)')
      .flexGrow(1)
      .width(100)
      .height(100)
      .backgroundColor('#F5DEB3')
    Text('flexGrow(4)')
      .flexGrow(4)
      .width(100)
      .height(100)
      .backgroundColor('#D2B48C')

    Text('no flexGrow')
      .width(100)
      .height(100)
      .backgroundColor('#F5DEB3')
  }.width(360).height(120).padding(10).backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/zO9So2mjR7Ku5jpwS4OU6w/zh-cn_image_0000002829706473.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA33636A547FF5DCA97AE90A633071AAB806FFB9A85A47113D458963586938FD)

  父容器宽度360vp，三个子元素原始宽度均为100vp，左右padding为20vp，总和320vp，剩余空间40vp根据flexGrow值的占比分配给子元素，未设置flexGrow的子元素不参与分配。

  第一个元素以及第二个元素以1:4分配剩下的40vp。第一个元素为100vp+40vp * 1/5=108vp，第二个元素为100vp+40vp * 4/5=132vp。
* [flexShrink](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-flex-layout#flexshrink)：当父容器空间不足时，子元素的压缩比例。

  ```TypeScript
  Flex({ direction: FlexDirection.Row }) {
    Text('flexShrink(3)')
      .flexShrink(3)
      .width(200)
      .height(100)
      .backgroundColor('#F5DEB3')

    Text('no flexShrink')
      .flexShrink(0)
      .width(200)
      .height(100)
      .backgroundColor('#D2B48C')

    Text('flexShrink(2)')
      .flexShrink(2)
      .width(200)
      .height(100)
      .backgroundColor('#F5DEB3')
  }.width(400).height(120).padding(10).backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/PGnFKtyXS3qR6ch_9GqcZA/zh-cn_image_0000002829746417.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=E57D55FFE02C98AE436EE826BE808084C0791B5075F1076D76DE4C021BEBBA6C)

  父容器宽度400vp，三个子元素原始宽度为200vp，左右padding为20vp，父容器给子元素的布局空间为380vp，超出父容器空间220vp。

  将第一个元素和第三个元素以3:2的压缩比例进行压缩，直至不再超出父容器提供的布局空间。第一个元素为200vp - (220vp / 5) * 3=68vp，第三个元素为200vp - (220vp / 5) * 2=112vp。

## 场景示例

使用弹性布局，可以实现子元素沿水平方向排列，两端对齐，子元素间距平分，垂直方向上子元素居中的效果。

```TypeScript
@Entry
@Component
struct FlexExample {
  build() {
    Column() {
      Column({ space: 5 }) {
        Flex({
          direction: FlexDirection.Row,
          wrap: FlexWrap.NoWrap,
          justifyContent: FlexAlign.SpaceBetween,
          alignItems: ItemAlign.Center
        }) {
          Text('1').width('30%').height(50).backgroundColor('#F5DEB3')
          Text('2').width('30%').height(50).backgroundColor('#D2B48C')
          Text('3').width('30%').height(50).backgroundColor('#F5DEB3')
        }
        .height(70)
        .width('90%')
        .backgroundColor('#AFEEEE')
      }.width('100%').margin({ top: 5 })
    }.width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/P8tqVOIRQHyNg1zCeAesJA/zh-cn_image_0000002801306560.png?HW-CC-KV=V1&HW-CC-Date=20261208T060801Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF458EFADA20661376EACD7E8E782B945113B9A8928E0087D40DE94D99671693)

