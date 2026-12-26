# 线性布局 (Row/Column)

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)和[Column](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。
> 说明
>
> 在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-optimization-guidance)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/frRSnDQTSSWiZUize21x7Q/zh-cn_image_0000002815737436.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFA288EDA1D202B3D8E6BFEAA53A95BA009D2499483C1F6A830CA6BE69BAD29C)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/zW1lkzrgRM-YkEB_29I3gQ/zh-cn_image_0000002815577466.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA57F9A015AAEDFCA103E46DEB375E6D803A81F583296107321B5C747CA92FD0)

## 基本概念

* 布局容器：具有布局能力的容器组件，可以承载其他元素作为其子元素，布局容器会对其子元素进行尺寸计算和布局排列。

* 布局子元素：布局容器内部的元素。

* 主轴：线性布局容器在布局方向上的轴线，子元素默认沿主轴排列。Row容器主轴为水平方向，Column容器主轴为垂直方向（图示可参考弹性布局[基本概念](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-flex-layout#基本概念)中的主轴）。

* 交叉轴：垂直于主轴方向的轴线。Row容器交叉轴为垂直方向，Column容器交叉轴为水平方向（图示可参考弹性布局[基本概念](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-flex-layout#基本概念)中的交叉轴）。

* 间距：布局子元素的间距。

## 布局子元素在排列方向上的间距

在布局容器内，可以通过[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)组件的[space](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row#rowoptions18对象说明)属性或[Column](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column)组件的[space](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#columnoptions18对象说明)属性设置排列方向上子元素的间距，使各子元素在排列方向上有等间距效果。

### Column容器内排列方向上的间距

**图3** Column容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/8Y-zv4WUQdqilnt-SxZ9YQ/zh-cn_image_0000002843857209.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EEFC5CB21CE056C5C75D79DB7831753C72269E6C99123CE4995881153EEAE47)

```TypeScript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/5nRTvs3mREa0Q5VPEqRs7g/zh-cn_image_0000002843777227.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=535ACCB342A1DE47C251CEEEF0865C7077C33843B8C0CB845B98520C1257751B)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/abdi5V38QBWUAn6BT9QTsA/zh-cn_image_0000002815737438.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=66B331F002DFD0E56703D302451E11A6911E385B711900152146AC6B2C403ACE)

```TypeScript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/AVqMyfkAQS2r7YpV9MmoUQ/zh-cn_image_0000002815577468.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=9910C6244981FB58AAB327C64ED4109DB6ADF40331536B4A53781FAF4CB69231)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/xTSPozyrRsinq4OYcY2qeQ/zh-cn_image_0000002843857211.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA24DB6BA073688F22C6E663E2B46B07535ED4A513D79AA5E01829D5B68FC320)

* justifyContent(FlexAlign.Start，默认值)：元素在垂直方向首端对齐，第一个元素与行首对齐，同时后续的元素与前一个对齐。

  ```TypeScript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.Start)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/_8ZKzYNjTdCrfPAHW6z1Pg/zh-cn_image_0000002843777229.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=218577B97F4419575421B059F34BA1436103AAC9D8CA80766E4327DC11ABA7F5)
* justifyContent(FlexAlign.Center)：元素在垂直方向中心对齐，第一个元素与行首的距离与最后一个元素与行尾距离相同。

  ```TypeScript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.Center)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/gsuLhAXYRtOlc2Ug5BgFmQ/zh-cn_image_0000002815737440.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=52940C9914B749E7EA43A700E991B4DAC46A07E3ED31BF1AFB2C285BDE5BB2E0)
* justifyContent(FlexAlign.End)：元素在垂直方向尾部对齐，最后一个元素与行尾对齐，其他元素与后一个对齐。

  ```TypeScript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.End)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/GauvqALVTTWKucR2yIwckQ/zh-cn_image_0000002815577470.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AAF3136CE2D827FD371D078F51DC6E679085D8D3697F237C94B43FCEEBA98D0)
* justifyContent(FlexAlign.SpaceBetween)：垂直方向均匀分配元素，相邻元素之间距离相同。第一个元素与行首对齐，最后一个元素与行尾对齐。

  ```TypeScript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceBetween)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/i7WKmCepSRSNopXDxc3Xgw/zh-cn_image_0000002843857213.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5A74A670BFD0C0AE5CF4F619B1863BFA19CBC931123C58C7B9AE6BE6D699DEA)
