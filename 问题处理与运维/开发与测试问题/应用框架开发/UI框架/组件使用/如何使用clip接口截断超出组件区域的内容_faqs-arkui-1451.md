# 如何使用clip接口截断超出组件区域的内容

## 问题现象

当设置AlbumPickerComponent组件高度为0时，为何会出现黑色区域？问题代码如下：

```ts
import {
  AlbumInfo, AlbumPickerComponent, AlbumPickerOptions, PickerColorMode
} from '@kit.MediaLibraryKit';

@Entry
@Component
struct ClipTheArea {
  albumPickerOptions: AlbumPickerOptions = new AlbumPickerOptions();

  private onAlbumClick(albumInfo: AlbumInfo): boolean {
    if (albumInfo?.uri) {
    }
    if (albumInfo?.albumName) {
    }
    return true;
  }

  aboutToAppear(): void {
    this.albumPickerOptions.themeColorMode = PickerColorMode.DARK;
  }

  build() {
    Row() {
      Column() {
        Scroll() {
          Column() {
            Column() {
              Text('组件1')
                .fontSize(20);
            }
            .justifyContent(FlexAlign.Center)
            .width('calc(100%- 32px)')
            .height('48%')
            .backgroundColor('#f1f3f5')
            .borderRadius(30)
            .margin({ bottom: 17, left: '16px', right: '16px' });

            Stack() {
              AlbumPickerComponent({
                albumPickerOptions: this.albumPickerOptions,
                onAlbumClick: (albumInfo: AlbumInfo): boolean => this.onAlbumClick(albumInfo),
              }).height(0).border({
                width: '1px',
                style: BorderStyle.Solid,
                color: Color.Red
              });
            }.height(0).border({
              width: '1px',
              style: BorderStyle.Solid,
              color: '#0A59F7'
            })
            .width('calc(100%- 32px)');

            Column() {
              Text('组件2')
                .fontSize(20);
            }
            .justifyContent(FlexAlign.Center)
            .width('calc(100%- 32px)')
            .height('48%')
            .backgroundColor('#f1f3f5')
            .borderRadius(30)
            .margin({ top: 17, left: '16px', right: '16px' });
          };
        }.height('100%');
      }
      .width('100%');
    }
    .height('100%');
  }
}
```

问题效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/CIUQEx0YSuqKxepYMY_O0Q/zh-cn_image_0000002628764164.png?HW-CC-KV=V1&HW-CC-Date=20261204T072917Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3B48983A6FD2D563F4094CE8FEDC2965C721E394F9673CB25E3A1E38D69FB44 "点击放大")

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/WDdjaHP4SUa51_2BglPOJQ/zh-cn_image_0000002658963483.png?HW-CC-KV=V1&HW-CC-Date=20261204T072917Z&HW-CC-Expire=31536000000&HW-CC-Sign=97AC2EA7A9E72B5B1EC6E667A07793165DD7BF1A5C20694AE4A5AA9EE6FF2D53 "点击放大")

## 背景知识

[clip](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sharp-clipping)：形状裁剪clip用于对组件进行裁剪、遮罩处理。其默认值为false表示不对子组件进行裁剪，设置为true可截断超出区域的内容。

## 解决方案

在使用AlbumPickerComponent时，其内部嵌入的UIExtensionComponent组件会有一个默认高度，可以通过设置clip属性值为true来截断超出区域。示例代码如下：

```ts
import {
  AlbumInfo, AlbumPickerComponent, AlbumPickerOptions, PickerColorMode
} from '@kit.MediaLibraryKit';

@Entry
@Component
struct ClipTheArea {
  albumPickerOptions: AlbumPickerOptions = new AlbumPickerOptions();

  private onAlbumClick(albumInfo: AlbumInfo): boolean {
    if (albumInfo?.uri) {
    }
    if (albumInfo?.albumName) {
    }
    return true;
  }

  aboutToAppear(): void {
    this.albumPickerOptions.themeColorMode = PickerColorMode.DARK;
  }

  build() {
    Row() {
      Column() {
        Scroll() {
          Column() {
            Column() {
              Text('组件1')
                .fontSize(20);
            }
            .justifyContent(FlexAlign.Center)
            .width('calc(100%- 32px)')
            .height('48%')
            .backgroundColor('#f1f3f5')
            .borderRadius(30)
            .margin({ bottom: 17, left: '16px', right: '16px' });

            Stack() {
              AlbumPickerComponent({
                albumPickerOptions: this.albumPickerOptions,
                onAlbumClick: (albumInfo: AlbumInfo): boolean => this.onAlbumClick(albumInfo),
              }).height(0).border({
                width: '1px',
                style: BorderStyle.Solid,
                color: Color.Red
              })
                .clip(true); // 设置clip为true可截断超出区域的内容
            }.height(0).border({
              width: '1px',
              style: BorderStyle.Solid,
              color: '#0A59F7'
            })
            .width('calc(100%- 32px)');

            Column() {
              Text('组件2')
                .fontSize(20);
            }
            .justifyContent(FlexAlign.Center)
            .width('calc(100%- 32px)')
            .height('48%')
            .backgroundColor('#f1f3f5')
            .borderRadius(30)
            .margin({ top: 17, left: '16px', right: '16px' });
          };
        }.height('100%');
      }
      .width('100%');
    }
    .height('100%');
  }
}
```

