# 通用属性width是否支持设置变量

通用属性width支持设置变量。

```screen
@Entry
@Component
struct Page1 {
  @State message: string = 'Hello';
  @State widthNum: number = 300;

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
          .width(this.widthNum)
          .backgroundColor(Color.Blue)
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

效果如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/jFnZMQuqTzSWMIxcNk5gPg/zh-cn_image_0000002624635822.png?HW-CC-KV=V1&HW-CC-Date=20261224T071141Z&HW-CC-Expire=31536000000&HW-CC-Sign=84A30833078B1BB2C05C1F138EC99BF494BEFA7D35836FF315DF25EB7C8D85D4 "点击放大")

