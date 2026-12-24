# 线性布局 (Row/Column)

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-row)和[Column](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。
> 说明
>
> 在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-optimization-guidance)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/CIZGyOcoR7C5UIrbQ2blGA/zh-cn_image_0000002812744484.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=65F00621FBD0B2682F27EADA08C8EE6C73CEBC27E7890B96DE289EA7B112CBF4)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/ApCuQ7EaR-OmX6ynSRCK8w/zh-cn_image_0000002840744329.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DF1AB68A9624A3CBE02C464ADBFC80B330B380C0296CDF0D5A07B5AEC3151DD)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/964l0aPCTC2pF2ewn7sutA/zh-cn_image_0000002840624335.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=66197830AE9EA2651F425053F54B2B6A1F7CB4A8689E76BD9855C0F2DF45A35A)

```TypeScript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/ZWuHbl0sTA2iUo9AKF7n0g/zh-cn_image_0000002812584484.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B930B414F2580ED656B1D6C6FF11E0C854F8D0FBDD4F128079D7E94583F82AD)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/eZJL6CJtQ6G8pqvVByBQJA/zh-cn_image_0000002812744486.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=45D0C0F2FE370E371E807FC658D7C2E36FA74AC61E29EB97FAE7BAA8BDB056D5)

```TypeScript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/tDwDaQZrSJSpVzgr47Qukg/zh-cn_image_0000002840744331.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CC9E9CF04E082AA86B48271282ABBD81418CFFD954F5484A3DB9CBA08577299)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/2ngtDyGRRsylZ77yBHA94w/zh-cn_image_0000002840624337.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=51E496FB03C1441063805EB940B840304AA41856E1C2ACB1D1DD12FA4CF1807D)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/aOlI7qVtR5qvnAx5Z1TfNQ/zh-cn_image_0000002812584486.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=15BB261C6F763C58955EF5EDF6F257A61F9D676FC2C7C46E7E052DC6E557A820)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/LzPqP92vR7ydkCyuTf0Vjw/zh-cn_image_0000002812744488.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE2C665A91F3F48EE5B351B0021F831DA24F00ECFAC2D6ABA40D93134E4A7073)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/FEfa5uioQP60HzCEc3qo4g/zh-cn_image_0000002840744333.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8EEF26D63AF835FF8248A04EC3239A7EAF6A1C755F99F82787F22863CC51675)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/BCZpgWBPSUOV1NhI8V_AxQ/zh-cn_image_0000002840624339.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=617B0BBF5743CFA7631216314325859659D5E84D0769EE55CDEFFA373FE5549F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/FqKICCNeSRqUwpbqtCjfJA/zh-cn_image_0000002812584488.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CCA8E1EC176E9AB1BDA76561FF40EEEDF528FEF2995A69156B38888FE7AA3D0)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/HnLVMJf3RwW2ZLOZNCHLEQ/zh-cn_image_0000002812744490.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C10F18410FF39FB877D432E8EAAE10E18A293A2E2C66449A1117FA325F3D1DD)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/2OiBtLniR6iRUydkEuAnxQ/zh-cn_image_0000002840744335.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=672E21F767D8569A1392F72C81222B3CAA2ABE177FE45D8249243AF15BEEBE77)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/e5blC6FqQVSRk63LJM4sQA/zh-cn_image_0000002840624341.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F0A85417ED5D114CB257025523875617C8579B6B31C93B1F38ACDF379DA6B3F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/Tnie_mE6TtuIR_zmBnwjTQ/zh-cn_image_0000002812584490.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FD10D81AAA50F8CACEBE545FBF19236EAF3A76C6CC850674A857F734AF90277)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/peRgc0OYQZGgnzM6ZL7PNQ/zh-cn_image_0000002812744492.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F4B55244E428100AD936ACC7309E75F1040E68A1FA6AD8532B2ADF7DB328DA3)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/jDXrMrNMQTuWjLReNkJABg/zh-cn_image_0000002840744337.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=D329757DE916D7A6F6D59CE2F73A4CD6551EAC701B80BA03CA1725CED5D9C0E1)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/TwvfJ96gQzKDueTM3KWD3g/zh-cn_image_0000002840624343.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=04D2734657B88B3CC0B88FD102413E9C3E080077F21EEE6A82DACEFFFFB550F4)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/tnl2k9qxSqyEi_DWo1HkRQ/zh-cn_image_0000002812584492.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EC66491919518083C1DA2291EA4BDCF8E24B74C7DFD0731639868050BC0A925)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#verticalalign)类型，水平方向取值为[HorizontalAlign](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums#horizontalalign)类型。

