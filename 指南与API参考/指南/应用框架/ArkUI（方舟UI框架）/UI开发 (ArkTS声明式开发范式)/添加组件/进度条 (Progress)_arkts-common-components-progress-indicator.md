# 进度条 (Progress)

Progress是进度条显示组件，显示内容通常为目标操作的当前进度。具体用法请参考[Progress](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-progress)。

## 创建进度条

Progress通过调用接口来创建，接口调用方式如下：

```ts
Progress(options: {value: number, total?: number, type?: ProgressType})
```

其中，value用于设置当前进度值，total用于设置进度总长度，type用于设置Progress样式。

```TypeScript
Progress({ value: 24, total: 100, type: ProgressType.Linear }) // 创建一个进度总长为100，当前进度值为24的线性进度条
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/qHP05u-rSVCcXP23pjzWtw/zh-cn_image_0000002840624607.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA38AF5F5A0C9AD58C90782513B801A3EFF5F93FED7DDC33B6FE43197F342ADA)

## 设置进度条样式

Progress有5种可选类型，通过[ProgressType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-progress#progresstype8枚举说明)可以设置进度条样式。ProgressType类型包括：ProgressType.Linear（线性样式）、 ProgressType.Ring（环形无刻度样式）、ProgressType.ScaleRing（环形有刻度样式）、ProgressType.Eclipse（圆形样式）和ProgressType.Capsule（胶囊样式）。

* 线性样式进度条（默认类型）

  > 说明
  >
  > 从API version 9开始，组件高度大于宽度时，自适应垂直显示；组件高度等于宽度时，保持水平显示。

  ```TypeScript
  Progress({ value: 20, total: 100, type: ProgressType.Linear }).width(200).height(50)
  Progress({ value: 20, total: 100, type: ProgressType.Linear }).width(50).height(200)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/Oe6vOO9NSkyJhOZPXzpcSQ/zh-cn_image_0000002812584756.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=E092369C32BF4F1E5F5C907A6CE218BF10577549E39EB5252E8F24234BE5623E)
* 环形无刻度样式进度条

  ```TypeScript
  // 从左往右，1号环形进度条，默认前景色为蓝色渐变，默认strokeWidth进度条宽度为4.0vp
  Progress({ value: 40, total: 150, type: ProgressType.Ring }).width(100).height(100)
  // 从左往右，2号环形进度条
  Progress({ value: 40, total: 150, type: ProgressType.Ring }).width(100).height(100)
    .color(Color.Grey)    // 进度条前景色为灰色
    .style({ strokeWidth: 15})    // 设置strokeWidth进度条宽度为15vp
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/cZgm2SJaR9m8I5lxwJk5bw/zh-cn_image_0000002812744758.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E38A8CCF010C6F06A296EFB8CADDE5B76051860FB03A15224CF064551A34FFB)
* 环形有刻度样式进度条

  ```TypeScript
  Progress({ value: 20, total: 150, type: ProgressType.ScaleRing }).width(100).height(100)
    .backgroundColor(Color.Black)
    .style({ scaleCount: 20, scaleWidth: 5 })    // 设置环形有刻度进度条总刻度数为20，刻度宽度为5vp
  Progress({ value: 20, total: 150, type: ProgressType.ScaleRing }).width(100).height(100)
    .backgroundColor(Color.Black)
    .style({ strokeWidth: 15, scaleCount: 20, scaleWidth: 5 })    // 设置环形有刻度进度条宽度15vp，总刻度数为20，刻度宽度为5vp
  Progress({ value: 20, total: 150, type: ProgressType.ScaleRing }).width(100).height(100)
    .backgroundColor(Color.Black)
    .style({ strokeWidth: 15, scaleCount: 20, scaleWidth: 3 })    // 设置环形有刻度进度条宽度15vp，总刻度数为20，刻度宽度为3vp
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/t-642c2UR3GF6xLt52e83w/zh-cn_image_0000002840744603.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=907BF6EA818C32915AFBACAEEF864F8E6EB61F6ECB9D181F48955BFCFCC0E7D0)
* 圆形样式进度条

  ```TypeScript
  // 从左往右，1号圆形进度条，默认前景色为蓝色
  Progress({ value: 10, total: 150, type: ProgressType.Eclipse }).width(100).height(100)
  // 从左往右，2号圆形进度条，指定前景色为灰色
  Progress({ value: 20, total: 150, type: ProgressType.Eclipse }).color(Color.Grey).width(100).height(100)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/Wh55BCCiSLuf0KvA9HkadQ/zh-cn_image_0000002840624609.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FCBEFA1680D0F814DE4C1BA2860C3B79820F4757020A322C1E9D75CF76C3CD1)
* 胶囊样式进度条

  > 说明
  > * 头尾两端圆弧处的进度展示效果与ProgressType.Eclipse样式一致。
  >
  > * 中段处的进度展示效果为矩形状长条，与ProgressType.Linear线性样式相似。
  >
  > * 组件高度大于宽度时，自适应垂直显示。

  ```TypeScript
  Progress({ value: 10, total: 150, type: ProgressType.Capsule }).width(100).height(50)
  Progress({ value: 20, total: 150, type: ProgressType.Capsule }).width(50).height(100).color(Color.Grey)
  Progress({ value: 50, total: 150, type: ProgressType.Capsule }).width(50).height(100).color(Color.Blue).backgroundColor(Color.Black)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/5TBwRNPORcueE8bF4px0gA/zh-cn_image_0000002812584758.png?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6527ADF2DD73D202CF85DCA47EB2EEC58146220624254826E84DF490FDC4A84)

## 场景示例

更新当前进度值，如应用安装进度条，可通过点击Button增加progressValue，value属性将progressValue设置给Progress组件，进度条组件即会触发刷新，更新当前进度。

```TypeScript
@Entry
@Component
struct ProgressCase1 {
  @State progressValue: number = 0;    // 设置进度条初始值为0
  build() {
    Column() {
      Column() {
        Progress({value:this.progressValue, total:100, type:ProgressType.Capsule}).width(200).height(50)
        Row().width('100%').height(5)
        // 请将$r('app.string.progress_add')替换为实际资源文件，在本示例中该资源文件的value值为"进度条+5"
        Button($r('app.string.progress_add'))
          .onClick(()=>{
            this.progressValue += 5;
            if (this.progressValue > 100){
              this.progressValue = 0;
            }
          })
      }
    }.width('100%').height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/Tyhe8ok-RVq2PKnPgNpDJw/zh-cn_image_0000002812744760.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2DEBB6B5585597E07DDE206BBD07F0A1B69D1C14E217B8B00A62091015C795B)

