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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/tw1_IdT3S6m-iucZW9E8jA/zh-cn_image_0000002798151378.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A6FB23EC79218E23CA9A4A49F3EAA1784220C54E51A6F9F4571C768C3C63E14)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/_YMu6-dfQg-t7rb6KdVxsQ/zh-cn_image_0000002797991448.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6012382EC52DDF447D8DB2498932CBC6075E3900C8650CCD6CD4A23EC6A2D6B4)
* 环形无刻度样式进度条

  ```TypeScript
  // 从左往右，1号环形进度条，默认前景色为蓝色渐变，默认strokeWidth进度条宽度为4.0vp
  Progress({ value: 40, total: 150, type: ProgressType.Ring }).width(100).height(100)
  // 从左往右，2号环形进度条
  Progress({ value: 40, total: 150, type: ProgressType.Ring }).width(100).height(100)
    .color(Color.Grey)    // 进度条前景色为灰色
    .style({ strokeWidth: 15})    // 设置strokeWidth进度条宽度为15vp
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/UYJhSojpTf-636RT9y61jg/zh-cn_image_0000002826631319.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AF741450B70ACB9E2568F047B66456E1305AED6F98D8592C3311D263699AB4D)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Zcad_kG_SmqTshZaF-OHNg/zh-cn_image_0000002826511375.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5601960FB9090F0C5EB62B84AD440E1C917781373BCECF40AA1D5D493A05520)
* 圆形样式进度条

  ```TypeScript
  // 从左往右，1号圆形进度条，默认前景色为蓝色
  Progress({ value: 10, total: 150, type: ProgressType.Eclipse }).width(100).height(100)
  // 从左往右，2号圆形进度条，指定前景色为灰色
  Progress({ value: 20, total: 150, type: ProgressType.Eclipse }).color(Color.Grey).width(100).height(100)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/AcbAhcQzQUusqV_jb8d4_g/zh-cn_image_0000002798151380.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB0F32B8EABDF38C235C621BEFC80F96BCCD99A211720CF95E6E4BE79243F9C3)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/W3mE8yDIQLCfV-AdQQzu5w/zh-cn_image_0000002797991450.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4D95346AF609C0182EE62F062033F3E1242296894BBAFCD4E781AB5D5A00E9A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/7TEwx8j4So2rT9CfhUtq9g/zh-cn_image_0000002826631321.gif?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=96874D645A8D0A0D750396246339ED57AD3D7B4EAC512F11876E8DB17A3033EF)