[alignSelf](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-flex-layout#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/fSwsvepLQKuQpD62Z3BxKA/zh-cn_image_0000002812744494.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=E48D2E863A751AA5AD5B7EC395A74335201D409BA7BAED705FBD2434BEF46D4C)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/jfAztmXKQxyoRo1dnu7AIQ/zh-cn_image_0000002840744339.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F375FD1DD6FCF3C8D62CE5A0D9672F387131614877D194C23B0619496D30A6E)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/1ALBMPvjQam-utiy86nYuw/zh-cn_image_0000002840624345.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=911C4633D40A2BEAA68AD542AD8EA01BD2643BC6F5B8AE3EA70CAB0D22F82DBA)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/Hjrw4-ydRBCwB1Ps7cdNdg/zh-cn_image_0000002812584494.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=036F6E5D2EB55774D606BB6F38119B38F6E4DB01F02C08F0E2B4A48BDAF44286)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/hSHbkszjSKSuen4MHW6f_w/zh-cn_image_0000002812744496.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=C72E9C5153C8F602D219A20C4CB71BA6331FDF4F4037C0B8D3E33319F0794CB9)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/OOcm8UkxSKWUKUaq3ediqA/zh-cn_image_0000002840744341.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC60B6E520DE989CAB875CE08AC5A28C239313F9A7A7A359C6F46CEF05EB728D)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/j6huTT1sSJSeRvSN7oaHxg/zh-cn_image_0000002840624347.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=469F4FF546B85D4C302639382CC7DF13091958153108C8D646C28F540E620CEE)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/y9Qdt5jXQhSy5wnLXLScFg/zh-cn_image_0000002812584496.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=AED273D86672AFE2F8C7E156CDB14AC11FCF49604AE3797A38FD2239AC0832F9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/3lTKHst3Rfe8TlFnYS4ucA/zh-cn_image_0000002812744498.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5F986FDC9001A6DCA73A432475166985AF0109F60AC0BA2F7CCB6A9EB9E866B)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/yOw0C6TaQsiD3fWfxxfAtw/zh-cn_image_0000002840744343.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0379CBEA8BD175E6B317C34605F2FE7CCA90791A72E52B295E2B6322179C536)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/mBXGyT7vSeGeTypsbUZOVA/zh-cn_image_0000002840624349.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AFE1D2C7BD08614E2298184EE83B25CA3B0548AAD286EE1CBB724CFD4FD6AD7)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/pJgIf_TMSXSwwGRj_awrNw/zh-cn_image_0000002812584498.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=887E6298AA0D3DD74338A7BED3080ADEF6F839E878F12A6EBF240C7D2F8ECA6D)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/yIplZDEUQU29ymItMOqGDQ/zh-cn_image_0000002812744500.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3E448D49422E197B1884CCAD88252F16F28F4D5CCA4B06D8A6A37B93A9644A3)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/WUPnMm0QScq57Z1Pl-VGwA/zh-cn_image_0000002840744345.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=9842B87CA5B56E7ACB26781284F6CB31B5A2993C0ADF4EF8BC93328701C23AF7)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/2KGtnoGXRWOTVCJBau3I1w/zh-cn_image_0000002840624351.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C9F14D3E02BFD98D9D9618BA6E96501612B91D6624FDEA5D57F2E26F100068)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/UVVa-qoRTcKHPJ8_xo7J6A/zh-cn_image_0000002812584500.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=C421FC8B1703D94D5F49CACEE068E67D3A4E782717550AFE6A0FF87A88DD261D)

