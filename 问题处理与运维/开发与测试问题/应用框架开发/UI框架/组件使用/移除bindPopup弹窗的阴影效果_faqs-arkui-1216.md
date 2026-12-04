# 移除bindPopup弹窗的阴影效果

## 问题现象

如何移除bindPopup弹窗的阴影效果？

问题效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/LTR43xnqQImAgtowSmamfg/zh-cn_image_0000002628753486.png?HW-CC-KV=V1&HW-CC-Date=20261204T072916Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8EDFF9444BB80B6BF9ECA6B65CB73DB91F2A5A605EFF75DD0D1E16112786972 "点击放大")

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/-Cwda_2mSlyqkUptYr2hDQ/zh-cn_image_0000002658952799.png?HW-CC-KV=V1&HW-CC-Date=20261204T072916Z&HW-CC-Expire=31536000000&HW-CC-Sign=A31B2ED8FB355D1A30A57B88D4A89065497FDA7532E728335208A139D7941E9C "点击放大")

## 背景知识

* [ShadowOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#shadowoptions对象说明)：阴影属性集合，用于设置阴影的模糊半径、阴影的颜色、X轴和Y轴的偏移量。
* [阴影效果](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-shadow-effect)：阴影接口shadow可以为当前组件添加阴影效果。

## 解决方案

通过配置ShadowOptions实现阴影效果的灵活控制。在ShadowOptions模式中，当满足radius设置为0时，即可实现无阴影效果。

```screen
@Entry
@Component
struct PopupExample {
  @State customPopup: boolean = false;

  build() {
    Column({ space: 100 }) {
      Button('popup')
        .margin({ top: 50 })
        .onClick(() => {
          this.customPopup = !this.customPopup;
        })
        .bindPopup(this.customPopup, {
          message: 'this is a popup',
          arrowHeight: 20,
          arrowWidth: 20,
          radius: 20,
          shadow: {
            radius: 0
          },
        });
    }
    .width('100%');
  }
}
```

