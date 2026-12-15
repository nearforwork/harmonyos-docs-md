# 弹性布局 (Flex)

## 概述

弹性布局（[Flex](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex)）提供更加有效的方式对容器中的子元素进行排列、对齐和分配剩余空间。常用于页面头部导航栏的均匀分布、页面框架的搭建、多行数据的排列等。

容器默认存在主轴与交叉轴，子元素默认沿主轴排列，子元素在主轴方向的尺寸称为主轴尺寸，在交叉轴方向的尺寸称为交叉轴尺寸。

**图1** 主轴为水平方向的Flex容器示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/-lhA1XuxQrK1gLXuoB6Hmg/zh-cn_image_0000002805984880.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D27D4281CEA34DD08AD5D21AF877D06E4AC69A53ECCE0941F0FA0C6684803493)

## 基本概念

* 主轴：Flex组件布局方向的轴线，子元素默认沿着主轴排列。主轴开始的位置称为主轴起始点，结束位置称为主轴结束点。

* 交叉轴：垂直于主轴方向的轴线。交叉轴开始的位置称为交叉轴起始点，结束位置称为交叉轴结束点。

## 布局方向

在弹性布局中，容器的子元素可以按照任意方向排列。通过设置[FlexOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex#flexoptions对象说明)的参数direction，可以决定主轴的方向，从而控制子元素的排列方向。

**图2** 弹性布局方向图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/v5AbNZ1dQDme7hIFPIf9Tw/zh-cn_image_0000002834464567.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AB145E186E6C600FBF6F4AD8A90D3D013365819A20702CD7921EE84C292CEA7)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/WENOYwwxREm6-XXeByc1og/zh-cn_image_0000002806144818.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA13C335E2AEA6F2A74512B52175652DA2537F93256DD81EAAA02FD7961A5424)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/4LrKAJQiRly_vYqdBW6n1Q/zh-cn_image_0000002834384575.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF0B32CFFC97E841BD9A1233B0702F10EC55EC8FB3DBEBBA6B4E2931483B1D2B)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/L6n2UDPgTjGfQLu6y5WlNw/zh-cn_image_0000002805984882.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C57575AA37A38149169B416AC50F6267E868C4D0833232D08E67A30FA49A407)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/yTQc2TaeRsOrE8v_80Ge7w/zh-cn_image_0000002834464569.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F2DC8FE2DCE1485F694ADFAB14F7A644FB41D0A8D88AE0C45D4C801A3CC84A6)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/294VCZRdSEy-BiisPIR9Yg/zh-cn_image_0000002806144820.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B508D0D75C2D2C380F93B531E16583FE82129A30E8A1E99B732B201F64DA501F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/l4k0JU2LS72DVijHW9bAKw/zh-cn_image_0000002834384577.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=75A4494D26E0A01A84100F3C8DB502F3BB4F8BB17356181D318E0BE5CE41B4A1)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Slii7l7zQgKL3HB4Dd4KJA/zh-cn_image_0000002805984884.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9173A0DAD217C644046B1E17A1829D8D8FCC5410A460738DF136446D494B0895)

## 主轴对齐方式

