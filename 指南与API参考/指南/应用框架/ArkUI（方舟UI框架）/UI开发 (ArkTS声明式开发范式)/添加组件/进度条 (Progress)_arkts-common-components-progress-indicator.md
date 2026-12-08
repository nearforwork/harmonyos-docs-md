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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/FpE5LSyAScySqF0SxpKIIQ/zh-cn_image_0000002801306800.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=769F9CAF34ED62F829767C33BC8FD219957DBBDE212139153ED3056807C804A8)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/7OrEn_usSv2zDT4xOa93ag/zh-cn_image_0000002801146856.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1AE5648C2EB8156F311FD29F6CD44F4028BFB5FA53A4816812EA1998B429D0B)
* 环形无刻度样式进度条

  ```TypeScript
  // 从左往右，1号环形进度条，默认前景色为蓝色渐变，默认strokeWidth进度条宽度为4.0vp
  Progress({ value: 40, total: 150, type: ProgressType.Ring }).width(100).height(100)
  // 从左往右，2号环形进度条
  Progress({ value: 40, total: 150, type: ProgressType.Ring }).width(100).height(100)
    .color(Color.Grey)    // 进度条前景色为灰色
    .style({ strokeWidth: 15})    // 设置strokeWidth进度条宽度为15vp
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/zq6AXwvaSU24eJC1Lkt8tg/zh-cn_image_0000002829706711.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B656E5ED4131F469F865A5069C174309058C15BB7A613B262EAD6692A7D7A37)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/euV2TRRfQdu2NK0yNK1pwg/zh-cn_image_0000002829746655.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=66A5236614E21B210E0E398B68F24EA3376D236A7EB598ECDEF752B130E70607)
* 圆形样式进度条

  ```TypeScript
  // 从左往右，1号圆形进度条，默认前景色为蓝色
  Progress({ value: 10, total: 150, type: ProgressType.Eclipse }).width(100).height(100)
  // 从左往右，2号圆形进度条，指定前景色为灰色
  Progress({ value: 20, total: 150, type: ProgressType.Eclipse }).color(Color.Grey).width(100).height(100)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/BJFSHEZuT--OtuxBxTXlEg/zh-cn_image_0000002801306802.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADF8785AD364FC2B015233912680D2649A009914CD5B24DA1C5331FC3D6B634D)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/0gvgbm2iQXS6kdULvD-QBQ/zh-cn_image_0000002801146858.png?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE869D8C36FC84F554D4B7AFD518E896D0C7512369C049650C38F3BFD013B49E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/F98ghEYCQrSBb2OQV0CNfg/zh-cn_image_0000002829706713.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060804Z&HW-CC-Expire=31536000000&HW-CC-Sign=07ABF4C469CF3A587DBC7D65365788D69A8EB8E54314907A95C07060AC0EAFF6)

