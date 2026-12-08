# 线性布局 (Row/Column)

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)和[Column](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。
> 说明
>
> 在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-optimization-guidance)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/qAt9gH8iRXevPffkNwpGBg/zh-cn_image_0000002829706437.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FD7DDCD9F65F87C3439CFB88A6CCB24448CFC221C6989ED26258815F24A4DF3)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/wfrFtd6LSfOFrw5FaMPb7A/zh-cn_image_0000002829746381.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AF01B8EAD7462ECA53E1F3826A76709D736815F58BD6D3063732C536D32AA14)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/yQt8DHDcTLOp6VSAGCQX5w/zh-cn_image_0000002801306524.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FA3A7E82B7A3669311FF8F972B8C21B62029B6D9E51773B758205F303ADF591)

```TypeScript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/c1pYlADfQWS35Sa13moXEg/zh-cn_image_0000002801146582.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=72AED64E7274EDFD3ED8E036B3F2A456691CDF44D6CA3D3E025F5EFF7A8C2C9E)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/7-lxtI11SW6_-yGWBZC5mg/zh-cn_image_0000002829706439.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=876F7CF689879D2C94D4C394B5FD69E4E65D9C95D0ABAA5136C6DFBACA1CB4D4)

```TypeScript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/5qpHV9gPQgeElJDgb2BVQw/zh-cn_image_0000002829746383.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=62E11C3EA47CAE01CC75EAFA0D8D9719B7015D63F8E5AD9026703AE17EDB39A2)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/LH-WKG9rQ1OOIIriLUQRig/zh-cn_image_0000002801306526.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=0715B15C508B97EF8F91682926B8655B42E510DAE55BD203F36E9C28AF22CD45)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/COVzcoHmQrihMksqQK_RAw/zh-cn_image_0000002801146584.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E68F9ACC84EC4E821B869A836A820C11E47911E7BC53C2FAD28992EFDFEFADD)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/QkFtVqtXQm2_S_8gs-jmfg/zh-cn_image_0000002829706441.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CD900ECD3ACFAFD9EAAD706E27240F0085E76FC7D5F278DACA276D1FE386F41)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/cWXzfeuiRP6lZX9r5TZPzw/zh-cn_image_0000002829746385.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=D330FA508C3541026EA39D7A261D441A60899F50D5E911643CB3827C1C9CAD4F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/NJRxzpAJQ66Zz5etJPg7ow/zh-cn_image_0000002801306528.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1A0124BAE0BC38A5761B4AB06576321690F4A568BCED2911532D2DE447B2DBF)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/BBVogtexT669D39oXriffw/zh-cn_image_0000002801146586.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A8273BAEAE42028BCD075A76F64E7DFB8186C41AC1352EFB64A6D254D6A9EEF)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/zAx7v6fbRayuEAqATJEB9g/zh-cn_image_0000002829706443.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=C452EAF7C0990516E286A8E448446FB84C435D88AF5E5E440574089751F9EC70)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/pmBrhcIRR4mNiE3UPbNN8Q/zh-cn_image_0000002829746387.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=317B6410EF18463CA43C461331027CA549792175370B5A9C06E4EBD1D091A79D)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/-e-d9iq5QQCuLVlBiequFg/zh-cn_image_0000002801306530.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=111A72D44F8E5D70ACBE9B7532E29760F5C34694BE1B1A1586B269C11B5729B4)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/mDFWIM25RdO2IbNB_43pOw/zh-cn_image_0000002801146588.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=8611BCC03DE3878127DDAEE3ABC2811543053A20AC8B3E28E4406E44841796B9)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/2beXnWTsQ6WbkfQST25LEw/zh-cn_image_0000002829706445.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=67B536FA0B62E5609BB0E2C85E1DFF534F3239CC682E3103DA7903249D12CFE9)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/whGhQmUkR_Waf3csgf-0qg/zh-cn_image_0000002829746389.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDFEC44C621CF4C9DCDC4B4B4EE047906637C194D1DED53D2656E347469FE457)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/p4l8p_ibQLqaT2c-Ke2N7A/zh-cn_image_0000002801306532.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=331FC05288D0FC98D0DEB705677CB294EE698D7F04ECDD17043F8D9596B714DB)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/e3jCp6TkTOCVi6tqQSE-yA/zh-cn_image_0000002801146590.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9F30BA1433FB133BB5DA2BE849FB015B8B0A28B1A2FC0F23FF76A4255EC75DA)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#verticalalign)类型，水平方向取值为[HorizontalAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#horizontalalign)类型。