通过[justifyContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex#flexoptions对象说明)参数设置子元素在主轴方向的对齐方式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/pdZDKmYcRYWqlFhJ6Gqc6w/zh-cn_image_0000002834464571.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=1856ADAC9999712C8A5FC449E5243699592DCEABFDA2CC55A3C54432B36713B9)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/ZUD3PMVsRHm_u08Qch1lkw/zh-cn_image_0000002806144822.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=937915F43C2025B1841A38785BDFA5B1B79353998C3B21CDA1AE28F7AA7CBAB5)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/rBXKt9ozQqGGMAJirZ6g0Q/zh-cn_image_0000002834384579.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFE509D8D485DF5C0A6C77C0D667C525C1B4646E8813438B7DBD941E5FA3B669)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/PPE1sbc_QlSFIXmT3oXKSA/zh-cn_image_0000002805984886.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7085E2D7CA63D4A020E18F4C47CB9E9F45A0DE8162E9A6150AFE0A11A52DB49C)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/utHZT3cfSca_etnz5XR8lg/zh-cn_image_0000002834464573.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=56E498D6E76002BAE6AF18D6A5F65D9EB2EB476E22F77F8ADED5FB65E80C5136)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Jzk8BxruQhqEXAqy1szSTQ/zh-cn_image_0000002806144824.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=80C6233449A589D24B9A4C56B57FCB964E420360B0A114F61122AF31EE47DAF5)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/fLjW37jlT9GjyMJ6ZttwLw/zh-cn_image_0000002834384581.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F03451DFA391EA1548F34010D357B76BEE595B196F45BA1B6B84489E76295AA)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Eo7Z_mfcRASL0c_YzF6u4A/zh-cn_image_0000002805984888.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC378F5D2FD96E5A9AE9651D0F27F47B6246BC123DFB3E16F8F7A528DA267EA3)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/dh81yKb2SdGyy_qTBjt72g/zh-cn_image_0000002834464575.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BE9EBE0C1BFE6C0304A94ABC3C75D995527474F7DF7B7D12088D94EE13F9DA9)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/KUmd897zTqKsGjFmaNtPiQ/zh-cn_image_0000002806144826.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FB29762A4C0185EDDF3E9944DA18185A1ADACB4D67DA44122A782DE0199C534)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/MtwmZHj6RFGs06vEAUGcZg/zh-cn_image_0000002834384583.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F5E9A8287D8E32F28A0B72B432CCDE3BD267378B2FEA93CA635B010D743E24B)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/G7J9o3o8RNyAGhyQ8eFXuQ/zh-cn_image_0000002805984890.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D73AB6352FFFD89E92B7FD22A59B03492BC07DC1166443098E2E6B1D454A59E)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/Hlem3dMlRSK7QbdHNEU0fw/zh-cn_image_0000002834464577.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBB8CB3E7CF949DBCFCA7B65074DBD129C1B13CD7BFB42CD0E40D25EEF89A46F)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/EGYooq3kSKmBYQ1hKYg9lQ/zh-cn_image_0000002806144828.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=97DC79C8673BE9EE13CAA63100A18EF9423D88A648FAA74FB0A8432535DECFC9)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/zpl2WhEjR_6v1nwdRVhSXw/zh-cn_image_0000002834384585.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE05C339D1234F3080334CD8A93481E713A96C6747455D0176E017BDF7790A94)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/cIGrdwvuSPaud8ZFyTk4GQ/zh-cn_image_0000002805984892.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AFDA3A11782DA9CE82028145F04E65746FB9FF07819855F8D6729A2F0C6ED30)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/o70taBmgQzSuy7pBRngvNA/zh-cn_image_0000002834464579.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABDA04B79EE5912569B630B1D65CA2A293A5718176E88DB66C58FD448A187153)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/_iR4rbTGTeWzIcdYClR4-A/zh-cn_image_0000002806144830.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=273EC2EC8713DDE1A7854FC28AEB229DF8D84E03BBC28DDE7D1FA25B67DF4784)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/yD3-KQ8rR6iyooBDESjLkg/zh-cn_image_0000002834384587.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D014A4F91B99DB8CE07A6FE9EE40891F5AE80043470A5E60955F3B2D9BE5290)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/vqKUgLuGTJ-i5_48b3Q68g/zh-cn_image_0000002805984894.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=693B0612F5683283C5C4E8730FA14E86F733340C77B45E7C1B326C1B831C9333)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/eX2LXSL1SayLvqEyVNefTg/zh-cn_image_0000002834464581.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C0675D2D3669CEFD745B50584E2D55F6145FCDD2822E82960D7F04C390496B6)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/fardfYmNS-ODPJ9Ddd8UMw/zh-cn_image_0000002806144832.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE771FC49D5E43F82EE8CE069F3E2FCD99956C142CE35D84BD5701B1ACE37297)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/hfe-mWpYTbKoueUQ4vv5DQ/zh-cn_image_0000002834384589.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CD5740F1C7DBD906BACC6C2E1F2327BE923E55AD9F933ECDD03159A25BABBBF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/gkpZUnxOR-K07i7YJEmDjg/zh-cn_image_0000002805984896.png?HW-CC-KV=V1&HW-CC-Date=20261215T061730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BBF1A5E4ACEAEBCC28D9E06C1EF1B56570EB01164C16EC3AACD209427FC4F0A)

