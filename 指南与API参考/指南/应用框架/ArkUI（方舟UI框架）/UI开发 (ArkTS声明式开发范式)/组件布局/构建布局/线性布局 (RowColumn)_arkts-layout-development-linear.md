# 线性布局 (Row/Column)

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)和[Column](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。
> 说明
>
> 在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-optimization-guidance)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/kKuvb3UuQ8qK0oFKgZTr9A/zh-cn_image_0000002810523330.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADE53A0BDEACFAA42571C7EB51547510F919AA1CC4E0ED76131295AA982100A4)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/plvLzk2uSvSaN7Kts60mIg/zh-cn_image_0000002838483263.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1FE369D9E98097B0827BBDBE16CAE895BD2A6FDFD46DD325818CFBBCB2BB28B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/L0fPA7WaTQSxUDn1bfzccw/zh-cn_image_0000002810363336.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FF1497005BC2E29094BD2621FF8243B86AE84A5E72141AF183D45771D0832FD)

```TypeScript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/NwtfNqBIR028v2yAC6cGoA/zh-cn_image_0000002838523235.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD4A7B40A6B6ADDD1198FF81F55737470DA630BD6F950ECFD4BBD1743E82B25D)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/qsLJi9YmTPyZEwFrPnMxcw/zh-cn_image_0000002810523332.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E17019A4853941C8A8151A7968F3315BAE5514049051D7320C72503BF7D6ABA)

```TypeScript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/OQQ-0xsPT9qTe4NYLgdsLw/zh-cn_image_0000002838483265.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=B784A018DD590B0FE9CD4DF07859EBEAD18BE25BCE739B909CB415011905E2DB)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/F-lGB1bgR8K7g_QDN-oSqQ/zh-cn_image_0000002810363338.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=22F636C08F5C29FE5317AEB03498A587EB48619350E84483787A8BFFA83BD46D)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/7-xdYN5YS2-UKRMbxZEHsQ/zh-cn_image_0000002838523237.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ECBFAEE93BC9759AA3E00C498D0C6D936C3DD0C9E0A2E4E038A26FFA3A1C0B6)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/L-lmRY6OR7mpPoE2qWa3nw/zh-cn_image_0000002810523334.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A1B758E1ECCE0CA87CBC7AADA51A97F70FBCEC1AF985DEDDEF6A613F102B3DA)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/tPgtRhxSQ32P3DWPX6BJ0w/zh-cn_image_0000002838483267.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=97889F058955F7B55BB94DC9347D48AC3381F3C4856B13EDE62B3A1F1565A3A2)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/gkHPLzzoRi2AUGSa4ymzfg/zh-cn_image_0000002810363340.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4CE297B2BF650FBC9AFC29889D594AA1C2F975C18655B93E9731B83995B455F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/P9zzjdhfTliEIDt25XVp4w/zh-cn_image_0000002838523239.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=5542B89DBC9CDA57DBD91575CA4F14C25A1CD151AFBB6983BA26596D52F986DD)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/2tvCzzdvQqOlaMzCQ-AWTw/zh-cn_image_0000002810523336.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AB6B56FAC49E9E3B1E8F404A180308BF2FE1800ECF800502EEBF42B59EEB3D3)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/3hyz35a7Q1iD6iUQbrusLg/zh-cn_image_0000002838483269.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B465627D76AB019959D762E99F27203774B3B3D583A7B763BE709B60B101E0D)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/03R7iGTkSoSk_YPVcLtSMA/zh-cn_image_0000002810363342.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D0E718F58BC10DB30D4234027B7909617EB17F8F2BC5AAD6217BB28ACE9EF74)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/BNYLKnJ5SDKbToh8cb2XSg/zh-cn_image_0000002838523241.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA7AF46578155B39B3DB0314F196031B9A4775A85E294C6DB1C78C4DA87DC83F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/VCdXd3z9Sq6uyVUbZD8mhQ/zh-cn_image_0000002810523338.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=64D984B0F1819E8C31154C964AF3B3CFC4FA3B00318AA26208FEFD1416AD2B5A)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Se-eaj7XRuiZ8e7ysG_fgQ/zh-cn_image_0000002838483271.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=955BC49BB788252B370CB709BBA7578EC1862FB4ED1894F73D254120D482D695)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/04JsMXhbRiK3ZdOK3PuIyA/zh-cn_image_0000002810363344.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=B758C7B5EA22FBEC778868CCEA5A705DF3BD97B12820186ADC0AC330CAAFD1AF)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/zsD91nhNQe6d6pFZmnUqOQ/zh-cn_image_0000002838523243.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F13481E6D201E77251406D55E12F1AF368CB57F3E809B54E11FF302217B8B7D)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#verticalalign)类型，水平方向取值为[HorizontalAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#horizontalalign)类型。

