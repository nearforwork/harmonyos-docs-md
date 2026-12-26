# 弹性布局 (Flex)

## 概述

弹性布局（[Flex](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex)）提供更加有效的方式对容器中的子元素进行排列、对齐和分配剩余空间。常用于页面头部导航栏的均匀分布、页面框架的搭建、多行数据的排列等。

容器默认存在主轴与交叉轴，子元素默认沿主轴排列，子元素在主轴方向的尺寸称为主轴尺寸，在交叉轴方向的尺寸称为交叉轴尺寸。

**图1** 主轴为水平方向的Flex容器示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/2F271nwOQVGr_z715cpV2g/zh-cn_image_0000002843857229.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2ACD3770F22A6EE476A5F8D12CBD4D4AD58FBEC267697C9FCD0AB4162A31D9D)

## 基本概念

* 主轴：Flex组件布局方向的轴线，子元素默认沿着主轴排列。主轴开始的位置称为主轴起始点，结束位置称为主轴结束点。

* 交叉轴：垂直于主轴方向的轴线。交叉轴开始的位置称为交叉轴起始点，结束位置称为交叉轴结束点。

## 布局方向

在弹性布局中，容器的子元素可以按照任意方向排列。通过设置[FlexOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex#flexoptions对象说明)的参数direction，可以决定主轴的方向，从而控制子元素的排列方向。

**图2** 弹性布局方向图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/g86xGjBYRjmxHU_-kKUtiw/zh-cn_image_0000002843777247.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A681E982AB49EB371BDC091A0AAB99E976A4441337BAF7D669687B57FEE6B27)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/6wj-WyAzREmZEpNmZWuqgw/zh-cn_image_0000002815737458.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C3F6038BBC4FB512CA2DFE61778D45A935D12908AFAE75DF3E9CB928B2D876C)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/xq13h4MPSoSGiQPs1QfJfA/zh-cn_image_0000002815577488.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE3137CFC15FC55734481C9429AA3FE42C8314D8D4A69EBB6CBE774D75964775)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/gTarmG63T_WRp8omj4T32Q/zh-cn_image_0000002843857231.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=E768464A553D709ABBCCA9B8B473D16439B4E45675CF89BBF1E081FF4DD51ED2)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/oChIgY9_SXa47gQ_KlUNqw/zh-cn_image_0000002843777249.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=3471E8221A5EFDF3D9C725BE08FB41834657FA02D7B6C3F1DB52092FB442765D)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/aQwUojQUT_yBjUhCewuWPg/zh-cn_image_0000002815737460.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=686646855A509AF94937A0DAB661B5693C39478857D61C23BA57E0F61A2DED89)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/tmGO6C4bQdOa9TP4L2fH-Q/zh-cn_image_0000002815577490.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=312C0D2A962882DA5095CBB6E36896740A400A0BC025C1957D163D74DF0CC842)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/9mVHcqtRSveCr6zRPWFZVQ/zh-cn_image_0000002843857233.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=C17555EA27CF695F7F981F637C868CC3780DF0248BBC869AD0A5915B07A8904F)

## 主轴对齐方式