* justifyContent(FlexAlign.SpaceAround)：垂直方向均匀分配元素，相邻元素之间距离相同。第一个元素到行首的距离和最后一个元素到行尾的距离是相邻元素之间距离的一半。

  ```TypeScript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceAround)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/-iMtO81CQzq8TuI1q5GBiQ/zh-cn_image_0000002843777231.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B85254E6DF93D1FBDC2AA62909A01C07B794862711F436B456798AC5AC3A8A8)
* justifyContent(FlexAlign.SpaceEvenly)：垂直方向均匀分配元素，相邻元素之间的距离、第一个元素与行首的间距、最后一个元素到行尾的间距都完全一样。

  ```TypeScript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceEvenly)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/Gc-ZeK6dRw69tNqLi50knw/zh-cn_image_0000002815737442.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=72265A5E48725540EF37D0EAEBC34F66A63A8D7BDD1E865FAE8D7B21911AE1D2)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/8JZVacumRQSxtqTa5wZxCw/zh-cn_image_0000002815577472.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=2352E0BA7256DF9EF64D489528E189667B3270E56C339C59E7D566F55DE9FAA9)

* justifyContent(FlexAlign.Start，默认值)：元素在水平方向首端对齐，第一个元素与行首对齐，同时后续的元素与前一个对齐。

  ```TypeScript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.Start)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ihm683wUT0ifauqHvqFQJw/zh-cn_image_0000002843857215.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=432C6B880B442E39FECAAA395E010C6CB4091964A9B5EEA3F2308B206E1C7593)
* justifyContent(FlexAlign.Center)：元素在水平方向中心对齐，第一个元素与行首的距离与最后一个元素与行尾距离相同。

  ```TypeScript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.Center)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/6limvizrS86iz-BLNfbJ-A/zh-cn_image_0000002843777233.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F16D02BC97B0674B4743A5E84D0C6F5E1DE43090B7DBEB114EE6B9E6FD353F8)
* justifyContent(FlexAlign.End)：元素在水平方向尾部对齐，最后一个元素与行尾对齐，其他元素与后一个对齐。

  ```TypeScript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.End)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/k9IrFxg_ToSZmiIUuXG_iQ/zh-cn_image_0000002815737444.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=7968316A8752CCBFF6E2A6E99FE804D62EE03C0CB4A6D67CF1553B3261F9383B)
* justifyContent(FlexAlign.SpaceBetween)：水平方向均匀分配元素，相邻元素之间距离相同。第一个元素与行首对齐，最后一个元素与行尾对齐。

  ```TypeScript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceBetween)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/5xE57KiMTu-ra4x2Uifhpg/zh-cn_image_0000002815577474.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CEB9FF43E2A7F3ECB89637F036925530C6EC22537EA8A5AB984055BC52D070C)
* justifyContent(FlexAlign.SpaceAround)：水平方向均匀分配元素，相邻元素之间距离相同。第一个元素到行首的距离和最后一个元素到行尾的距离是相邻元素之间距离的一半。

  ```TypeScript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceAround)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/1Sd-l4w_Q2Wnl7EMeigvgA/zh-cn_image_0000002843857217.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B5AE6A7C5CB6224B95DC5C9FC6785545C0F80176350092F2B10CB0852805998)
* justifyContent(FlexAlign.SpaceEvenly)：水平方向均匀分配元素，相邻元素之间的距离、第一个元素与行首的间距、最后一个元素到行尾的间距都完全一样。

  ```TypeScript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceEvenly)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/MiW29gNjRS2aoM5Knz0pCw/zh-cn_image_0000002843777235.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB0C36E12831FE7D32B1137EA1D6F1DED41DE7D89970502966A748270254CBA4)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#verticalalign)类型，水平方向取值为[HorizontalAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#horizontalalign)类型。

[alignSelf](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-flex-layout#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/toCCasqUR8mAeIQSSeIQDA/zh-cn_image_0000002815737446.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB68DF2CFEFB296971E0DDCA238A085C1ECC29E6FB893BD51789CF26C147CE5E)

* HorizontalAlign.Start：子元素在水平方向左对齐。

  ```TypeScript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').alignItems(HorizontalAlign.Start).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/Y5oF9amIT9uWvU-x2Gq77g/zh-cn_image_0000002815577476.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3059568E3886C0D8C9696D9B0C8FD34DFAAC7F623EC3FE41C20E25C6E73476F)
* HorizontalAlign.Center（默认值）：子元素在水平方向居中对齐。

  ```TypeScript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').alignItems(HorizontalAlign.Center).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/dEEXi7VgRXyhZkUTZoQEpA/zh-cn_image_0000002843857219.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=29D9893E86378910C5639B8081C72A351F6A8A692E02E54E4B55A085C5836B0F)
* HorizontalAlign.End：子元素在水平方向右对齐。

  ```TypeScript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').alignItems(HorizontalAlign.End).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/_RhOLgkqRH2FGdWskSXsTw/zh-cn_image_0000002843777237.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=076BE1A17CE8A9978A132A49FF4378CB62B53FF16EDDE94A4527D3C7C5898F9E)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/aDgWp4_XQZ2x1-GuxSxLTQ/zh-cn_image_0000002815737448.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=C04B5E63B75F4F0C90BF49E7BBFF1B3CDE606D485BD65061215056C6A0DDBF41)

* VerticalAlign.Top：子元素在垂直方向顶部对齐。

  ```TypeScript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).alignItems(VerticalAlign.Top).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/nkm2_9TxT2G_aIKcIlfsjQ/zh-cn_image_0000002815577478.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=64BDD2CAFA1B90A0AB12E9B3C5137480AA1DD470A5B0E39F3A7A7E386D6DFC99)
