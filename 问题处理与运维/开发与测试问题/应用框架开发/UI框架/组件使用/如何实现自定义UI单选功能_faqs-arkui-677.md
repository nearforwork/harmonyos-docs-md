# 如何实现自定义UI单选功能

## 问题现象

实现一个单选组件，要求：①绘制指示图标，②选中项需显示高亮状态。

效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/9lkOj7Z2SAWVcxQSX7dVhQ/zh-cn_image_0000002658914057.png?HW-CC-KV=V1&HW-CC-Date=20261216T093742Z&HW-CC-Expire=31536000000&HW-CC-Sign=08DE7B61535C8A3AB7F1315AA6337D5DD037835CCA7DFA3186C700790DC2689B)

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/I2e03u2xTxW8c6-kn4795g/zh-cn_image_0000002658794107.gif?HW-CC-KV=V1&HW-CC-Date=20261216T093742Z&HW-CC-Expire=31536000000&HW-CC-Sign=501E077D2A475D24D7568B1D947671D3C7CD7C3DE0B67B7F2C3F19B8C8F832A6 "点击放大")

## 背景知识

* [Polygon](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-drawing-components-polygon)：多边形绘制组件。
* [Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-service-widget-container-stack)：堆叠容器，子组件按照顺序依次入栈，后一个子组件覆盖前一个子组件。

## 解决方案

采用Stack容器实现层叠布局，通过@State变量控制Polygon绘制的三角形指示图标显示与隐藏状态，结合条件渲染，实现选中时的高亮切换效果。

```ts
@Entry
@Component
struct RadioPage {
  @State select: string = 'SELECT_OPTION_1'; // SELECT_OPTION_1为选项一，SELECT_OPTION_2为选项二

  @Builder
  commonUI(selectValue:string,imageUrl:string,context:string) {
    Stack() {
      Row() {
        Image($r(imageUrl))
          .width(40)
          .height(40)
        Text(context)
      }
      .width(150)
      .padding(5)
      .borderRadius(5)
      .border({ width: 1, color: this.select === selectValue ? '#ff5892de' : '#ffc4cac7' }) //根据select变量判断选中的border颜色
      .backgroundColor(this.select === selectValue? '#ff5892de' : '#ffc4cac7') //根据select变量判断选中的backgroundColor颜色
      .justifyContent(FlexAlign.Center)

      if (this.select === selectValue) {
      // 三角形指示图标
        Polygon({ width: 20, height: 20 })
          .points([[10, 10], [15, 0], [20, 10]])
          .fill('#ff5892de')
          .position({ top: -10, left: 10 })
      }
    }
    .onClick(() => {
      this.select = selectValue;
    })
  }

  build() {
    Column() {
      Flex({ justifyContent: FlexAlign.SpaceBetween }) {
      // 选项一
        this.commonUI('SELECT_OPTION_1','app.media.startIcon','选项一');
     // 选项二
        this.commonUI('SELECT_OPTION_2','app.media.startIcon','选项二');
      }
      .padding(10)
      .height(100)
      .width('100%')
    }
  }
}
```

