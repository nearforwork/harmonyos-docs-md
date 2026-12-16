# 自定义组件添加链式调用导致布局异常

## 问题现象

在使用自定义组件时，发现设置背景色的自定义组件与无背景色的自定义组件在布局定位上存在偏差，导致组件显示位置不一致。

问题代码示例参考如下：

```screen
@Entry
@Component
struct Index {
  build() {
    Stack({ alignContent: Alignment.Center }) {
      ChildComponent({
        x: 0,
        y: 0,
        pointColor: '#0A59F7'
      })
        .backgroundColor('#c7c7cc');// 是否设置背景色
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#eeee')
    .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM]);
  }
}

@Component
struct ChildComponent {
  @Prop x: number;
  @Prop y: number;
  @Prop pointColor: string;

  build() {
    Stack({ alignContent: Alignment.Center }) {
      Circle()
        .width(100)
        .height(100)
        .fill(this.pointColor);
    }
    .width(100)
    .height(100)
    .position({ x: this.x, y: this.y });
  }
}
```

添加背景色：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/1ycJEfRhRDyd2o_2rNdkug/zh-cn_image_0000002658929085.png?HW-CC-KV=V1&HW-CC-Date=20261216T093745Z&HW-CC-Expire=31536000000&HW-CC-Sign=594C2EC394779FC99A203DAE8FEE16D773D9AC5045011928453BAC2B6111920C "点击放大")

不添加背景色：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/NsZLT4yDSQiOJSBHUMeAvA/zh-cn_image_0000002658809135.png?HW-CC-KV=V1&HW-CC-Date=20261216T093745Z&HW-CC-Expire=31536000000&HW-CC-Sign=D737E67548DCF6CAD586405AA7A7C29FFDCD0F769800B679AA4F6F216A3F3F40 "点击放大")

## 背景知识

ArkUI给[自定义组件设置样式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-create-custom-components#自定义组件通用样式)时，相当于给ChildComponent套了一个不可见的容器组件，这些样式是设置在容器组件上，而非直接设置给ChildComponent的Stack组件。

## 问题定位

打开DevEco Studio中的ArkUI Inspector工具，对比设置背景色与无背景色的自定义子组件的节点树。发现设置背景色的自定义子组件外层嵌套了一层容器组件。左图设置背景色，右图无背景色。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/C0UdZwuoQmuPmpwFZWyE-w/zh-cn_image_0000002628569774.png?HW-CC-KV=V1&HW-CC-Date=20261216T093745Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2949EB7CA5B89660BC30F127F92D9F357244DE0C1967492D4890C9F9194D2D4 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/MaSWuKhUQ9eQBN14Gap5Hg/zh-cn_image_0000002628409870.png?HW-CC-KV=V1&HW-CC-Date=20261216T093745Z&HW-CC-Expire=31536000000&HW-CC-Sign=143E2C7BAFF64C026ED30841EB5A4C898128550E5BF0CFA6B6C51A47B0DD7BEE "点击放大")

## 分析结论

ArkUI给自定义组件设置样式时，会给子组件嵌套一个不可见的容器组件，这些样式是设置在容器组件上，导致自定义组件在布局定位上存在偏差。

## 修改建议

将width和height设置为auto表示尺寸会自动适应子组件。建议将自定义组件的宽高设置为auto，以实现灵活的自适应布局。若需要给自定义组件设置背景色，建议在封装自定义组件时添加背景色，使背景色跟随子组件。

```screen
@Entry
@Component
struct CustomCompLayoutStyle {
  build() {
    Stack({ alignContent: Alignment.Center }) {
      ChildComponent({
        x: 0,
        y: 0,
        pointColor: '#0A59F7',
        bgcolor: '#c7c7cc' //建议在封装自定义组件时设置背景色
      })
        .height('auto')
        .width('auto');
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F1F3F5')
    .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM]);
  }
}

@Component
struct ChildComponent {
  @Prop x: number;
  @Prop y: number;
  @Prop w: number = 100;
  @Prop h: number = 100;
  @Prop pointColor: string;
  @Prop bgcolor: ResourceColor = Color.Transparent;

  build() {
    Stack({ alignContent: Alignment.Center }) {
      Circle()
        .width(this.w)
        .height(this.h)
        .fill(this.pointColor);
    }
    .width(this.w)
    .height(this.h)
    .position({ x: this.x, y: this.y })
    .backgroundColor(this.bgcolor); //封装组件时添加背景色
  }
}
```