* VerticalAlign.Center（默认值）：子元素在垂直方向居中对齐。

  ```TypeScript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).alignItems(VerticalAlign.Center).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/MKqtYNPNTny4BDbgCAYpNw/zh-cn_image_0000002843857221.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EF2371A6B3742E01F4DE05478EB3A48F4F390E6C3444F12E353D88B36F1E18A)
* VerticalAlign.Bottom：子元素在垂直方向底部对齐。

  ```TypeScript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).alignItems(VerticalAlign.Bottom).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ub1s9HDyT2ms6ByiprpQoQ/zh-cn_image_0000002843777239.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC8C9805E7A504BB0A5A28EC902430524B4AC80E6F5AC21EEEE2D2BBA6694350)

## 自适应拉伸

在线性布局下，常用空白填充组件[Blank](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank)，在容器主轴方向自动填充空白空间，达到自适应拉伸效果。Row和Column作为容器，只需要添加宽高为百分比，当屏幕宽高发生变化时，会产生自适应效果。

```TypeScript
@Entry
@Component
struct BlankExample {
  build() {
    Column() {
      Row() {
        Text('Bluetooth').fontSize(18)
        Blank()
        Toggle({ type: ToggleType.Switch, isOn: true })
      }.backgroundColor(0xFFFFFF).borderRadius(15).padding({ left: 12 }).width('100%')
    }.backgroundColor(0xEFEFEF).padding(20).width('100%')
  }
}
```

**图9** 竖屏（自适应屏幕窄边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/WcyksIGvRkqdHlJ3kARlug/zh-cn_image_0000002815737450.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7C1A15AF6228985176FF25326F66600088AC2D0EB7F0F55A1682EB2F795748E)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/Xh5AwgMcS0uUyQCzurzF3g/zh-cn_image_0000002815577480.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=97E4301B0860876146A0413B592EBD8FD74D5146249E0CFF968ADA1B70676F3B)

## 自适应缩放

自适应缩放是指子元素随容器尺寸的变化而按照预设的比例自动调整尺寸，适应各种不同大小的设备。在线性布局中，可以使用以下两种方法实现自适应缩放。

* 父容器尺寸确定时，使用[layoutWeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#layoutweight)属性设置子元素和兄弟元素在主轴上的权重，忽略元素本身尺寸设置，使它们在任意尺寸的设备下自适应占满剩余空间。

  ```TypeScript
  @Entry
  @Component
  struct LayoutWeightExample {
    build() {
      Column() {
        Text('1:2:3').width('100%')
        Row() {
          Column() {
            Text('layoutWeight(1)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(1).backgroundColor(0xF5DEB3).height('100%')

          Column() {
            Text('layoutWeight(2)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(2).backgroundColor(0xD2B48C).height('100%')

          Column() {
            Text('layoutWeight(3)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(3).backgroundColor(0xF5DEB3).height('100%')

        }.backgroundColor(0xffd306).height('30%')

        Text('2:5:3').width('100%')
        Row() {
          Column() {
            Text('layoutWeight(2)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(2).backgroundColor(0xF5DEB3).height('100%')

          Column() {
            Text('layoutWeight(5)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(5).backgroundColor(0xD2B48C).height('100%')

          Column() {
            Text('layoutWeight(3)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(3).backgroundColor(0xF5DEB3).height('100%')
        }.backgroundColor(0xffd306).height('30%')
      }
    }
  }
  ```

  **图11** 横屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/AP7VC54uQJiuRe9a7S0OGQ/zh-cn_image_0000002843857223.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC4242E08221C3BB1C3696B0F88DE951E48C7A76C640CB4B42DC2D6A3720EB9A)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/LvfhmzX4S_Gzyu5l5hWGoQ/zh-cn_image_0000002843777241.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=13C80B6D0352442805F5A348E8F006244A2ACCE3DD9D80AE3DB920F08FAD58D9)
