# 组件外层加了Navigation后，该组件的高度不能达到整个屏幕高度

## 问题现象

RelativeContainer组件外层添加了Navigation后，该组件的高度不能达到整个屏幕高度。如何将Image组件放到整个手机屏幕最下方？

问题代码示例参考如下：

```screen
@Entry
@Component
struct PrivatePage34 {
  build() {
    Navigation() {
      RelativeContainer() {
        Row() {
          Image($r('app.media.app_icon'))
            .width('90%')
            .height(200);
        }
        .padding({ top: 20 })
        .justifyContent(FlexAlign.Center)
        .width('100%');
      }
      .height('100%')
      .width('100%')
      .backgroundColor('#ffeceeef');
    }
    .backgroundColor('#DFE1E3');
  }
}
```

问题效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/Uh3Xgi82RpWg4SRYCmZdRA/zh-cn_image_0000002658835379.png?HW-CC-KV=V1&HW-CC-Date=20261216T093740Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BE3CDFFF8E0ABD53BB7533ED4B13D69823D42E50BF494901604832AF52F03BA "点击放大")

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/YlnTNYhjQpmRpeNh5i6rkQ/zh-cn_image_0000002628756014.png?HW-CC-KV=V1&HW-CC-Date=20261216T093740Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D1B3DD4B2AB7EC971ED5F56241E3DD4323E9626AC0824737AA44884E5707F7 "点击放大")

## 背景知识

[hideTitleBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#hidetitlebar)：设置是否隐藏标题栏，默认值：false。

## 解决方案

Navigation组件是路由导航的根视图容器，一般作为页面的根容器使用，其内部默认包含了标题栏、内容区和工具栏。RelativeContainer组件是在内容区的，因此达不到屏幕高度。需要先将默认显示的标题等隐藏，然后进行页面布局。

```screen
@Entry
@Component
struct PrivatePage {
  build() {
    Navigation() {
      RelativeContainer() {
        Row() {
          Image($r('app.media.startIcon'))// 根据实际情况添加图片
            .width('90%')
            .height(200);
        }
        .padding({ top: 20 })
        .justifyContent(FlexAlign.Center)
        // 设置对齐规则
        .alignRules({
          left: { anchor: '__container__', align: HorizontalAlign.Start },
          right: { anchor: '__container__', align: HorizontalAlign.End },
          bottom: { anchor: '__container__', align: VerticalAlign.Bottom }
        });
      }
      .backgroundColor('#ffeceeef');
    }
    .hideTitleBar(true)
    .backgroundColor('#DFE1E3');
  }
}
```