[alignSelf](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-flex-layout#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/nPV0hH09Tk-Zxu8qrL_sFg/zh-cn_image_0000002829706447.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=144E53125D82BF7724DC4C98ED6F4CA9B6082E6947847E362B4E680B9231BE14)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/AMeL8L1fSZWx2urWwRIbqg/zh-cn_image_0000002829746391.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=450892242357B7BC80BAF881FE361C3893504FF30293A337D98645F5820A1D9C)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/6F9_-26ISHuP41-HYJLfyg/zh-cn_image_0000002801306534.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=29C6D993EB401642FD06595826E28F7511915FBFCE9D3E5EE9CC90FA8E94713C)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/rNBiMk20TgWucciX0uB4OA/zh-cn_image_0000002801146592.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECC581C14CDAD1D21F2ADA75386043E7166BC8A43AC4B70BC85702CCF4D82CBB)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/BuZ4Ua3bTqSGgbDwRcbPfQ/zh-cn_image_0000002829706449.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=969055876E95E3894C0B8B85072FD6D424C1A4ED132F3D73680D77F5B25E2FBF)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/Nsa4HPkdTOWyErC57IF82g/zh-cn_image_0000002829746393.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=699A583FAF0DFF3E8989638B565634EFF7BE8420638084B9CA839C70F51C1196)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/kUU-kkWqSkCIlvSjURzYxA/zh-cn_image_0000002801306536.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=61861BA86A64C9B5AB2785D2DF473F4865986B22D696ECE47133EBDE6CFDAC29)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/YxEZx0CATmahltHHbjZDeA/zh-cn_image_0000002801146594.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B64B5176372B69202C81282E3A1C86247F6A1FAB443A5723725DD0066269CEA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/KT4GLvlbTFWZNBR4KZPqJQ/zh-cn_image_0000002829706451.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AA9B39D6B4E3200D3800A180A33C0A0DAFD8E81F951AA0A87875C788AC1CEB2)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/yizn6KTURcqu0Jb53Jr2TA/zh-cn_image_0000002829746395.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=B914E005BCF3F9E3D72A0423E85C447B1ED9FB32FB9D682F9E2606CB19FB5F15)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/b1EaowXfTIiutH_6fKK90A/zh-cn_image_0000002801306538.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA9840518905630EC7676AD57188A5888A8E1C19E344CD267B776815CAE5079C)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/vPodrGZKS1-ftZQzualOEw/zh-cn_image_0000002801146596.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=B205328C88235D7F0E00CBC802F0949994805E787498537638F179DC7B307F52)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/Xx8cuHNPQ8KmOMoG8PtyXQ/zh-cn_image_0000002829706453.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=042A13C950FAA20801DABFEFC0456A7A8EFAE1D062EE7B16E105723C0474A8E7)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/4AUHU31WS7u328CmDWbVDg/zh-cn_image_0000002829746397.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=1019BE210EB84545C3592C4224F19484934EE6D9DB6C3054A8828E7E6B725385)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/kuVW3qjqSeiGp-sjlq2ocw/zh-cn_image_0000002801306540.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=62B0530E159522A6D9044171C70B488AEEA4DA1996822ACC945E8F0B87BF41B8)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/6RDdYNTHTLemJIpVhM9vAA/zh-cn_image_0000002801146598.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=665675990C39D48153166A80C5BE10540FFAEC56498C24A3B90CF508641F35D3)