* 父容器尺寸确定时，使用百分比设置子元素和兄弟元素的宽度，使它们在任意尺寸的设备下保持固定的自适应占比。

  ```TypeScript
  @Entry
  @Component
  struct WidthExample {
    build() {
      Column() {
        Row() {
          Column() {
            Text('left width 20%')
              .textAlign(TextAlign.Center)
          }.width('20%').backgroundColor(0xF5DEB3).height('100%')

          Column() {
            Text('center width 50%')
              .textAlign(TextAlign.Center)
          }.width('50%').backgroundColor(0xD2B48C).height('100%')

          Column() {
            Text('right width 30%')
              .textAlign(TextAlign.Center)
          }.width('30%').backgroundColor(0xF5DEB3).height('100%')
        }.backgroundColor(0xffd306).height('30%')
      }
    }
  }
  ```

  **图13** 横屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/7I_a3hutR-eN2V1SiEo-GQ/zh-cn_image_0000002815737452.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBFF3AC92EC444D720E05A1B7E1C822901F7BB5E5D7ACAF8BCCB67E8DBC27523)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/ZDmUEmScSYOPTOjz22HFrQ/zh-cn_image_0000002815577482.png?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A88A5944D7B6755B23466FB5D32F7DB7A8425D689A03EE4C3A280B3055AC8188)

## 自适应延伸

自适应延伸是指在不同尺寸设备下，当页面的内容超出屏幕大小而无法完全显示时，可以通过滚动条进行拖动展示。对于线性布局，这种方法适用于容器中内容无法一屏展示的场景。通常有以下两种实现方式。

* [在List中添加滚动条](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-create-list#添加滚动条)：当List子项过多一屏放不下时，可以将每一项子元素放置在不同的组件中，通过滚动条进行拖动展示。可以通过[scrollBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll#scrollbar)属性设置滚动条的常驻状态，[edgeEffect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll#edgeeffect)属性设置拖动到内容最末端的回弹效果。

* 使用[Scroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll)组件：在线性布局中，开发者可以进行垂直方向或者水平方向的布局。当一屏无法完全显示时，可以在Column或Row组件的外层包裹一个可滚动的容器组件Scroll来实现可滑动的线性布局。

  垂直方向布局中使用Scroll组件：

  ```TypeScript
  @Entry
  @Component
  struct ScrollVerticalExample {
    scroller: Scroller = new Scroller();
    private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];

    build() {
      Scroll(this.scroller) {
        Column() {
          ForEach(this.arr, (item?:number|undefined) => {
            if(item != undefined){
              Text(item.toString())
                .width('90%')
                .height(150)
                .backgroundColor(0xFFFFFF)
                .borderRadius(15)
                .fontSize(16)
                .textAlign(TextAlign.Center)
                .margin({ top: 10 })
            }
          }, (item:number) => item.toString())
        }.width('100%')
      }
      .backgroundColor(0xDCDCDC)
      .scrollable(ScrollDirection.Vertical) // 滚动方向为垂直方向
      .scrollBar(BarState.On) // 滚动条常驻显示
      .scrollBarColor(Color.Gray) // 滚动条颜色
      .scrollBarWidth(10) // 滚动条宽度
      .edgeEffect(EdgeEffect.Spring) // 滚动到边沿后回弹
    }
  }
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/2gHcopb2TCGh1uYT7SYSoQ/zh-cn_image_0000002843857225.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C1C4D0412D53D47C5D76D4B483587ABFD02DF2AF65E803A5F720ED16FBAEBBF)

  水平方向布局中使用Scroll组件：

  ```TypeScript
  @Entry
  @Component
  struct ScrollHorizontalExample {
    scroller: Scroller = new Scroller();
    private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];

    build() {
      Scroll(this.scroller) {
        Row() {
          ForEach(this.arr, (item?:number|undefined) => {
            if(item != undefined){
              Text(item.toString())
                .height('90%')
                .width(150)
                .backgroundColor(0xFFFFFF)
                .borderRadius(15)
                .fontSize(16)
                .textAlign(TextAlign.Center)
                .margin({ left: 10 })
            }
          })
        }.height('100%')
      }
      .backgroundColor(0xDCDCDC)
      .scrollable(ScrollDirection.Horizontal) // 滚动方向为水平方向
      .scrollBar(BarState.On) // 滚动条常驻显示
      .scrollBarColor(Color.Gray) // 滚动条颜色
      .scrollBarWidth(10) // 滚动条宽度
      .edgeEffect(EdgeEffect.Spring) // 滚动到边沿后回弹
    }
  }
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/0C4WjfzkQ7-QQ7gSaLqA0w/zh-cn_image_0000002843777243.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101714Z&HW-CC-Expire=31536000000&HW-CC-Sign=22FB329CD3622869B797C25F2B580ECB423F0EEF2EEA1AB2E1788ABD5E37B3D3)

