# 线性布局 (Row/Column)

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)和[Column](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。
> 说明
>
> 在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-optimization-guidance)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/k1kH39sqTPON5izOkGqGjQ/zh-cn_image_0000002826631043.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE821A0A7082F4FBEDD670FA71AE8E72330207B84A7AA987345AA69854D9719D)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/dXVuQS8gR8Wb-MjUspjxQg/zh-cn_image_0000002826511101.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=F716BE5E2A7BB803FBC7F5048894E8EC7E7DBD6643E3494D0FA6F1E493CA75EB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/bK_2cmmdTOCBBNTW0b83IA/zh-cn_image_0000002798151104.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B6F8279E2B00A34F4AE8CD33242888BB96D717B92B30EB4F40F0602C2FC6B5F)

```TypeScript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/QyDcMkKfQySBdZ5CJA4ZlQ/zh-cn_image_0000002797991174.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=A412B94BB38D2B55A39D012DC668E4BE661514EE52AD3779B94B5D91786A3F44)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/dvVL-5ZCSlqhq3AXLOcpmA/zh-cn_image_0000002826631045.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=9770FE1B0012A7190CBABB969F44481BC086A0E09045F3C91D289E8A9BCD4B17)

```TypeScript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/IIR1aRx_Tv6rIuJlbIJ_2g/zh-cn_image_0000002826511103.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=688AAA48FDB9D160A8C75A6EB6D5479A91E9890C3B8EF844D2DBDD8CAF0FF7F1)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/XuSIgOBIS0SKEqO5LmN4Ww/zh-cn_image_0000002798151106.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7185ADFA4552C0CC42DC2164FA27BDBDAE5FA712CFFCC77B3364387FFE9EBF5)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/ggkwiYfUTXqtaDQnACl-OQ/zh-cn_image_0000002797991176.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=76578D77B1C2C36D4472C9B89CEB9EFEE991A7A6AE5DBFCB2C325A2C7F5D8357)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/qDvJ21HCQnC5eFKrkkKfKw/zh-cn_image_0000002826631047.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=DED13B34CDFF8D8812B0979089572AF334D5ADB764944241B7389ECBD05959F7)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/RmxLegR6TcWmS4TDw22crA/zh-cn_image_0000002826511105.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C6E455CB30765E3A82D3E0559A3613B4EF208036CD83148DC173438FF91BD81)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/n7xe3t4eT4qa3_ojU8v25g/zh-cn_image_0000002798151108.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B21F2BAC6DBC25F2FC2402527F7CD2D771D557E4807E932B5437B6AC8CBCF27)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/Ak6sbrIoRP-oHeTF_0Nmrw/zh-cn_image_0000002797991178.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D2BAF1EE902DBED9AA587E5A97C04EE550FDA0EC9E1CB59A3819534EEE3BB4A)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/Gu_IN68VRM6dkyH3EzygZA/zh-cn_image_0000002826631049.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=699F6EB5BB252EF0014632097CC1BC0FD8F6FE2537F1EF43B872AD3614BCCB0E)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/S_QR57lkQgCxun2-9hSOdA/zh-cn_image_0000002826511107.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FADB2F899E25741C4CA04371C0B89AB66D726F6B62A5037C77C0E7254836AF5)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/80ywzlhNT9y5v0DFBKUAcA/zh-cn_image_0000002798151110.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D787F54CF9B47C5014213EA0F0EC474560E1541E1F01ABA288006C1F8B64019)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/n56ZHYN6Q_-8YEDjJv4Kyg/zh-cn_image_0000002797991180.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A64BD40392DF40153BF98B108C01D1BF16049136F22CD1387F1863E54B9BD6F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/YrXQ-IqQRwWd9_iTO1LRqw/zh-cn_image_0000002826631051.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=5321D3090CE146FBE14B0F01A61399673652E7D4B0F5DBEABFC0BB91F748EC60)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/EzeYRbFYSUSPES_IV9u8eg/zh-cn_image_0000002826511109.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB8F82E29CDA0749E5D78E18A842B505B8F376AF37573345327786F4B6A4D3D5)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/lBZLKRLBQ5WlX1_66EqpMQ/zh-cn_image_0000002798151112.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=5419D3280839B5F1FB4F4A2F0449679C908181B5E55FC590C9B971742793D147)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/dUMKNQkyRV2SR17tEbXYTg/zh-cn_image_0000002797991182.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3F68FA3830C042B3814F7CF331A06D5FA3AC1FB84DF66859C204553F55A2176)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#verticalalign)类型，水平方向取值为[HorizontalAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#horizontalalign)类型。

