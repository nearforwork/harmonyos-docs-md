# Column宽高自适应背景图片大小

## 问题现象

给Column设置一张背景图片，如何做到Column宽高自适应背景图片大小？即图片有多大，Column就有多大。

## 背景知识

* [Column](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-column)是一种线性布局组件，容器内子元素按照垂直方向排列。
* [Stack](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-stack)是层叠布局组件，提供元素可以重叠的布局。
* Image的[fitOriginalSize](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#fitoriginalsize)属性用于设置图片的显示尺寸是否跟随图源尺寸。

## 解决方案

1. 在需要设置背景图片的Column中使用层叠布局组件Stack。
2. 在Stack中使用Image作为背景图片，并将Image的fitOriginalSize属性设置为true。

完整示例参考如下：

```ts
@Entry
@Component
struct ColumnLayout {
  build() {
    Column() {
      Column() {
        Stack() {
          Image($r('app.media.startIcon'))
            .fitOriginalSize(true);
        };
      };
    }.height('100%').width('100%');
  }
}
```

在IDE中查看ArkUI Inspector预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/0kD2Mpk5RdqZrBMO4EqYKA/zh-cn_image_0000002658835381.png?HW-CC-KV=V1&HW-CC-Date=20261225T062442Z&HW-CC-Expire=31536000000&HW-CC-Sign=D31362A69D04D16CE81152CCEF5E2C3272711143614E549BF72E278ABEC2C348 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/3Y_cbYR0S0KcERprQr1wlQ/zh-cn_image_0000002628756018.png?HW-CC-KV=V1&HW-CC-Date=20261225T062442Z&HW-CC-Expire=31536000000&HW-CC-Sign=40ECE453DD6B2BDD943FE2CBA844A53F64E10BDAD06A8888CB70FF52924E4A38 "点击放大")