通过[justifyContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex#flexoptions对象说明)参数设置子元素在主轴方向的对齐方式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/DjySu4dJRyCRxOkG40FT6w/zh-cn_image_0000002843777251.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=58250CC8051742D13310C31C87C20ABCD6F859A145384F7816CB1F07BBBC228A)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/7LLysCMZSUmQB-lqQaQb4w/zh-cn_image_0000002815737462.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8F151103820516B8CF120820FF08730E4F3299065BAD1E291007313E89B9BBA)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/Y7VR3ihkREyM58f6zDTjCQ/zh-cn_image_0000002815577492.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=576A64BCC179C064F40ACAF5A7ADC7CCEE18AA7F9B8FF07BCB053661698F5172)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/T5BpjkmPRxe5U92aTalkQA/zh-cn_image_0000002843857235.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=D89503B9C3E775EAECD27AEDB52B7546BBAFDD8924F1A842C171E1951944A905)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/HHE6yoQfR-22MI82QAc-YQ/zh-cn_image_0000002843777253.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E0598909F4C004694C43F57E6FBD2534A665D0E45C5C7E4BF9318096946FEA3)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/9ZZmrGksT4mLWjc3InL2lw/zh-cn_image_0000002815737464.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=C07881EA78211A62E893A56FD64F2A3D8742355A19EF4E5F57A99FF50E4B3605)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/QnPz1_IcQwaVGXN3CiCMxA/zh-cn_image_0000002815577494.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=172EBE03558050C300008F750297697B4A5EFCC14F489508992D80EA3DF414C4)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/JKcBjBO_Ryel6-a9bIOKrQ/zh-cn_image_0000002843857237.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=E46DDFE156EE3FB4B78F3AF6D3932744F0CDD922F67B3ED4FED25D5969643953)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/754M3pXcQN6Z9s6pXI8R2A/zh-cn_image_0000002843777255.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=690081E374420117151EB9A557A9E12FA851FB8BA0092ADC8D7A4B092DB5ECD2)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/e9nS0SmARViIpUnWwyyynA/zh-cn_image_0000002815737466.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=A66436605FD5E19278870FCE1967F0AE3295FE905627426DB7268D6C10DC83FF)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ik9wpTX_TGuZGJ30bjutfw/zh-cn_image_0000002815577496.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FDD154F971DBB01AE90C0924384AB7186B46BD80A4696DDB9B3E28AC0EBF5F7)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/YzxFaD4VQFS8pb_2Td-tvQ/zh-cn_image_0000002843857239.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEAD357CC2DAC6F7E6E4A2308DD17D7F4C46016CBBFFAEA0A842E779E4E8DB6E)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/Be2ZM0ovSWiKspjO_4QA-Q/zh-cn_image_0000002843777257.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9EA185DF6EB87E209CB2E2E237F1F2D39FE2173A63B09C78CA17D9DFA1E4C9A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/lwXJgmK8QkOIiQwaoT3rrA/zh-cn_image_0000002815737468.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=603F9B0B721C0B93C10FA8A8D8E9A30D71E1925914A45A75C4915B24B345A5CB)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/lGiAlOFgR-WUqYZKXguwvg/zh-cn_image_0000002815577498.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=34971FA237695BD51F5F5F1AC8E2642A49017B83DDC3D4772D881699707508CD)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/_p8LkDseRKy6oM-VDt3-Xw/zh-cn_image_0000002843857241.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=423CEFAAD4221A5B384B7D0D9E527ADD3EE8D5872DD07CB442CF1D4FD2293494)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/hSpt1IRuRxeUs4zKr2fixg/zh-cn_image_0000002843777259.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED2267A79DD282D2D42580F5B3D0861A66E34BDF82D228E860261894F7634D71)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/zDP-ivWMSWylpkQLZiQJ6w/zh-cn_image_0000002815737470.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF15C666E4D7EE5F60BCA65D69586EBB98B1F99D8A336AFB5C0CD9F63D9B2963)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/aniz2LukRiy3E356PUot6g/zh-cn_image_0000002815577500.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5B6C13016008DD8DC091D7379DB70B884CE335123704518B4500BE5E6430F49)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/HWhzeDKQQ_S_8o5xCFsKHg/zh-cn_image_0000002843857243.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAE6D242DC6E465866D0E1AC862EC0BDF387B20BEE1BD72F08585D6A32D41E87)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/1iCFq3cqSI6zvXNoghvt4A/zh-cn_image_0000002843777261.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD77EBC803FEC0521AABEACC58AF48AB0FEC674CC563AE17A1105DA643B76C78)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/tbhwA5csRCuTu6UBE-2e6g/zh-cn_image_0000002815737472.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=A83C12162C5A05FD2A4CADF67B55103BF7D200B3F6DBA37A52FCA193FA0A6A93)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/TSIz1UgBS6u58Nrh62xmZw/zh-cn_image_0000002815577502.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE76EA4F0BC1BDF952227D9EE329AFB9EF9AF185232565998DB5ECDB75DE3B97)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/Umhd0AnPTwe1ImK9obHoxA/zh-cn_image_0000002843857245.png?HW-CC-KV=V1&HW-CC-Date=20261225T101715Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F76F6CC8D3C3B9D037E73199D36750D0E036C3FE75BB4E0CECF5973667001B2)

