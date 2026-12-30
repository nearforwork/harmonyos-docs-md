# 如何控制音量条的位置或显隐

## 问题现象

是否有控制系统音量进度条的位置或者显示隐藏的API？

#### 效果预览

正常显示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/5DE5k66TRiqsOCRCuORMjA/zh-cn_image_0000002658792009.png?HW-CC-KV=V1&HW-CC-Date=20261230T011921Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F49CF67D50488518C8B6484668E59714FB5957D9003AA62BA94779C2AD95AE7 "点击放大")

使用Position属性隐藏后：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/hNznD7vMRiWh6HrNwaS5aQ/zh-cn_image_0000002628552632.png?HW-CC-KV=V1&HW-CC-Date=20261230T011921Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF924663D7CE1A72D4A2C8F7CC4EED65D387CB14E0B7420181A64FBB9135E507 "点击放大")

## 背景知识

应用无法直接调节系统音量，可以通过[系统音量面板](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-multimedia-avvolumepanel)，让用户通过界面操作来调节音量。当用户通过应用内音量面板调节音量时，系统会展示音量提示界面，显性地提示用户系统音量发生改变。

## 解决方案

目前没有控制系统音量进度条位置或显隐的API，可以给页面增加[音量面板组件](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-multimedia-avvolumepanel)并使用[Position](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-types#position)属性将面板移出屏幕外，以实现系统音量进度条和音量面板的隐藏效果。

```ts
import { AVVolumePanel } from '@kit.AudioKit';

@Entry
@Component
struct AVVolumePanelPage {
  @State volume: number = 0;

  build() {
    Row() {
      Column() {
        AVVolumePanel({
          volumeLevel: this.volume,
          volumeParameter: {
            position: {
              x: -100,
              y: -200
            }
          }
        })
      }
    }.width('50%').height('50%')
  }
}
```