[alignSelf](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-flex-layout#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/fOzKW34NS-69m7jK800-bw/zh-cn_image_0000002810523340.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=908BF0BB04239D4A369C51324A610D4D72034549AE9BBF0A5B9C4B5A3A41AAB7)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/jxgxAxJjR1eV7v_7t3Kj_w/zh-cn_image_0000002838483273.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D96B81322279DCE950F0B920FEB50E37F3261798ABBCD9576D3EF27F389AA57)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/yAfk92R2RkK8zG4IVzI5mQ/zh-cn_image_0000002810363346.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=C013EF28DF9A2A32B67607AE8069A07B53D633B057CAB971B60653143A5C7E33)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/G6m6EdN3RFO1bLemWRALxQ/zh-cn_image_0000002838523245.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=F718640D8FB103C2FC121BDE39694D4F70BF7923060BAA002B3DF8885C708E71)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/jDUF6hZ8TG-GbJFGmrQNqg/zh-cn_image_0000002810523342.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB648D26773B945FD0DC89D26CD514A93BBCFAA263855181CFE949EBAA344711)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/qz80Y849QP6yO7h048mN6A/zh-cn_image_0000002838483275.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DFD467287F84C74485530E18205EF9FC0BE05C2891AB4B6987182DD60D78D1F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/_TLEJM2LSsmxY_CQlyPCCg/zh-cn_image_0000002810363348.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=60E69AEA45D15ED69AC24C510D50B90D7F23265E6E7E02313FAED9767CAC7B46)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Z7WQ1wzvSY6JFJAxc0rkHg/zh-cn_image_0000002838523247.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=E79D3F579822B2533E20E21A5600D53699D4EB302E14650D5A33C84D297F3E00)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/ysWJCC3XQ0SzXIK88ZJ_Lw/zh-cn_image_0000002810523344.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=F315D4019B623C5D3CD5D065D6A5636E0F1AA85B35943B95E03F3CF4E0F549EB)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/ifHtpYpnRGar4-AT3n_69g/zh-cn_image_0000002838483277.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=D21ECED4A93C152E4DEDD0AE93F4C88B5CE6DB51FC4730985E89988D66544DF8)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/sg70_CjvScCZi8LZryq_tg/zh-cn_image_0000002810363350.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=54E03AD2AE14E51711055277CA6638244CEC9FDEF0B090413E03FBCCEA173A5E)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/aWSJdI0RQFyajR6ufZEROw/zh-cn_image_0000002838523249.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=71ECC65FE5C743F56363417170695690FEFB9657382385832BE63E0B3A6E14AB)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/bnVztAU2RoKuFOftER9Q7A/zh-cn_image_0000002810523346.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=59B00A412B34009E2D2C595F432B0AC599681E49926D465CE7A24DB4360E4F50)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/Rl_97nobQQ-4s8m6kaAtPg/zh-cn_image_0000002838483279.png?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=272DE43684BB15DE9C4307D0A7248CD4DDF0EBEA24E019F093B77F22D2D29025)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/YeH3p7JmSmWOSzPZksJDjQ/zh-cn_image_0000002810363352.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8105F645BB8B3F0E768D9D0D9C469248099646FD9EA15A3BD582C4A0163DE9B)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/gyqT2L6HSo2o9Cj9jCZxfA/zh-cn_image_0000002838523251.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083436Z&HW-CC-Expire=31536000000&HW-CC-Sign=05198536E4458A62D1617BC9231FDDCF99AD165FF202E376044954B54EDA35E8)