[alignSelf](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-flex-layout#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/aRF1xlaUSkmxLaYnxOQciA/zh-cn_image_0000002826631053.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB1C8CBE472E176A10670CB457F2DAC787B7B0AD1C6690D7A06CDCF79DE6070D)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/mLsIejeLQ7iLfo0Ozs8jiQ/zh-cn_image_0000002826511111.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=55587B0603E7DFBAC5C7EEFECB37F0D8677CA14F63CF895B5448CEF1D81FF364)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/3dl1kbh6Rrejl2BT1PzBZw/zh-cn_image_0000002798151114.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=84DFFD6AC599E7DD0F4D82FB3F3EDE82ED67C975EF43A8CF4213D5B49293B38E)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/vl94cIBJQXeqgcLeDkBr4g/zh-cn_image_0000002797991184.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=56AE5EACE0166F9713169D0EC4B241287A22BCC3901EA42A5EA270AD3EC2177D)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/VvS0jmBrSOKUvNnb5nRT5g/zh-cn_image_0000002826631055.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EDD086C90CCE58B64F7623E3A98E840289490408759CA748F5626DA34B8F1CB)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/cdJC5JEoRMy4vjPWAlf1JA/zh-cn_image_0000002826511113.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=B17E8482D5ECA04849B7234B1116072CA18AF973FABFEF6BA11190ED8437BFE4)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/wNRW30WhR3aqy7WocPpQgA/zh-cn_image_0000002798151116.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=5845A0A58145882A99B2386E294E63E2BB7B6CD0991B6DBF0CCD82D8FB9DB82F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/HTMPslS_TP2UkwPa7Jpztg/zh-cn_image_0000002797991186.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4ADD02C80E8C1A91DFA53DCAF01E8D8B7B962A5F8573B7A6635DCCE7054D43B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/e13ACTUARvqyjAGz31E5EA/zh-cn_image_0000002826631057.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC50BFDAC035C61FDEE64F83A3B8851EC7506C51C497457F720F6492F957698D)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/puS710XcS1aqI6z0FUW0jA/zh-cn_image_0000002826511115.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=B622DD8BD3D1371F243554FEFC70DBF74E99DBEBAC76EB10F31A41C9811CBA02)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/51BW2PgdSnONMuAH5ieQzQ/zh-cn_image_0000002798151118.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=021E4B969948B30E8364B101CA37CF3A4971D79A78D292376273A48D38E21560)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/EUWUQ3CGRfGKyfeIfz2MWg/zh-cn_image_0000002797991188.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=79267C619DF9362608DDE9AA1CBF97652BDD216BCAF7C583E4FBC74556A06A66)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/rutNxsARTwKJWwwoZ4C-fA/zh-cn_image_0000002826631059.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C0476D3563F5BEF1E88D2842B39336363647EC965219EECEF9D3F7E34990EDA)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/q82fd1baSEeyPx9onN8--w/zh-cn_image_0000002826511117.png?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=97AF8D462BA9B0636DE3110607CCDE36D8B0C9A2852756B727FF506F201EFD34)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/1UktCQnVQSqyZNrJwQHh5A/zh-cn_image_0000002798151120.gif?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE358517539FE79F748702D4D33980EE689C6A5F7960053AA5AA8F9BB3F0B4B6)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/M7ffJd_dQCW235aPiXPWVw/zh-cn_image_0000002797991190.gif?HW-CC-KV=V1&HW-CC-Date=20261130T072738Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CE8DC3B26602796C3242AB18450367AFA2F619D9B830E46B7DF370722BA3BE9)

