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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/jFnZMQuqTzSWMIxcNk5gPg/zh-cn_image_0000002624635822.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=69347913C6A78481C2971AF9B340CE30325A586C4995A9526C70359B5125B1A5 "点击放大")

