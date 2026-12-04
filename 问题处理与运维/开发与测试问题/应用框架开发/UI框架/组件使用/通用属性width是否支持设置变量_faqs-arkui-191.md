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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/jFnZMQuqTzSWMIxcNk5gPg/zh-cn_image_0000002624635822.png?HW-CC-KV=V1&HW-CC-Date=20261204T072910Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5D8DA4F79E3020D9F07842C85FE35BFB667021F7B8833103632D2672099E800 "点击放大")

