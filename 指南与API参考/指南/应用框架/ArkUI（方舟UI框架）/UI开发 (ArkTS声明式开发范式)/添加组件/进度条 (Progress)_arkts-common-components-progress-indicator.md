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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/9YSN6TY0RPiONGqGhs7QBw/zh-cn_image_0000002810363608.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17E021DEF2A3FBC2D7231EE8305508383B0E77942871DEDB6B3BB6804B57912)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/GsTZf7KFT56q_FCJ0_HdyQ/zh-cn_image_0000002838523507.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DFDA5574467CDA21F09D4C5566E7AAC017E839F92B3BAFF041750C715EAD5A2)
* 环形无刻度样式进度条

  ```TypeScript
  // 从左往右，1号环形进度条，默认前景色为蓝色渐变，默认strokeWidth进度条宽度为4.0vp
  Progress({ value: 40, total: 150, type: ProgressType.Ring }).width(100).height(100)
  // 从左往右，2号环形进度条
  Progress({ value: 40, total: 150, type: ProgressType.Ring }).width(100).height(100)
    .color(Color.Grey)    // 进度条前景色为灰色
    .style({ strokeWidth: 15})    // 设置strokeWidth进度条宽度为15vp
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/gStSwxpaTKShGHIBN0ae2g/zh-cn_image_0000002810523604.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=25028470C4DAF1358A1201CB6499D423B6A623BED0172B43D750ECFF75498271)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/DElpDj8PQweEY-r_DeEqzw/zh-cn_image_0000002838483537.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAC254BCCB7627D68981748D75D8F9453CAAE76DDC5D3D322896EF0113C0AC94)
* 圆形样式进度条

  ```TypeScript
  // 从左往右，1号圆形进度条，默认前景色为蓝色
  Progress({ value: 10, total: 150, type: ProgressType.Eclipse }).width(100).height(100)
  // 从左往右，2号圆形进度条，指定前景色为灰色
  Progress({ value: 20, total: 150, type: ProgressType.Eclipse }).color(Color.Grey).width(100).height(100)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/nDgNgm_PT8-hy1gIa8JHYQ/zh-cn_image_0000002810363610.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B072B927B53280F67F4D935E06ADD5E80CCC4EB11AFF050A113AF9EACCC4D40)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/g-CgF3xGRcij9L4K2UbJ8w/zh-cn_image_0000002838523509.png?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEFD9F371C3507CF9F8CD69473D5642D83FC77FCB8F93A198A8175DEB39B114E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/UBuLW1e5Qdi1hlURoUH1Dg/zh-cn_image_0000002810523606.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083434Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7EE21BC78295FB9F8C7C9742CB249AE59FCD9A16E0AB30918C18BD021A0B0F9)

